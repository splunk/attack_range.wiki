The serverless infrastructure in the Attack Range deploys a lambda function, a rest api and two DynamoDB tables. The Attack Range deploys an own developed lambda function which can be found [here](https://attack-range-appbinaries.s3-us-west-2.amazonaws.com/backend.zip).

This lambda function is a REST API backend for a notes application with the following endpoints:

### [url]/prod/
description: hello world
example: ````curl https://ia69sqylx6.execute-api.eu-central-1.amazonaws.com/prod/````  
response: ````hello```` 

## [url]/prod/public_notes
description: list all public notes of the application
example:

[url]/notes