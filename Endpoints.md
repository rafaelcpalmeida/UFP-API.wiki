## [POST] login
The endpoint is only available using HTTP POST method. It requires a valid `username` and `password` fields on the payload and will fail if the requirements aren't met.
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a AES 256 encrypted string the valid token for accessing the API methods.
```JSON
{ "status" : "Ok", "message" : "eyJpdiI6InNzRHgwZzN3XC92b0Z3K29cLzk1REZDZz09IiwidmFsdWUiOiJEb3pDekl4OFFORXRPTmRVUVlZRVNMVEtZdWQ4YmNuZ3BmT096RHRUdWdsTE15NDh1ak9STW85l3FLajJ6RlNkS05qR0NxM1ZCalVKZ1dqRlE5Mm9qK1A0eHArNWlKSzdrWnYzMTBWU3NtZU9kdENEaTVuQUx5V3lZQWRvNW8IeiIsIm1hYyI6Ijg2ODkwMzZmZTI0OTU0NTgyMDE3Y2U3OTViMmUwYmQ3YTk3ZGE1YmNiOWVkODEyNGVlMjMzZDE5YWM9MjRhYmIifQ==" }
```
## [GET] check-token
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `valid` key, indicating whether the given token is valid or not.
```JSON
{ "Valid" : true }
```
## [GET] atm
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the details for MB payment.
```JSON
{ "status" : "Ok", "message" : { "Entidade" : "21497", "Total" : "202,53", "Referencia" : "017 287 998", "Termo" : "2017-02-25", "Inicio" : "2017-02-14" } }
```
## [GET] assiduity
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the assiduity for the subjects the student attended in the current year.
```JSON
{ "status" : "Ok", "message" : [ { "unidade" : "Algoritmos e Estruturas de Dados I", "tipo" : "PL", "assiduidade" : "78" }, { "unidade" : "Algoritmos e Estruturas de Dados I", "tipo" : "TP", "assiduidade" : "92" }, { "unidade" : "Algoritmos e Estruturas de Dados II", "tipo" : "PL", "assiduidade" : "100" }, { "unidade" : "Algoritmos e Estruturas de Dados II", "tipo" : "TP", "assiduidade" : "100" } ] }
```
## [GET] grades/{type}
Please check bellow the accepted `types` when using the `[GET] grades` endpoint.
### {finals}
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
#### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing all of the final grades for the student.
```JSON
{ "status" : "Ok", "message" : { "CET" : { "Programação de Aplicações WEB" : [ { "unidade" : "Introdução à Algoritmia e Programação", "nota" : "12" }, { "unidade" : "Concepção e Implementação de Sítios Web", "nota" : "14" }, { "unidade" : "Sociologia e Ética da Web", "nota" : "14" }, { "unidade" : "Técnicas de Programação Estruturada para a Web", "nota" : "11" }, { "unidade" : "Fundamentos de Programação para a Web", "nota" : "15" }, { "unidade" : "Bases de Dados para a Web", "nota" : "14" }] } } }
```
### {detailed}
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
#### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing all of the detailed grades for the student.
```JSON
{ "status" : "Ok", "message" : { "Comunicação Educacional para a Web" : { "2011\/12" : [ { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_1", "nota" : "16" }, { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_2", "nota" : "13" }, { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_3", "nota" : "17" }, { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_4", "nota" : "15" } ] }, "Produção de Conteúdos de Áudio e Vídeo para a Web" : { "2011\/12" : [ { "unidade" : "Produção de Conteúdos de Áudio e Vídeo para a Web", "elemento" : "Primeira Frequência", "nota" : "10" }, { "unidade" : "Produção de Conteúdos de Áudio e Vídeo para a Web", "elemento" : "Trabalhos Práticos", "nota" : "16" } ] } } }
```
## [GET] schedule
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the schedule of the current semester for each day.
```JSON
{ "status" : "Ok", "message" : { "2017-05-02" : [ { "inicio" : "18:00", "termo" : "20:00", "tipo" : "TP", "sala" : "109", "unidade" : "Algoritmos e Estruturas de Dados II" } ], "2017-03-28" : [ { "inicio" : "18:00", "termo" : "20:00", "tipo" : "TP", "sala" : "109", "unidade" : "Algoritmos e Estruturas de Dados II" } ], "2017-05-03" : [ { "inicio" : "20:00", "termo" : "22:00", "tipo" : "PL", "sala" : "208", "unidade" : "Multimédia II" }, { "inicio" : "20:00", "termo" : "22:00", "tipo" : "TP", "sala" : "109", "unidade" : "Matemática II" } ] } }
```