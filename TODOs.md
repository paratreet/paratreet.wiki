## Short-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Ensure correctness with accelerations from subsampled lambs benchmark | Jaemin |
| Compare MPI layer performance with native layers (UCX on Frontera, PAMI on Summit) | |
| Compare SMP vs. non-SMP cache performance | Ajay |
| Implement SFC decomposition (to be used with octree) | |
| Implement KD decomposition and tree construction | Justin |
| GPU acceleration: start with offloading force interactions | Jaemin |
| Tune varTRAM Performance for MultiData | |
| Multipole expansions | Tom |
| Implement two trees with dual-tree traversal | |
| Loop unroll `GravityVisitor::leaf()` for vectorization | Joseph, Jaemin |
| Revisit perturbation using treepiece forces like in Changa | |
| Revamp between-traversal algorithm | |
| Incorporate sampling in histogramming phase for decomposition (see [paper](https://arxiv.org/pdf/1803.01237.pdf)) | |

## Long-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Interleave communication with computation using batched resumes, offloaded interactions, and local traversals | |
| Design well-defined set of user APIs and improve code modularization | |
| Integrate SMP cache into ChaNGa | |
| Demonstrate usefulness of Charm's load balancing | |

## Completed
| **TODO** | **Assignee** |
| :------- | :----------- |
| Identify assumptions that are broken by SFC | Joseph |
| Sequential execution optimization | Joseph |
| Set up GitHub CI | Jaemin |
| Set up a correctness testing harness using a real-world input | Jaemin |