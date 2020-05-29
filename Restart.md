The CFD FEA Service web-app doesn’t have a Restart setting included, hence to restart a file you have to modify your script in local. To Restart a script, it is necessary to modify the original script adding the proper restart string. The original file should be deleted from its storage folder. The modified script should be re-uploaded and substitute the original script in its folder on the web-app STORAGE list. Then, start a new simulation, running the same folder. The simulation will start from the last time step saved, and the results will be updated and not delated. Even the monitoring graphs will continue as if the simulation was never stopped.

The restart skill is possible only if the original simulation was interrupted with the soft stop or if it was simply completed. If the simulation restarted correctly the time step will proceed after the following message (in case of FDS).

![](images/FIG_20_RESTART.png)

The restart string to add in the script is different for each software.

* **Fire Dynamic Simulator**

The file to modify is the script .fds. It is necessary to delete this file from the storage folder and re-upload it with the following string added.

     &MISC RESTART=.TRUE. /

The original fds file, usually should have a string that specifies a time step, at each the restart file is saved during the analysis.

     &DUMP DT_RESTART=300.0 /


* **OpenFOAM**

The file to modify and substitute is the file controlDict located in the System Folder. This is the one collecting the information for restart. In the script the following restart string should be added:

     startTime      latestTime;

This string means that the simulation would restart from the results in the last time folder saved.


* **Code ASTER** 

The script to modify in local and substitute in the web-app's STORAGE folder is the file .comm. To restart the file you need to add the string:

     POURSUITE()
