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

   - REG/PRE are the two types of machines available to run the analysis. They consist of the same machine types, but while REG are exclusively used for the analysis, PRE machines can be restarted at any time during the calculation. After the machine reboots, the simulation restart from the last saved restart file. The PRE machine restart probability is generally affected by:

1. The number of simulations launched: about 30% of simulations are affected by at least one restart
1. The total time spent with PRE machines on the platform: usually a restart occurs every 10 or more hours of use of this type of machines
1. The solver and the number of vCPU allocated to each PRE machine can modify the above frequencies and probabilities

The above info are indicative and different users can experience different behaviours.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_12_CPU_RAM_SETTING.png">
</p>

* The second part requires you to insert the _folder_ where you want to operate and the [software](https://cloudhpc.cloud/#softwareavail) you want to use. In particular you have:
   - Folder represents a list of folders available in the storage among which you have to pick the one where you want to operate
   - Mesh is a list of folders available in the storage. It is an optional argument that can help users with specific software as explained below:
      * _OpenFOAM_: copy of the polyMesh and triSurface folder from the Mesh storage folder into the Folder selected where the solver is going to operate.
   - Script is a list of available solvers you can run on the Folder you selected

The commands can be classified into two types: the first classification regards the mandatory/non mandatory commands, the second regards the advanced parameters and the basic ones. Some parameters may not appear in your account because they must be enabled by administrator. For these parameters Default values are going to be used authomatically by the cloudHPC platform. You can ask our administrator to enable you the advanced parameters by emailing us at [info@cfdfeaservice.it](mailto:info@cfdfeaservice.it).

| Command | Mandatory | Advanced | Default |
|---------|-----------|----------|---------|
| vCPU    |     ✅     |          | -       |
| RAM     |     ✅     |          | -       |
| REG     |     ❌     |     ✅    | REG     |
| Folder  |     ✅     |          | -       |
| Mesh    |     ❌     |     ✅    | -       |
| Script  |     ✅     |          | -       |

### Instance hard disk

Every time you execute a simulation, a specific hard disk is allocated to actually compute the simulation. Currently most of the times this hard disk size is 400 GB. There are few exceptions though:

1. 4 vCPU machines (every type of RAM) are provided an hard disk of 200 GB
1. 1 vCPU and 2 vCPU machines (every type of RAM) are provided an hard disk of 100 GB 
1. highmem/REG machines with at least 16 vCPU are provided an hard disk of 2000 GB

Keep in mind these limitations when executing simulations on the platform.

## PRE instance correct setup

Since PRE instance my be subjected to restart at any time during the simulation, it's important the user correctly set-up the case in order to avoid losing computing power. Every software requires a peculiar set-up which is demanded to the user.
More info on this topic can also be found on this webinar:

<p align="center">
   <a href="https://www.youtube.com/watch?v=oYfvGqfBqqI"><img width="460" height="300" src="https://img.youtube.com/vi/sMQwgKK_GYM/0.jpg"></a>
</p>

### FDS

In order to save restart file with a certain frequency, FDS requires the user to set the DT_RESTART parameter under the DUMP command:

    &DUMP DT_RESTART=300.0/

This tells the solver to save a restart file every 300.0 s of simulated time. If in a PRE instance a reboot occurs, the system automatically looks for restart file produced by FDS and, if present, restart the simulation from those.

**_Our team is in contact with the NIST - FDS developer. We strongly recommed to use the most recent installed FDS versions to make sure your simulation won't encounter issues or bugs which may alter or affect the results of your simulations._**

### OpenFOAM

When running OpenFOAM simulations the restart options are to be configured in the system/controDict file. In particular the following options allow the user to get full control:

    startFrom		latestTime;	//in case of restart, restart from last saved time step
    writeControl 	        timeStep;	//control timing of writing results
    writeInterval	        100;		//writing results frequency
    purgeWrite		5;		//keeps only the 5 most recent results and cancels older

When using PRE instances, the user has to impose startFrom latestTime, so that in case of instance reboot, the simulation restarts from the last saved time step. Then it's possible to set the frequency of the saved results by setting the writeInterval option.
