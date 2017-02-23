## Contents
1. <a href="#binaries">Available endpoints</a>

<a name="endpoints" />
## Available endpoints
At the moment the available endpoints of the API are:
* [POST] login
* [GET] check-token
* [GET] atm
* [GET] assiduity
* [GET] grades/{type}
* [GET] schedule

Every time the endpoint is called the system verifies that the data for the given user is stored in the database. If it's not it will call the Web Service therefore it may take a while longer, otherwise, it reads from the database and returns the correspondent value.