To delete a single file [or folder] present in the storage we have to retrieve its ID using the abovementioned functionalities and then use the following API:

> curl -X DELETE https://cloud.cfdfeaservice.it/api/v{version}/storage/{id} \
  -H 'api-key: {api_key}' \
  -H 'Accept: application/json'

Obviously we have to detect the file [or folder] _{id}_ using the storage navigation methods.