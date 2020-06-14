## Short-term

| **TODO** | **Assignee** | **Status** |
| :------- | :----------- | :--------- |
| Set up a correctness testing harness using a real-world input (500K-1M particles) | Jaemin | In progress |
| Compare SMP vs. non-SMP cache performance | Ajay | |
| Implement SFC decomposition (to be used with octree) | | |
| Identify assumptions that are broken by SFC | Justin / Jaemin / Ajay | |
| Implement KD decomposition and tree construction | Justin | |
| Compare batched resumes in ParaTreeT vs. callbacks in ChaNGa | | |
| GPU acceleration: start with offloading force interactions | Jaemin | |
| Sequential execution optimization | Joseph | |
| Use varTRAM for MultiData | Jaemin | |
| Set up GitHub CI | Jaemin | Complete |

## Long-term

| **TODO** | **Assignee** |
| :------- | :----------- |
| Multipole expansions | |
| Design well-defined set of user APIs and improve code modularization | |
| Two-point correlation using dual-tree walk (continue Joseph's implementation) | |
| Integrate SMP cache into ChaNGa | |