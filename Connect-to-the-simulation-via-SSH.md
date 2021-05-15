Advanced users can also connect via SSH to the instances where the simulation is running. This allows you to enter the instance and get full control of the running analysis. You are also given the possibility, for example, to create/edit/cancel files.

_CFD FEA SERVICE SRL can't take resposibility for the user actions taken when he enters the instance. In particular if you stop the simulation or delete all the results produced by the simulation, it's impossible to us to retrieve these information._

## Prerequisites

In order to get SSH access to the running simulations make sure you have correctly saved your public key into your profile such as described in the following image:

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/SSHkey.jpg">
</p>

In order to retrieve your public key on Linux based systems, you can just run the following command on a terminal:

`cat .ssh/id_rsa.pub`

## Connect via SSH

Once you have saved your public key to access via SSH to a running instance type the following command:

`ssh -X -o "StrictHostKeyChecking no" cloudhpc@SIMULATION_IP_ADDRESS`

where SIMULATION_IP_ADDRESS is reported in the "view" page of the running analysis. The same result can also be achieved using the script [cloudHPCexec](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki#for-advanced-users) by typing:

`cloudHPCexec -ssh SIMULATION_ID`