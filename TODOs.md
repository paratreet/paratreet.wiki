## Known areas of performance improvement
* Apply loop transposition and pausing to up and down traversals
* Use an atomic bitset<64> instead of bool for "requested" to reduce the number of Resumer wakeups
* Switch to a process-level or cpu-level splitting process for KD Decomposition.
* Inline getChild and exchangeChild() using CRTP or something else
* Use polymorphism to get rid of children array for leaf nodes for space reasons

## Short-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Hand-vectorize GravityVisitor | |
| Add Ewald summation | Tom | 


## Long-term or Lower Priority

| **TODO** | **Assignee** |
| :------- | :----------- |
| Allow support for two trees for correlation functions | |
| Integrate SMP cache into ChaNGa - abandoned | |
| GPU acceleration | Jaemin x Simeng |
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
| Investigate message priorities to prioritize processing remote data over local data | Simeng |
| Line up decomposition and tree type using center of mass (collocation scheme) | Joseph |
| Fix hexadecapole calculations | Tom |
| Remove dependence on CentroidData in src | Justin |
| Remove barrier between independent traversals by tagging messages by traversal number | Joseph
| Write SFC prefix-based load balancer | Simeng |
| Reconcile pressures | Tom |