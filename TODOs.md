## Known areas of performance improvement
* Line up decomposition and tree type using center of mass
* Remove barrier between independent traversals by tagging messages by traversal number.
* Inline getChild and exchangeChild() using CRTP or something else
* Switch to a process-level or cpu-level splitting process for KD Decompositions
* Put partitions-subtrees decomposition phases in parallel to each other
* Apply loop transposition to up and down traversals
* Use polymorphism to get rid of children array for leaf nodes
* Configure message priorities to prioritize processing remote data over local data

## Short-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Merge Jaemin's loop-unrolled GravityVisitor | |
| Fix out-of-memory after 100k iterations of 10m particles | |
| Add periodic boundary conditions | |
| Write SFC prefix-based load balancer | Simeng |

## Long-term or Lower Priority

| **TODO** | **Assignee** |
| :------- | :----------- |
| Remove dependence on CentroidData in src | |
| Allow support for two trees for correlation functions | |
| Integrate SMP cache into ChaNGa - abandoned | |
| GPU acceleration | Jaemin |
| Compare MPI layer performance with native layers (UCX on Frontera, PAMI on Summit) | |

## Completed
| **TODO** | **Assignee** |
| :------- | :----------- |
| Compare SMP vs. non-SMP cache performance | Ajay |
| Sequential execution optimization | Joseph |
| Change TipsyWriter to handle multiple types of particles (dark, gas, star) | Joseph |
| Set up GitHub CI | Jaemin |
| Set up a correctness testing harness using a real-world input | Jaemin |
| Ensure correctness with accelerations from subsampled lambs benchmark | Jaemin |
| Update interface to use open, node, and leaf | Jaemin |
| Transpose loops in traverse() | Joseph |
| Split TreePiece into Subtrees and Partition | Ajay |
| Implement SFC decomposition | Ajay |
| Loop unroll GravityVisitor::addGravity | Jaemin |
| Design well-defined set of user APIs and improve code modularization | Justin |
| Finish Gravity comparisons | Spencer |
| Finish K Nearest Neighbors | Spencer |
| Revamp between-iteration code | Simeng |
| Implement KD decomposition and tree construction | Joseph |
| Finish full SPH impl | Joseph |
| Get load balancing working | Simeng |
| Get TRAM to work | Justin |
| Change KD and SFC decomposition to be parallel | Joseph |
| Incorporate sampling in histogramming phase for decomposition (see [paper](https://arxiv.org/pdf/1803.01237.pdf)) | Joseph |