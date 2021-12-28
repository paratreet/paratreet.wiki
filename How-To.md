To use ParaTreeT, you need to make three classes.
First, you need to make a Data class, which represents all that you want to store at the tree-node level. The Data class needs four functions listed below. There are example implementations in "examples/CentroidData.h" and "searchAlgos/SearchData.h".
* constructor with the particles assigned to that leaf
* empty constructor for non-leaves
* Operator += overload for non-leaves
* Pup function which is just `void pup(PUP::er& p) {p | X;}` where X is all member variables in your class that you want to be copied over across processors.

Secondly, you need to make a Visitor class which has three functions listed below. There are example implementations in "examples/PressureVisitor.h" and "examples/DensityVisitor.h".
* open() which returns  boolean about whether to open that source node and process its children
* node() which the library will call if your open() function returns false
* leaf() which the library will call when the source node is a leaf.

Within these functions, or within a Per-Leaf function, you can apply particles’ acceleration or gas-work or potential with these functions, where the index is the particle’s index within the leaf. If you want to completely replace a Particle, you can use the last function. 
*  `void applyAcceleration(int index, Vector3D<Real> accel);`
*  `void applyGasWork(int index, Real work);`
*  `void applyPotential(int index, Real pot);`
*  `void changeParticle(int index, const Particle& part);`

Thirdly, you need to make a Main class that overrides the interface it inherits from public Main<YourData>. In that class’s main function you need to edit the `conf` object which is of type `paratreet::Configuration`. In that main function you can also create any helper chares you might need.
In your traversal function you will start a traversal by calling a start function that is templated on the Visitor. Charm entry methods with template parameters need to be explicitly declared in your charm interface file. 

You need to make a charm interface file that will look something like this:

```
mainmodule Main {
    extern module paratreet;

    // readonly bool X; // if you want global variables 

    initnode void initialize(void);

    extern entry void Partition<YourData> startDown<YourVisitor> (YourVisitor v); 
}
```

In your Main class you will be using proxy_packs which will just be a group of “proxies” by which you can interact with all elements of a chare array (eg Partition via proxy_pack.partition)

In your pre-traversal function you should probably just call: (note the driver can be called from either the proxy_pack or as a member variable of the Main class.
proxy_pack.driver.loadCache(CkCallbackResumeThread());
which tells the Driver to load the Cache Manager with a starter pack of data, decided by “Configuration.cache_share_depth”
In your traversal function you can start a traversal with something like

```
proxy_pack.partition.template startDown<GravityVisitor>(GravityVisitor(Vector3D<Real>(0, 0, 0), theta));
```

which starts a top-down traversal using the Visitor class GravityVisitor which is initialized with those parameters. You can also do Up-And-Down traversals this way. (startUpAndDown). Dual-tree traversals don’t require Partitions at all and should use `proxy_pack.subtree.template startDual<YourVisitor>(YourVisitor());`

The post-iteration function allows you to explore something post-traversal, like printing out all the particles’ accelerations or making a Tipsy file like so:
```
paratreet::outputParticleAccelerations(universe, proxy_pack.partition);
paratreet::outputTipsy(universe, proxy_pack.partition);
```

After the iteration is done, if config.num_iterations is > 1, the particles will be perturbed and advanced according to the timestep which will be determined by your getTimestep() function.

Within your iteration function there are several tools at your disposal.
You can use simultaneous traversals going on which will be differentiated by the Visitor object you pass them.
You can use sequential traversals (one after the other) even if you edit leaves’ Data. If you want those edits to be reflected in the software cache, you will need to call `proxy_pack.cache.resetCachedParticles(proxy_pack.partition);`

After you call any function that will be executed in parallel (eg. start a traversal) and want it to be completely finished, you must call CkWaitQD(), which will wait until there are no more outstanding communications. 
If you want to edit leaves’ Data outside of a traversal, you should call a per-leaf function: 

```
proxy_pack.partition.callPerLeafFn(
  PARATREET_PER_LEAF_FN(YourFunction, YourData),
  CkCallbackResumeThread()
);  
```
where your function is registered like this:
```
PARATREET_REGISTER_PER_LEAF_FN(YourFunction, YourData, (
  [](SpatialNode<YourData>& leaf, Partition<YourData>* partition) {
    for (int pi = 0; pi < leaf.n_particles; pi++) {
      auto& particle = leaf.particles()[pi];
      ...
    }   
  }
));
```
