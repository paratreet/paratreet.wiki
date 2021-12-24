
## Overview

TreePieces own particles and leaf nodes that contain them.

TreeCanopies own child TreeCanopies and TreePieces.

Decomposition of the space is performed by instances of `Decomposition`,
which distributes particles to treepieces.

Each PE has an instance of `TreeSpec` (which has a decomp), `Reader` and
`CacheManager`. `TreeSpec` (specifically `TreeSpec::decomp`) is used to
perform decomposition, `Reader` assigns keys to particles and `CacheManager`
caches particle data of the TreePieces on that PE.

On each iteration of the run, TreePieces construct the space tree
(always octree for now) and use a Traversal and a Visitor to
simulate interactions between particles and nodes and redistribute particles
to other treepieces based on their positions.

## Control flow

Starting from `Main::Main`:

1. Process arguments:
    1. choose decomposition type (OCT or SFC)
    2. set number of tree pieces, particles per tree piece, particles per leaf,
       number of iterations, `num_share_levels` and flush period
2. init
    1. initialize readers and treespec, #readers = #treespec = #PEs
       (they are groups)
    2. centroid data related chares:
        ```c++
        centroid_calculator = CProxy_TreeCanopy<CentroidData>::ckNew();
        centroid_cache = CProxy_CacheManager<CentroidData>::ckNew();
        centroid_resumer = CProxy_Resumer<CentroidData>::ckNew();
        centroid_driver = CProxy_Driver<CentroidData>::ckNew(centroid_cache, 0);
        count_manager = CProxy_CountManager::ckNew(0.00001, 10000, 5);
        ```
3. run: `Main::run()`, which calls `Driver::init` and then `Driver::run`

---

`Driver::init` calls `Driver::decompose(0)`

`Driver::decompose`:
1. Calls `Reader::load` if this is the first iteration (readers initialized in `Main::Main`)
    - loads Tipsy data and initializes reader's state

   Calls `Reader::computeUniverseBoundingBox` otherwise (rebuilds universe): resets
    box state and grows it to contain all particles

2. Calls `Reader::assignKeys`: assigns keys to particles and sorts them locally
  (on the reader's PE).
3. Calls `treespec::decomposition::findsplitters` on the PE-local treespec to obtain
  number of tree pieces, followed by `broadcastDecomposition`
    - `broadcastDecomposition` pups PE-local treespec's decomposition and broadcasts to all
    treespecs. treespecs on other PEs unpack received splitters to init their decomps.
4. Creating treepieces:
      ```c++
      treepieces = CProxy_TreePiece<CentroidData>::ckNew(CkCallbackResumeThread(),
              universe.n_particles, n_treepieces, centroid_calculator, centroid_resumer,
              centroid_cache, this->thisProxy, n_treepieces);
      ```
5. Call `readers::flush` to send particles to home treepieces

   `readers::flush` calls local `treespec.decomp::flush`, which distributes particles to
   treepieces by calling `treepiece::receive`

---

`Driver::run` is the main loop of the simulation.

In each iteration:
1. If tree type is OCT, call `treepieces::buildTree`. After this, each treepiece has a
  instance of the tree with appropriately marked local and remote nodes
  and a local cache of its tree (starting at local_root).
2. Call `Driver::loadCache`, which sends some storage data (received from tree canopies)
  to cache manager.
      - how much to send is calculated based on `num_share_levels`
      - data is sent by invoking `CacheManager::recvStarterPack`
3. Call `treepieces::startDown<GravityVisitor>`, which instantiates a 
  `Traverser<CentroidData, GravityVisitor>` and calls `traverser::traverse(1)`
4. Call `treepieces::interact`, which calls `traverser::interact`
5. Decide whether to completely rebuild the tree (based on `flush_period`), and
  call `treepieces::perturb`

   If completely rebuilding the tree, destroy treepieces and decompose again.

6. Destroy caches and resumers


## TreeSpec (Group)
Tree specification, owns a particular decomposition and has information about
decomposition/tree type.

## Traverser
Instantiated every time a tree piece initiates a tree traversal (once every iteration).

`DownTraverser::traverse`:
- if `key == 1`, start traversing at global root of tree, otherwise use local   
  `resumer::fastNodeFind` (which uses cache manager) to retrieve traversal root
- while traversing down:
    - store local and remote leaf interactions in tree piece
    - for cached remote nodes, check if they are close enough (using `Visitor::node`)
      to be added to the traversal
    - for remote nodes, either fetch data from treecanopy or from cachemanager and add
      treepiece to local resumer's waiting list

`Traverser::interact`:
- Calls `visitor::leaf` to simulate interaction between every pair of particles in the
  treepiece's interactions vector that was populated during the traversal.

## GravityVisitor
`GravityVisitor::leaf`:
- Calls `TargetNode::applyForce` for each target node. `TargetNode` tracks forces applied
  to each of its particles.

## Decomposition
`OctDecomposition::assignKeys` assigns keys to particles based on their position
and sorts the vector of particles by key.

`OctDecomposition::findSplitters` splits the particles into tree pieces.
Calls `readers::countOct` to determine how many particles there are in each partition,
divides further if there are more than max_particles_per_tp by creating more splitter
key pairs and dividing further.

## TreeCanopy (Array)
Contains data and proxies to tree pieces, cache manager, driver.

`TreeCanopy::recvData` accumulates data from child tree canopies and sends data to
driver and parent tree canopies. Once data from all children has been received,
it calls `Driver::recvTC` which adds data to Driver's storage which is then sent
to cache managers in each `Driver::run` iteration.

## TreePiece (Array)
Each treepiece has a vector of particles, (non-empty) leaf nodes and empty leaf nodes.

TreePieces also have a 'key prefix' -- all particles whose keys start with the prefix
belong to the tree piece.

For OCT decomposition, each tree piece has a root node; everything above the node
belongs to a tree canopy that has other tree pieces.

```
           TC
            |               all internal nodes are tree canopies
      |-----------|
     TC          TC
     ...    ...  ...
TP TP TP TP TP TP TP TP     leaf nodes are treepieces
```

`TreePiece::buildTree`:
1. Copies `incoming_particles` (received from `decomp::flush`) to particles
2. Clears existing leaf and traversal data
3. Calls `TreePiece::recursiveBuild` to start recursively building this TP's copy of the
  tree starting at the global root. `recursiveBuild` marks nodes as local and remote
  based on the tp's key.
4. Calls `TreePiece::populateTree` to populate the tree starting from the bottom,
  adding data to each node and sending data to the parent treecanopy once it reaches
  the local root
5. Calls `TreePiece::initCache`, which calls local cache `manager::connect` and deletes the
  local root from its parent

`TreePiece::perturb`:
- Calls `Particle::perturb` for each particle in each leaf which applies force and
  changes the particle's position. Calculates the TP's bounding box and decides
  which particles are 'in' and 'out'.

  Out particles are sent to other TPs by invoking `treepiece::receive`.

- If rebuilding the tree, simply calculates new particle positions and sends particles
  to local reader.

## Resumer (Group)

## CacheManager (Group)
Caches local treepieces' data.

## Reader (Group)
Each reader has a bounding box and vector of particles.

`Reader::load` loads Tipsy data and initializes the reader's particle vector and bounding
box.

`Reader::assignKeys` assigns keys to particles by calling
`treespec::decomposition::assignKeys` on the local instance of treespec (on the same PE).

`Reader::countOct(vector<Key> splitters)` counts the number of particles in each between
each pair of splitter keys.

## CentroidData
Container for centroid data -- contains moment, mass, etc.