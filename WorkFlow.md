The Workflow for the proper use of the CloudHPC system of CFD FEA SERVICE, to run your simulations, is the following:
* **Create File**: First of all, the script[s] file[s] should be developed on your local computer. Before using the CFD FEA Cloud SERVICE, it is necessary to complete the model creation locally. The model script[s], input file[s], should be completed in your software.
Consider that each script to upload should have a different name. For instance, if you want to modify the script and re-upload it, without losing the results of the previous simulation, then you have to rename the file. Simulations of file with the same name, lead to losing the monitoring and simulation's results of previous analysis. This would not happen only if the script is implemented with the restart string (check Restart paragraph). If so, the simulation would not delete the previous results even if the script has the same name, because the simulation will continue from where it was stopped.

* **Upload File**: The input file should be uploaded in the web-app STORAGE available in your account. The script[s] can be uploaded in different ways as a single file or a compressed one.

* **Execute Analysis**: It is possible to run the analyses in the SIMULATION menu. To execute the analysis, it is necessary to size the computational power and memory. Therefore, assigning the amount of vCPU and RAM to use. These characteristics are chosen depending on the size of your simulations and it is possible to monitor your analysis while running, in order to optimize your choice.

* **Download results**: it is possible to download the results from the STORAGE menu. The results are uploaded by the web-app directly in the folder in which you uploaded the input file.

All these steps are explored in this Guide.
