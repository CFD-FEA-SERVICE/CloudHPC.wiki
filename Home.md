Welcome to the CloudHPC wiki!

CFD FEA SERVICE offers the use of a CloudHPC service to run Your scripts for CFD, FEM and other simulations. The scripts accepted are: codeAster, code Saturne, FDS, OpenFoam, paraview and snappyHexMesh. The innovative CloudHPC system (High Performance Computing) allows you to rent the computational capacity made available, in order to run heavy and long engineering analyses. This method permits you to run your simulations in Cloud, thus directly on the [web-app](https://cloud.cfdfeaservice.it/), avoiding the use of your own local computer for this process. The results would be generated in the Web-app and easily downloaded.

The offered service is restricted to only run the simulations, in order to:
* take advantage of the large computational capabilities offered to your disposition; 
* avoid using your own servers or computers; 
* saving time for the simulations’ duration given the possibility to monitor properly the advance of the analyses and optimize the use of the computation capacity available.

## For advanced users

_cloudHPCexec_ is a script which allows you to execute simulation directly from your Linux Terminal. To install it just follow the procedure here written:

     wget https://raw.githubusercontent.com/CFD-FEA-SERVICE/CloudHPC/master/exampleAPI/cloudHPCexec
     chmod ugo+x cloudHPCexec
     sudo rm /usr/local/bin/cloudHPCexec
     sudo mv cloudHPCexec /usr/local/bin

To get help:

    cloudHPCexec -help
