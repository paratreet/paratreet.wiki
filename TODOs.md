## Short-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Merge Ajay's work on SFC | |
| Merge Jaemin's loop-unrolled GravityVisitor | |
| Fix and merge KD tree build | |
| Get TRAM to work | Jaemin |
| Finish Gravity comparisons | Spencer |
| Finish K Nearest Neighbors | Spencer |
| Revamp between-iteration code | Simeng |
| Incorporate sampling in histogramming phase for decomposition (see [paper](https://arxiv.org/pdf/1803.01237.pdf)) | |

## Long-term or Lower Priority

| **TODO** | **Assignee** |
| :------- | :----------- |
| Implement KD decomposition and tree construction | |
| Dual-tree traversal using Subtrees-Partition concepts | |
| Interleave communication with computation better | |
| Integrate SMP cache into ChaNGa | |
| Write SFC prefix-based load balancer | Simeng |
| GPU acceleration | Jaemin |
| Compare MPI layer performance with native layers (UCX on Frontera, PAMI on Summit) | |

## Completed
| **TODO** | **Assignee** |
| :------- | :----------- |
| Compare SMP vs. non-SMP cache performance | Ajay |
| Sequential execution optimization | Joseph |
| Set up GitHub CI | Jaemin |
| Set up a correctness testing harness using a real-world input | Jaemin |
| Ensure correctness with accelerations from subsampled lambs benchmark | Jaemin |
| Update interface to use open, node, and leaf | Jaemin |
| Transpose loops in traverse() | Joseph |
| Split TreePiece into Subtrees and Partition | Ajay |
| Implement SFC decomposition | Ajay |
| Loop unroll GravityVisitor::addGravity | Jaemin |
| Design well-defined set of user APIs and improve code modularization | Justin |