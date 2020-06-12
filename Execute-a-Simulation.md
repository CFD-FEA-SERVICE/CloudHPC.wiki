In order to run the simulation, start by Add one as shown in the following picture.

![](images/FIG_11_sim.png)
 
The following menu will appear, and you can select the amount of CPU and type of RAM per CPU to choose. Afterward, you can select the input file’s folder previously uploaded in the storage and the type of script you want to run.

![](images/FIG_12_CPU_RAM_SETTING.png) 

## Hints on CPU and RAM selection

The computational capacity used is defined by the number of CPU and the amount of RAM assigned for each CPU. For instance, you can select 8 CPU with 4.0 Gb of RAM for each CPU. Hence, the total amount of RAM used for your simulation would be of 8 x 4.0 Gb = 30 Gb.

You should select these settings depending on the size of your simulation. Usually, this can be related to the mesh size, hence, to the amount and dimensions of the cells. If the number of cells is high and their size is very small, there will be more calculations, obtaining detailed results. More your model requires detailed calculations, more time is required to complete the simulation.

Furthermore, the number of CPU can be selected in order to optimize the time of simulation. Every CPU will take charge of a certain amount of calculations. If every CPU has a similar number of calculations, then all of them will work simultaneously, avoiding to lose time. Hence, if the job is not distributed equally, then a few CPU would work more while others stop before. This optimization process could be done automatically by your software or it must be implemented by you, as for Fire Dynamic Simulator models. For FDS, it is suggested to follow the instructions given by NIST in the _Scalability Guide_, which is explained here in Chapter TUTORIAL FDS.

As hints you can imagine that it is best to have less than 50’000 to 100’000 cells for CPU. More cells you assign to each CPU, more calculations it needs to pursue, and more time would require to complete the simulation. Also, more cells you assign to each CPU more RAM each CPU would need. Consequently, more CPU are selected, less time would take to complete your simulation, because fewer cells for CPU would be assigned.

At the beginning, it is suggested to carefully monitor the simulations. The data given while the simulation is running, allows you to evaluate how much time is requested to complete the analysis, depending on the computational capacity assigned. Furthermore, it is also possible to monitor the CPU and RAM usage to see if your selection was overestimated or not enough. These two pieces of information allow you to properly tailor the computational capacity to your model.

Finally, depending on the total amount of cells, thus knowing the fraction of cells for each CPU, you can imagine the needed power and memory to select and then monitor the efficiency of your choice by checking the time to complete the simulation and the actual usage of CPU and RAM.

Once the simulation is started, its status would move from pending to running to complete. The simulation can be monitored clicking in the “View Button” as shown below.

![](images/FIG_13_VIEW_SIM.png)