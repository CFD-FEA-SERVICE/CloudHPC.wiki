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

Scalability is the possibility to halve the simulation time by doubling the computing power used. The topic is rather articulated as it depends on both the hardware and the software used and it's been discussed in one of our webinars:

<p align="center">
   <a href="https://www.youtube.com/watch?v=sMQwgKK_GYM"><img width="460" height="300" src="https://img.youtube.com/vi/sMQwgKK_GYM/0.jpg"></a>
</p>

The computational capacity used is defined by the number of vCPU and the amount of RAM assigned for each vCPU. For instance, you can select 8 vCPU with 4.0 Gb of RAM for each vCPU. Hence, the total amount of RAM used for your simulation would be of 8 x 4.0 Gb = 30 Gb.

You should select these settings depending on the size of your simulation. Usually, this can be related to the mesh size, hence, to the amount and dimensions of the cells. If the number of cells is high and their size is very small, there will be more calculations, obtaining detailed results. More your model requires detailed calculations, more time is required to complete the simulation.

Furthermore, the number of vCPU can be selected in order to optimize the time of simulation. Every vCPU will take charge of a certain amount of calculations. If every vCPU has a similar number of calculations, then all of them will work simultaneously, avoiding to lose time. Hence, if the job is not distributed equally, then a few vCPU would work more while others stop before. This optimization process could be done automatically by your software or it must be implemented by you, as for Fire Dynamic Simulator models. For FDS, it is suggested to follow the instructions given by NIST in the _Scalability Guide_, which is explained here in Chapter TUTORIAL FDS.

As hints you can imagine that it is best to have less than 50’000 to 100’000 cells for vCPU. More cells you assign to each vCPU, more calculations it needs to pursue, and more time would require to complete the simulation. Also, more cells you assign to each vCPU more RAM each vCPU would need. Consequently, more vCPU are selected, less time would take to complete your simulation, because fewer cells for vCPU would be assigned.

At the beginning, it is suggested to carefully monitor the simulations. The data given while the simulation is running, allows you to evaluate how much time is requested to complete the analysis, depending on the computational capacity assigned. Furthermore, it is also possible to monitor the vCPU and RAM usage to see if your selection was overestimated or not enough. These two pieces of information allow you to properly tailor the computational capacity to your model.

Finally, depending on the total amount of cells, thus knowing the fraction of cells for each vCPU, you can imagine the needed power and memory to select and then monitor the efficiency of your choice by checking the time to complete the simulation and the actual usage of vCPU and RAM.

Once the simulation is started, its status would move from pending to running to complete. The simulation can be monitored clicking in the “View Button” as shown below.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_13_VIEW_SIM.png">
</p>
