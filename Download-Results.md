After the simulation is completed, the results are saved in the same folder of your input file in the STORAGE list. Results are created and uploaded in the STORAGE folder approximately every 2 hours.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FIG_08_carico_2.png">
</p>
 
If the folder is too large in dimensions, it is not allowed to download it all. While to download the results, you should open the folder in the storage and download the single results’ file, which would be the following for each software:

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
