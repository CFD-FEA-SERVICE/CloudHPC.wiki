In order to navigate through the storage you need to use the following method:

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/storage/{id}/list \
-H 'api-key:{api_key}' \
--header 'Accept: application/json' 

_{id}_ is the id of each single directory and its subfolders. If _{id}_ = 0 you will be returned the content of the root folder. Alternatively, it is possible to interrogate a single file/folder using its own name and location as follows.

> curl -X POST https://cloud.cfdfeaservice.it/api/v{version}/storage/view \
-H 'api-key: {api_key}' \
-H 'Content-Type: application/json' \
-H 'Accept: application/json' \
-d '{ "data": { "path": "{path}" } }'

Using this last method, it is possible to use the folder name, exactly as returned by the [simulation info](https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/SIMULATIONS-LIST) API call to get idea of the files contained in the case folder.

# ALL FILES AND FOLDERS INFO
In order to retrieve the info of ALL the files available in the storage, it’s possible to use the following command:

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/storage \
-H 'api-key:{api_key}' \
--header 'Accept: application/json' 

The resulting JSON file might be big, so use it carefully!

# SINGLE FILE INFO

It is also possible to get all the information of a single file with the following:

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/storage/{id} \
-H 'api-key:{api_key}' \
--header 'Accept: application/json' 

where, as before, _{id}_ is the file ID.