# API V2 INTRODUCTION

Full documentation for API v2 can be found directly in the [web App](https://cloud.cfdfeaservice.it/en/catuser/view-api) if your user has been anabled to use it.

## APIKEY AND API v2

You APIKEY can be found under the [profile page](Integration-with-third-part-software---APIKEY). APIKEY has to be passed to EVERY api call as a header argument. The correct way to do that is:

`-H 'X-API-key: $apikey'`

So, an example call becomes:

`curl -X GET https://cloud.cfdfeaservice.it/api/v2/simulation/view-cpu -H 'accept: application/json' -H 'X-API-key: $apikey'`

## USING THE SWAGGER

It is possible to test the use of each API directly on the Swagger. To do so you need to click on the "Try it out" button to enter the test mode of the API as shown on the following image:

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/APISwagger-1.jpg">
</p>

After that, some of the API might require you to enter a json file (for example the ADD a new simulation one). In such a case it is possible to edit this json using the assigned editor as in the following image.

<p align="center">
   <img width="600" src="https://github.com/CFD-FEA-SERVICE/CloudHPC/wiki/images/APISwagger-2.jpg">
</p>

Once you are happy with the settings, you can test the API clicking on "EXECUTE". Under the "Response" section you can see the response code and body of the API call you have just made.

## SUGGESTED WORKFLOWS

### UPLOAD A FILE

### POST A NEW SIMULATION

### DOWNLOAD RESULTS