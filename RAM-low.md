A common problem is related to the sizing of the computational power and memory assigned to your simulation. It is important to monitor the vCPU and RAM in the first hours of simulation. This error can be communicated in the output as shown below.

<p align="center">
   <img width="500" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_22_RAM_TESTO.png">
</p>
 
For instance, a simulation of 8 vCPU with 1 Gb of RAM for each vCPU is pursued for a very complicated simulation. After already 20 minutes of simulation, it is possible to see by the RAM usage graph that the picked RAM wasn’t enough, since the used line crosses the available memory (picture below).

<p align="center">
   <img width="400" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_23_RAM_bad_2.png">
</p>
 
In this case it is easy to understand that the simulation has to be stopped and restarted assigning more RAM. 4 Gb for vCPU would be enough.
