## On the Matter of a Tree-piece's Local Root
The _local root_ of a tree-piece (TP) is the smallest-depth leaf-ancestor that it does not share with another tree-piece. Therefore, while it may be true for OCT-OCT, everything that a tree-piece owns may not be under its local root. For example, nodes shared with other tree-pieces are not underneath a tree-piece's local root, which may arise when using OCT-SFC (even so, tree-pieces still have local roots).

## Implementing SFC Decomposition
- implement `SfcDecomposition::findSplitters`
- implement `SfcDecomposition::flush`

## TreePiece
- remove `local_root` -- each TreePiece can contain particles belonging to different
  subtrees
  - also change `tp_key` (I think) -- it is not the key of the local root, only the
    key of the first splitter (prefix of all keys within the TP)

- `recursiveBuild` requires `local_root`

- `populateTree` may have to send data from multiple local roots to the tree canopy
  ```c++
  if (node->key == tp_key) {
    // We are at the root of the TreePiece, send accumulated data to
    // parent TreeCanopy
    tc_proxy[tp_key / node->getBranchFactor()].recvData(node->data);
  }
  ```

- `perturb` assumes that the bounding box of the TP is the same as that of its local
  root
  - Use of the bounding box appears to be to decide whether particles in the TP or not.
  - JS: I think this can be decided in SFC based on a particle's updated key? 
- `requestNodes` uses the local root to look-up a node by key (solution, look up the node using another method)
- `initCache` uses the local root to "connect" to the cache manager (also nulls the parent's copy of the local root)

## CacheManager
- stores `local_tps` as a map of TP keys to TP root nodes
  - `connect` stores keys associated with TP root nodes
  - `insertNode` relies on `local_tps` to find treepiece to insert the node into the
    treepiece