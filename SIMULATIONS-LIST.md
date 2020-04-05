
Using this API call you can get a full list of all simulations launched by the user. 

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/simulation \
  -H 'api-key: {api_key}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

The data returned in JSON format are here described:

| JSON fields| Description |
|------------|-------------|
{
  "id": 1, | 
  "mdate": "2019-04-12 20:05:08", |
  "user_id": 1, |
  "bucket": "bucket_name", |
  "cpu": 1, | N. of cores used |
  "ram": "standard", | RAM used |
  "nopre": 0, |
  "folder": "FOLDER_NAME", | FOLDER in the bucket |
  "mesh": null, |
  "script": "codeAster-13.4", | Software used |
  "clean": 0, |
  "idate": "2019-04-12 20:05:08", | Start date |
  "edate": "2019-04-12 20:05:15", | End date |
  "status": 60, | STATUS [See legend below] |
  "pid": 25979, |
  "tid": null, |
  "output": "", | LOG |
  "images": [] |Images [i.e. residuals, cpu, …] |
}

## SIMULATION STATUS

| CODE | NAME | Description |
|------|------|-------------|
|10    | COMPLETED | analysis terminated correctly |
|60    | ERROR     | analysis terminated with errors |
|20    | PENDING   | analysis submitted and waiting for the system to start it |
|30    | RUNNING   | analysis in progress |
|50    | STOPPED   | analysis terminated because of a “STOP” signal |
|40    | STOPPING  | analysis terminating due to a “STOP” signal |

# DATA OF A SINGLE SIMULATION
It is obviously possible to get info about one single simulation using the ID of the simulation. Obviously return data are similar to the ones defined above.

> curl -X GET 'https://cloud.cfdfeaservice.it/api/v{version}/simulation/{id} \
-H 'api-key: {api_key}' \
-H 'Accept: application/json' 

The data returned follows what expressed previously.