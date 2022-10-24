In order to achieve a good scalability it is important for you to know exactly the possibilities made available by the cloudHPC platform. There are in fact two different types of parallelizations:

* MPI - Multicore approach
* Hyper-thread

The difference in these two approaches are discussed in [this post](https://cloudhpc.cloud/2022/03/18/multicore-vs-multithread-a-little-guide/). Depending on the RAM selection for each instance, you are at the same time selecting which of the two parallelization methods are activated for your simulation. The following table gives you an overview of the possibilities available.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/InstancesParallelization.jpg">
</p>

It is importat to highlight that for _highcpu_, _standard_ and _highmem_ instances as the machine configuration is exactly the same, the only difference is the RAM which is actually allocated (from 1GB per vCPU to 8GB per vCPU). It is suggested to attempt the execution on _highcpu_ [cheaper configuration] before trying _standard_ or _highmem_ as from the scalability point of view allocating more RAM does not give any speedup in your analysis.

# FDS scalability

FDS has the possibility to use both scalability methods. A good scalability requires the user to properly set-up the input .fds file, and in particular the mesh definitions. The following procedure can help users in achieving a good scalability:

* In order to reach a good scalability, **you must have** multiple &MESH lines in your FDS file - so in case you have to [split your big meshes](https://cloudhpc.cloud/2022/09/15/split-fds-mesh-using-blenderfds/) into smaller ones

* Calculate the number of cells for each &MESH line of your FDS input file. I.E.: `&MESH ID='mesh1', IJK=24,38,14, XB=... /` Number of cells -> 24 * 38 * 14 = 12.768 cells

* Make sure each &MESH has at least 15.000/20.000 cells. In case this condition is not verified, use the MPI_PROCESS to assign two or more meshes to a signle core

* Make sure that all the &MESH have a similar number of cells - cells are equally distributed among all the meshes. In case this condition is not verified, use the MPI_PROCESS to improve the load balancing

* If all above conditions are satisfied, select vCPU according to the following rules:
  - vCPU = Number of &MESH * 2 for instances _highcpu_, _standard_ or _highmem_
  - vCPU = Numer of &MESH for instances _highcore_

### MPI_PROCESS parameter

In case your &MESH are smaller than 15.000/20.000 cells or cells are not equally distributed among meshes in your FDS analysis, you can use the MPI_PROCESS parameter to fix this situation. This is a parameter each &MESH can be assigned and represent and group number we are assigning the specific mesh [starting from group 0]. An example is reported here:

`&MESH ID='mesh1', IJK=..., XB=..., MPI_PROCESS=0 /`

`&MESH ID='mesh2', IJK=..., XB=..., MPI_PROCESS=1 /`

`&MESH ID='mesh3', IJK=..., XB=..., MPI_PROCESS=1 /`

`&MESH ID='mesh4', IJK=..., XB=..., MPI_PROCESS=2 /`

`&MESH ID='mesh5', IJK=..., XB=..., MPI_PROCESS=3 /`

`&MESH ID='mesh6', IJK=..., XB=..., MPI_PROCESS=3 /`

Since each group assigned is executed by one single core, it is possible to assign now at least 15.000/20.000 cells to each group and improve the cell distributions among the groups as showed in the following image.

<p align="center">
   <img width="800" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/MPIprocessAssign.jpg">
</p>

Once the groups have been assigned with MPI_PROCESS the user can now move forward by following these instructions:

* Order the &MESH so that MPI_PROCESS are in ascending order

* Execute a simulation and select vCPU according to the following rules:
  - vCPU = Two times the MPI_PROCESS groups number for instances _highcpu_, _standard_ or _highmem_
  - vCPU = Numer of MPI_PROCESS groups for instances _highcore_

### Load distribution feedback

The computational load assigned to each process is proportional to the total number of cells every process needs to computing during the calculation. For this reason, at the beginning of your analysis a process load bar graph is generated to provide you info about load distribution. Each bar represent the cells to be computed by each single process of the analysis. An ideal case requires a similar number of cells among all processes and, if this condition is not satisfied, it is recommendable to use the MPI_PROCESS parameter to redistribute cells.

<p align="center">
   <img width="800" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/ProcessorsLoad.png">
</p>

The above situation represents an ideal case: all processors are assigned a similar number of cells and consequently are expected to have a similar work-load to complete. A situation like the one sketched below shows an imbalance in the workload among processors: the processor 0 is assigned almost 200.000 cells while all the other processors are assigned at most 60.000 cells. To improve this situation you can follow instructions [given earlier](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/Simulation-Scalability/#mpi_process-parameter) to redistribute cells among processors.

<p align="center">
   <img width="400" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/MeshLoadDistributionToImprove.png">
</p>

In the above method is not sufficient to distribute cells equally among processors, you can split [bigger meshes](https://cloudhpc.cloud/2022/09/15/split-fds-mesh-using-blenderfds/) and attempt again a distribution.

### Webinar

In order to know more about FDS parallelization, you can check the official webinar we held by clicking on the following image.

<p align="center">
   <a href="https://www.youtube.com/watch?v=sMQwgKK_GYM"><img width="460" height="300" src="https://img.youtube.com/vi/sMQwgKK_GYM/0.jpg"></a>
</p>

# OpenFOAM scalability

As far as the scalability is concerned, OpenFOAM only uses a multiCore approach. This makes the _highcore_ instances the most suitable when running these analysis on cloudHPC. The system automatically adapt your _decomposeParDict_ file to match the required number of vCPU you made available to the analysis. As far as this updates works correctly, just follow the [hints](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/OpenFOAM-incorrect-settings#decomposepardict) on the decomposeParDict file.

# Code Aster scalability

Code Aster can take advantage of both OpenMPI and OpenMP at the same time. The versions currently compiled under the cloudHPC platform do not always implement both methodologies. Having a look at them this is the situation:

* 13.4 - Compiled with OpenMP only
* 13.6 - Compiled with OpenMP only
* 14.4 - Compiled with OpenMP only
* 14.6 - Compiled with OpenMPI/OpenMP

When using an OpenMP only version the ".comm" file coming from the AsterStudy is usually adeguate to use the hardware resources you are selecting. For OpenMPI/OpenMP versions instead you have to adapt the ".comm" file following [our template](https://github.com/CFD-FEA-SERVICE/CloudHPC/blob/master/template/code-aster/input.comm).

The system authomatically adapt the ".export" file - no need to modify that.