Current API version is “2”. This number has to be replaced to every call in the API that follows. As example the following API:

Furthermore, every API requires an _{api_key}_ that has to be provided by the user. Api_key is available in the user account page as described in the following image:

![](images/APIKEY.jpg)

The cloud HPC system also provide a lincense file - a JSON with username and apikey - which can be used to avoid mistakes by the user when copying and pasting its apikey.

## SIMULATION STATUS

| CODE | NAME | Description |
|------|------|-------------|
|10    | COMPLETED | analysis terminated correctly |
|60    | ERROR     | analysis terminated with errors |
|20    | PENDING   | analysis submitted and waiting for the system to start it |
|30    | RUNNING   | analysis in progress |
|50    | STOPPED   | analysis terminated because of a “STOP” signal |
|40    | STOPPING  | analysis terminating due to a “STOP” signal |

