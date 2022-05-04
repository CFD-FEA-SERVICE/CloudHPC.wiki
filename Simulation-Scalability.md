In order to run the simulation, start by Add one as shown in the following picture.

<p align="center">
   <img width="800" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_11_sim.png">
</p>
 
A new page will appear. This page is divided into two different parts:

* The first part requires you to insert the information about the vCPU, RAM and instance type you want to use
   - Each virtual CPU (vCPU) is implemented as a single hardware hyper-thread except for the highcore instance where the CPU is implemented as a physical vCORE. Not all the software available can benefit of the hyper-thread architecture.

   - RAM represents the RAM memory allocated and made available for the simulation. The selected RAM is allocated per each vCPU defined before. A peculiar case is represented by the _highcore_ which gives you access to the _multi-core instance_ without multi-thread - usefull to take full advantage for some specific software where multi-thread is not implemented. The available choices are:
        * _standard_: this selection allocates a multi-thread instance with 4GB of RAM for each vCPU selected
        * _highmem_: this selection allocates a multi-thread instance with 8GB of RAM for each vCPU selected
        * _highcpu_: this selection allocates a multi-thread instance with 1GB of RAM for each vCPU selected
        * _highcore_: this selection allocates a multi-core only instance with 2GB of RAM for each vCPU (core) selected

   - REG/PRE are the two types of machines available to run the analysis. They consist of the same machine types, but while REG are exclusively used for the analysis, PRE machines can be restarted at any time during the calculation (at least once every 24 hours, usually 2-3 times every 24 hours). After the machine reboots, the simulation restart from the last saved restart file.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_12_CPU_RAM_SETTING.png">
</p>

* The second part requires you to insert the _folder_ where you want to operate and the [software](https://cloudhpc.cloud/#softwareavail) you want to use

## PRE instance correct setup

Since PRE instance my be subjected to restart at any time during the simulation, it's important the user correctly set-up the case in order to avoid losing computing power. Every software requires a peculiar set-up which is demanded to the user.
More info on this topic can also be found on this webinar:

<p align="center">
   <a href="https://www.youtube.com/watch?v=oYfvGqfBqqI"><img width="460" height="300" src="https://img.youtube.com/vi/sMQwgKK_GYM/0.jpg"></a>
</p>

### FDS

In order to save restart file with a certain frequency, FDS requires the user to set the DT_RESTART parameter under the DUMP command:

`&DUMP DT_RESTART=300.0/`

This tells the solver to save a restart file every 300.0 s of simulated time. If in a PRE instance a reboot occurs, the system automatically looks for restart file produced by FDS and, if present, restart the simulation from those.

### OpenFOAM

When running OpenFOAM simulations the restart options are to be configured in the system/controDict file. In particular the following options allow the user to get full control:

`startFrom		latestTime;	//in case of restart, restart from last saved time step`

`writeControl	timeStep;	//control timing of writing results`

`writeInterval	100;		//writing results frequency`

`purgeWrite		5;		//keeps only the 5 most recent results and cancels older`

When using PRE instances, the user has to impose startFrom latestTime, so that in case of instance reboot, the simulation restarts from the last saved time step. Then it's possible to set the frequency of the saved results by setting the writeInterval option.

## Simulation scalability

In order to achieve a good scalability it is important for you to know exactly the possibilities made available by the cloudHPC platform. There are in fact two different types of parallelizations:

* MPI - Multicore approach
* Hyper-thread

The difference in these two approaches are discussed in [this post](https://cloudhpc.cloud/2022/03/18/multicore-vs-multithread-a-little-guide/). Depending on the RAM selection for each instance, you are at the same time selecting which of the two parallelization methods are activated for your simulation. The following table gives you an overview of the possibilities available.

<p align="center">
   <img width="460" src="InstancesParallelization.jpg">
</p>

### FDS scalability

FDS has the possibility to use both scalability methods. A good scalability requires the user to properly set-up the input .fds file, and in particular the mesh definitions. The following procedure can help users in achieving a good scalability:

* In order to reach a good scalability, **you must have** multiple &MESH lines in your FDS file - so in case you have to split your big mesh into smaller ones

* Calculate the number of cells for each &MESH line of your FDS input file. I.E.: `&MESH ID='mesh1', IJK=24,38,14, XB=... /` Number of cells -> 24 * 38 * 14 = 12.768 cells

* Make sure each &MESH has at least 15.000/20.000 cells. In case this condition is not verified, use the MPI_PROCESS to assign two or more meshes to a signle core

* Make sure that all the &MESH have a similar number of cells - cells are equally distributed among all the meshes. In case this condition is not verified, use the MPI_PROCESS to improve the load balancing

* If all above conditions are satisfied, select vCPU according to the following rules:
  - vCPU = Number of &MESH * 2 for instances _highcpu_, _standard_ or _highmem_
  - vCPU = Numer of &MESH for instances _highcore_

#### MPI_PROCESS parameter



#### Webinar

In order to know more about FDS parallelization, you can check the official webinar we held by clicking on the following image.

<p align="center">
   <a href="https://www.youtube.com/watch?v=sMQwgKK_GYM"><img width="460" height="300" src="https://img.youtube.com/vi/sMQwgKK_GYM/0.jpg"></a>
</p>

### OpenFOAM scalability

As far as the scalability is concerned, OpenFOAM only uses a multiCore approach. This makes the _highcore_ instances the most suitable when running these analysis on cloudHPC. The system automatically adapt your _decomposeParDict_ file to match the required number of vCPU you made available to the analysis. As far as this updates works correctly, just follow the [hints](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/OpenFOAM-incorrect-settings#decomposepardict) on the decomposeParDict file.

