
* **Fire Dynamic Simulator**

For FDS simulations it is possible to restart the simulation automatically without editing the input file. The script in fact detects the presence of a _.restart_ file produced by a precursor simulation and, in case, restart the simulation. It's important to monitor the frequency FDS saves restart files using the appropriate parameter in your .fds file:

    &DUMP DT_RESTART=300.0 /

* **OpenFOAM**

The file to modify and substitute is the file _controlDict_ located in the _system_ Folder. This is the one collecting the information for restart. In the script the following restart string should be added:

    startTime      latestTime;

This string means that the simulation would restart from the results in the last time folder saved. Note that, if you leave this option as a default in your controlDict file, it allows you to start from 0 or restart from the latest time depending just on the time steps saved for openFoam.

* **Code ASTER** 

The script to modify in local and substitute in the web-app's STORAGE folder is the file .comm. To restart the file you need to add the string:

    POURSUITE()
