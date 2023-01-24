The CloudHPC makes the results of your simulations available through the STORAGE. Inside of it, you can find the folder chosen when running a simulation and, inside of this folder, the results of the analysis. Results are created and uploaded in the STORAGE folder on these conditions:

1. At the end of every simulation RUN (regardless of the final simulation status)
1. Every 10 hours of simulation RUN
1. When user clicks the "SYNC" button as showed in the following image.

<p align="center">
   <img width="400" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/SYNC.png">
</p>

By pressing SYNC on the simulation LOG you can find a specific log line saying partial result is being generated and uploaded onto the storage.

<p align="center">
   <img width="400" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_08_carico_2.png">
</p>
 
In order to download the results, you should open the folder in the storage and download the single results’ file, which is the following for each software:

* FDS.tar.gz

* OPENFOAM-solution.tar.gz
* OPENFOAM-constant.tar.gz
* OPENFOAM-system.tar.gz

* SATURNE-solution.tar.gz

* CODE-ASTER.tar.gz

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_09_dwonload_results.png">
</p>

## Handle tar.gz files on Windows

tar.gz files are compressed archive. This file format is being used because of its high capability of reducing the size of the files to download. There are specific software you can install on Windows to unpack the content of these files. Some of them are:

* [7zip](https://www.7-zip.org/download.html)
* [WinRar](https://www.win-rar.com/download.html?&L=11)
* [WinZip](https://www.winzip.com/it/download/winzip/)

Please make sure your computer has at least one archive manager installed before moving further. Once you finish download tar.gz file from the storage, to uncompress it just right click on the file and go to the archive manager (like 7zip in the example below) and select "Extract here" in the sub-window it appears. 

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/7zip-file-uncompress.jpg">
</p>

Some archive managers, such as 7zip among the ones suggested, after needs a double extraction: the first extraction is able to unpack the .gz file format and generates a .tar file, while the second extraction unpacks the .tar file.
