In order to launch a simulation you can do as follows:

> curl -X POST https://cloud.cfdfeaservice.it/api/v{version}/simulation \
  -H 'api-key: {api_key}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
        "data": { 
                "cpu": "{cpu}",
                "ram": "{ram}",
                "folder": "{folder}",
                "script": "{script}"
        } 
}'

The response body of every call of this API is the ID of the simulation launched.

## Arguments vCPU, RAM, SCRIPTs

In order to retrieve the values of vCPU/RAM/SCRIPTs available to execute a simulation, it is possible to use the following API:

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/simulation/cpu \
                         -H "api-key: {api_key}" \
                   --header 'Accept: application/json'

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/simulation/ram \
                         -H "api-key: {api_key}" \
                   --header 'Accept: application/json'

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/simulation/scripts \
                         -H "api-key: {api_key}" \
                   --header 'Accept: application/json'

The latest argument is the FOLDER where we want to execute the simulation. This argument can be obtained from the [NAVIGATION IN THE STORAGE](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/NAVIGATION-IN-THE-STORAGE), once we have uploaded at least one folder.

## REG and PRE instances

For the users which have enabled the REG/PRE selection it is possible to determin which instance type they are using by adding the appropriate property _**nopre**_ in the "data" section of the json input.

The possible selections are:

* _"nopre": 0_ -> uses PREEMPTIMBLE instance type
* _"nopre": 1_ -> uses REGULAR instance type

In order to execute a simulation on PRE instance just type the following command:

> curl -X POST https://cloud.cfdfeaservice.it/api/v{version}/simulation \
  -H 'api-key: {api_key}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  -d '{
        "data": { 
                "cpu": "{cpu}",
                "ram": "{ram}",
                "folder": "{folder}",
                "script": "{script}",
                "nopre": 0
        } 
}'

# RUNTIME CONTROL

At any time it is possible to execute some runtime commands which gives control of the process. The runtime options are:

* HARD STOP: kills the simulation without saving anyting on the storage. In order to call it:

> curl -X PUT https://cloud.cfdfeaservice.it/api/v{version}/simulation/{id}/stop \
-H 'Accept: application/json' \
  -H 'api-key: {api_key}' \
  -d '{
        "data": {
                "signal": "SIGINT"
        }
}'

* SOFT STOP: stops simulation at current iteration and save results. In order to call it:

> curl -X PUT https://cloud.cfdfeaservice.it/api/v{version}/simulation/{id}/stop \
-H 'Accept: application/json' \
  -H 'api-key: {api_key}' \
  -d '{
        "data": {
                "signal": "SIGTSTP"
        }
}'

Note that SOFT STOP can take several minutes before everything is completed as it involves, among other tasks, stopping the executable, saving the current iterations and uploading everything into the storage.

* SYNC: saves current results on the storage and proceeds the simulation. In order to call it:

> curl -X PUT https://cloud.cfdfeaservice.it/api/v{version}/simulation/{id}/sync \
-H 'Accept: application/json' \
  -H 'api-key: {api_key}' \
  -d '{ 
        "data": { 
                "signal": "SIGQUIT" 
        } 
}'