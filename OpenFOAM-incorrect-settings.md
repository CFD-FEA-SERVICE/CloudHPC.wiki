## decomposeParDict

In order to run your OpenFOAM analysis, if you use our default solvers, it is mandatory to use a correct settings of _decomposeParDict_. By default in fact the solver assumes:

* decomposition method: scotch
* numberOfSubdomains: automatically adjusted according to vCPU selected

If you use an incorrect settings, the simulation will return an error message through the output as follows:

`@@@ incorrect decomposeParDict file @@@`

In case you need help, it is possible to refer to our [template](https://github.com/CFD-FEA-SERVICE/CloudHPC/blob/master/template/OpenFOAM/system/decomposeParDict) and replace your current decomposeParDict with one that match the requests.

## controlDict

In order to correctly set-up your controlDict file, it is mandatory to remember:

* use '_application_' dictionary to specify the solver to use
* use '_functions_' in order to extract your monitoring parameters. Everything defined here which is returned during the executing in the postProcessing folder is converted into a graph by the solver at runtime.

It is recommandable to refer to this [template](https://github.com/CFD-FEA-SERVICE/CloudHPC/blob/master/template/OpenFOAM/system/controlDict) to guide yourself into set-up this file.
