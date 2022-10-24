If the input file was compressed or uploaded incorrectly, the following error will appear in the outputs of the simulation.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/FolderError.png">
</p>

To upload correctly a compressed file, two are the things you should pay attention to:

* Compress the file correctly

* Upload the file correctly

These two steps are described in detail in paragraph [“Upload of a compressed file”](Upload-of-a-Compressed-File). The main concept is that in the web-app the file should appear to be in a folder in the STORAGE list when uncompressed. Hence, if the file is collected in local in a folder that is then compressed, when it is uploaded in the web-app, it should not be inserted in a second folder, achievable by leaving the Dirname box empty. If the files are compressed by themself, hence when they are extracted, they will not be in a folder, then it is important to upload the compressed file in the storage creating a folder directly in the web-app. This is possible simply by adding the folder name in the Dirname box.
