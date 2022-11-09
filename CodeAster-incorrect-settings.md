## decomposeParDict

In order to run your OpenFOAM analysis, if you use our default solvers, it is mandatory to use a correct settings of _decomposeParDict_. By default in fact the solver assumes:

* decomposition method: scotch
* numberOfSubdomains: automatically adjusted according to vCPU selected

Runnin Code_Aster on the cloudHPC requires the user to upload at least three files:

* .export . It's the file that specifies which input file are going to be executed, where your mesh is located and which output have to be produced
* .comm . It's your real simulation. It consist of basically a python script where a sequence of Code_Aster functions generates the FEM analysis and the results 
* .med or .unv . It's your mesh. This can be in MED file format or UNV file format.

We made available [this template](https://github.com/CFD-FEA-SERVICE/CloudHPC/tree/master/template/code-aster) where you can actually see example of the above three files.

## Scalability

Not all Code_aster versions uses at the same time OpenMPI and OpenMP for a multi-core and multi-thread scalability. Discover more on this topic by checking [this paragraph](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/Simulation-Scalability#code-aster-scalability).
