## Short-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Split TreePiece into Subtrees and Partition | Ajay |
| Update interface to use open, node, and leaf | Jaemin |
| Loop unroll GravityVisitor::addGravity | Jaemin |
| Implement SFC decomposition | Justin |
| Get TRAM to work | Jaemin |
| Beef up user code | Tom, Spencer |
| Transpose loops in traverse() | |
| Revamp between-iteration code | |
| Incorporate sampling in histogramming phase for decomposition (see [paper](https://arxiv.org/pdf/1803.01237.pdf)) | |

## Long-term or Lower Priority

| **TODO** | **Assignee** |
| :------- | :----------- |
| Implement KD decomposition and tree construction | Justin |
| Dual-tree traversal using Subtrees-Partition concepts | |
| Interleave communication with computation using batched resumes, offloaded interactions, and local traversals | |
| Design well-defined set of user APIs and improve code modularization | |
| Integrate SMP cache into ChaNGa | |
| Demonstrate the use of Charm's load balancing | |

## Completed
| **TODO** | **Assignee** |
| :------- | :----------- |
| GPU acceleration: start with offloading force interactions | Jaemin |
| Compare MPI layer performance with native layers (UCX on Frontera, PAMI on Summit) | |
| Compare SMP vs. non-SMP cache performance | Ajay |
| Sequential execution optimization | Joseph |
| Set up GitHub CI | Jaemin |
| Set up a correctness testing harness using a real-world input | Jaemin |
| Ensure correctness with accelerations from subsampled lambs benchmark | Jaemin |