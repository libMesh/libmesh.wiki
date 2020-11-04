![libMesh](http://libmesh.github.io/images/libmesh_mesh_small.png)

The libMesh library provides a framework for the numerical simulation of partial differential equations using arbitrary
unstructured discretizations on serial and parallel platforms. A major goal of the library is to provide support for adaptive mesh refinement (AMR) computations in parallel while allowing a research scientist to focus on the physics they are modeling.

libMesh currently supports 1D, 2D, and 3D steady and transient simulations on a variety of popular geometric and finite element types.
The library makes use of high-quality, <a href="externalsoftware.php">existing software</a> whenever possible.
[PETSc](https://www.mcs.anl.gov/petsc) is used for the solution of linear systems on both serial and parallel platforms, and [Eigen](http://eigen.tuxfamily.org) is included with the library to provide linear solver support on serial machines. An optional interface to [SLEPc](https://slepc.upv.es/) is also provided for solving both standard and generalized eigenvalue problems.

The libMesh library was first created at The University of Texas at Austin in the CFDLab in March 2002.  Major contributions have come from developers at the Technische Universit&auml;t Hamburg-Harburg [Institute of Modelling and Computation](http://www.mub.tu-harburg.de), [the Oden Institute for Computational Engineering and Sciences](http://ices.utexas.edu) at [UT-Austin](http://www.utexas.edu),
[the MOOSE Team](https://www.mooseframework.org) at [Idaho National Laboratory](http://www.inl.gov),
[NASA](http://www.nasa.gov) [Lyndon B. Johnson Space Center](http://www.nasa.gov/centers/johnson/home/index.html),
and [Akselos, Inc.](http://www.akselos.com) The libMesh [developers](https://github.com/libMesh/libmesh/graphs/contributors) welcome contributions in the form of GitHub [Pull Requests](https://github.com/libMesh/libmesh/pulls) and [Issues](https://github.com/libMesh/libmesh/issues), the latter especially with minimal examples that reliably reproduce the behavior in question.

# Useful Links
[Specific Configuration Instructions](https://github.com/libMesh/libmesh/wiki/System-Specific-Notes)
