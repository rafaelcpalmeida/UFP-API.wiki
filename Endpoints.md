## [POST] login
## [GET] check-token
## [GET] atm
## [GET] assiduity
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the assiduity for the subjects the student attended in the current year.
```
{ "status" : "Ok", "message" : [ { "unidade" : "Algoritmos e Estruturas de Dados I", "tipo" : "PL", "assiduidade" : "78" }, { "unidade" : "Algoritmos e Estruturas de Dados I", "tipo" : "TP", "assiduidade" : "92" }, { "unidade" : "Algoritmos e Estruturas de Dados II", "tipo" : "PL", "assiduidade" : "100" }, { "unidade" : "Algoritmos e Estruturas de Dados II", "tipo" : "TP", "assiduidade" : "100" } ] }
## [GET] grades/{type}
## [GET] schedule