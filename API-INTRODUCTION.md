Current API version is “2”. This number has to be replaced to every call in the API that follows. As example the following API:

> curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/simulation \
  -H 'api-key: {api_key}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

becomes:

> curl -X GET https://cloud.cfdfeaservice.it/api/v1/simulation \
  -H 'api-key: {api_key}' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json'

Furthermore, every API requires an _{api_key}_ that has to be provided by the user. Api_key is available in the user account page as described in the following image:

![](images/APIKEY.jpg)

The cloud HPC system also provide a lincense file - a JSON with username and apikey - which can be used to avoid mistakes by the user when copying and pasting its apikey.

Every API has the possibility to pass the API_KEY both via the URL address or via the HEADER of a CURL call as follows:

|Mode | API call|
| ------------- | ------------- |
|URL|curl -X GET --header 'Accept: application/json' 'https://cloud.cfdfeaservice.it/api/v{version}/simulation?api_key={api_key}|
|Header|curl -X GET https://cloud.cfdfeaservice.it/api/v{version}/simulation -H 'Accept: application/json' -H ‘api-key: {api_key}’|

In general it is recommendable to pass the API_KEY via the file HEADER. Please take this into consideration when using the API. Beside this guide, more details can be found at the [following link](https://cloud.cfdfeaservice.it/api/v1/explorer).
