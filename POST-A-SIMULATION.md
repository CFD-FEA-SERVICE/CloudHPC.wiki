In order to launch a simulation you can do as follows:

> curl -X POST https://cloud.cfdfeaservice.it/api/v{version}/simulation \
  -H 'api-key: {api_key}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
        "data": {
                "cpu": "1",
                "ram": "standard",
                "folder": "{folder}",
                "script": "{script}"
        }
}'

The options available are the following:

| VARIABLE | OPTIONS |
|----------|---------|
| CPU      | 1, 2, 4, 8, 16, 32, 64, 96 |
| RAM      | standard, highcpu, highmem |
| SCRIPT CodeAster  | codeAster-13.4, codeAster-13.6 |   
| SCRIPT FDS        | fds6.3.0, fds6.7.0, fds6.7.1, fds6.7.4 |
| SCRIPT OpenFOAM   | openFoam-of5, openFoam-of6, openFoam-of7 |
| SCRIPT Snappy     | snappyHexMesh-of6, snappyHexMesh-of7 |

The response body of every call of this API is the ID of the simulation launched.

# STOPPING A SIMULATION

Currently there are two possible STOP to terminate the execution of a simulation:
* HARD STOP is available [kills the simulation]. In order to call it:

> curl -X PUT https://cloud.cfdfeaservice.it/api/v{version}/simulation/{id}/stop \
-H 'Accept: application/json'
  -H 'api-key: {api_key}'
  -d '{
        "data": {
                "signal": "SIGINT"
        }
}'

* SOFT STOP is available [stop simulation at current iteration and save results]. In order to call it:

> curl -X PUT https://cloud.cfdfeaservice.it/api/v{version}/simulation/{id}/stop \
-H 'Accept: application/json'
  -H 'api-key: {api_key}'
  -d '{
        "data": {
                "signal": "SIGTSTP"
        }
}'

Note that SOFT STOP can take several minutes before everything is completed as it involves, among other tasks, stopping the executable, saving the current iterations and uploading everything into the storage.