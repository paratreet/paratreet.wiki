ParaTreeT (Parallel Tree Toolkit) is a C++ parallel programming library built on Charm++ for tree-based spatial simulations and spatial search algorithms. It achieves high throughput by multithreading and multiprocessing on CPUs. ParaTreeT has scaled simulations to 20K CPUs, on several supercomputers, all with minimal necessary user code. 

ParaTreeT user code has achieved large-scale simulations for gravity calculations, smoothed-particle hydrodynamics (SPH) calculations, and particle collision calculations. The current ParaTreeT-built Gravity application supports hexadecapole moments, periodic boundary conditions, and spline-based gravitational softening. The current SPH application supports spline-based density calculations and real-time force and pressure gradients.
ParaTreeT has also built out search algorithms such as two-point correlation functions. 

ParaTreeT has a how-to manual here: [ParaTreeT How-To](https://github.com/paratreet/paratreet/wiki/How-To)

Charm++ has a very helpful manual here: [Charm++ Manual](https://charm.readthedocs.io/en/latest/charm++/manual.html)

