# ParaTreeT: a Parallel Tree Toolkit

PARATREET is a parallel tree toolkit that allows the rapid development of tree-based applications on parallel platforms. This framework will support a variety of space-partitioning methods and the associated trees, including octrees [6,7], kd-trees [8,9], inside-outside trees [10], ball trees [11], R-trees [12], and their combinations.
 
Details of data partitioning and communication are hidden from the programmer using an internally managed decomposition module and an asynchronous software-based tree data cache, which will maintain a writeback local copy of remote tree data. With PARATREET, a programmer will be able to quickly evaluate the relative merits of different trees and algorithms even when applied to large datasets and very computation-intensive applications.
 
The combination of an abstract and extensible framework with a portable adaptive runtime system will allow scientists the effective use of parallel hardware ranging from small clusters to petascale-class machines, for a wide variety of tree-based applications.
 
For a little discussion of potential applications see our [SSI PI Meeting poster](https://drive.google.com/open?id=1vZDXH57-kYDCUHu0o86AdQRW5Oq0uvxA)

## Background
 
According to Knuth (The Art of Computer Programming), "trees [are] the most important nonlinear structures in computer algorithms." Scientific and visualization codes that need to describe objects in multi-dimensional space have a particularly compelling need for trees, since data can be naturally described in a tree hierarchy. A neighbor relationship can also be easily inferred by the proximity of nodes in the tree structure. Hence kd-trees and other space-partitioning trees (such as octrees and quadtrees) are commonly used to speed up geometric problems that these applications face.
 
The need for increased computational power and parallel hardware makes hierarchical organization more compelling. In computer graphics, as models move from thousands to billions of polygons, and rendering hardware transitions from gigaflop CPUs to teraflop GPUs and petaflop clusters, applications are moving toward hierarchical data structures such as bounding volume hierarchies (BVH).
 
As another example, in cosmology Cold Dark Matter large scale structure simulations have moved from only 30,000 particles simulating galaxy clusters a few megaparsecs in size inside volumes less than 100 megaparsecs across [1] (for a dynamic range of 30), to much finer resolution at high dynamic ranges: more than 10^12 particles in gigaparsec survey volumes that contain galaxy clusters a few megaparsecs across; the clusters comprise 100 kiloparsec galaxies, along with their satellites, which are kiloparsecs in size [2, e.g.], resulting in a spatial dynamic range of order 10^6.
 
Tree data structures, and the algorithms that can be developed on top of them, are extremely valuable to be able to deploy and scale such applications effectively, especially in the emerging petaflop regime and beyond.
 
For a linear structure like an array or regular grid, parallel languages such as UPC [3], ZPL [4] and Co-array Fortran [5] have demonstrated increased programmer productivity without sacrificing parallel performance.
 
The use of PARATREET abstractions is aimed at significantly easing the implementation of tree algorithms. This is particularly true for parallel implementations where a fairly trivial algorithmic component requires significant implementation effort, e.g. visiting the next element in a data structure might require communication with the processor on which it is located.

## References

1. M. Davis, G. Efstathiou, C. S. Frenk, and S. D. M. White. **The evolution of large-scale structure in a universe dominated by cold dark matter**. _The Astrophysical Journal_, 292:371–394, May 1985.
1. Salman Habib, Vitali Morozov, Nicholas Frontiere, Hal Finkel, Adrian Pope, and Katrin Heitmann. **Hacc: Extreme scaling and performance across diverse architectures**. In _Proceedings of the International Conference on High Performance Computing, Networking, Storage and Analysis_, SC ’13, pages 6:1–6:10, New York, NY, USA, 2013. ACM.
1. UPC Consortium. UPC language specifications, v1.2. Technical Report LBNL-59208, Lawrence Berkeley National Lab, 2005.
1. Bradford L. Chamberlain, Sung-Eun Choi, E Christopher Lewis, Calvin Lin, Lawrence Snyder, and W. Derrick Weathersby. **ZPL: A machine independent programming language for parallel computers**. _IEEE Transactions on Software Engineering_, 26(3):197–211, March 2000.
1. Robert W. Numrich and John Reid. **Co-array fortran for parallel programming**. _SIGPLAN Fortran Forum_, 17(2):1–31, 1998.
1. Hanan Samet. **The quadtree and related hierarchical data structures**. _ACM Computing Surveys_, 16(2):187– 260, 1984.
1. C H Chien and J K Aggarwal. **Volume/surface octrees for the representation of three-dimensional objects**. _Computer Vision, Graphics, and Image Processing_, 36(1):100–113, 1986.
1. Jon Louis Bentley. **Multidimensional binary search trees used for associative searching**. _Commununications of the ACM_, 18(9):509–517, 1975.
1. Octavian Procopiuc, Pankaj K. Agarwal, Lars Arge, and Jeffrey Scott Vittery. **Bkd-tree: A dynamic scalable kd-tree**. In _Proceedings of the International Symposium on Spatial and Temporal Databases_, pages 46–65, 2003.
1. Sunil Arya, David M. Mount, Nathan S. Netanyahu, Ruth Silverman, and Angela Y. Wu. **An optimal algorithm for approximate nearest neighbor searching fixed dimensions**. _Journal of the ACM_, 45(6):891–923, 1998.
1. Keinosuke Fukunaga and Patrenahalli M. Narendra. **A branch and bound algorithms for computing k-nearest neighbors**. _IEEE Transactions on Computers_, 24(7):750–753, 1975.
1. Antonin Guttman. **R-trees: a dynamic index structure for spatial searching**. _Readings in database systems_, pages 599–609, 1988.