## [POST] login
The endpoint is only available using HTTP POST method. It requires a valid `username` and `password` fields on the payload and will fail if the requirements aren't met.
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a AES 256 encrypted string the valid token for accessing the API methods.
```JSON
{ "status" : "Ok", "message" : "eyJpdiI6InNzRHgwZzN3XC92b0Z3K29cLzk1REZDZz09IiwidmFsdWUiOiJEb3pDekl4OFFORXRPTmRVUVlZRVNMVEtZdWQ4YmNuZ3BmT096RHRUdWdsTE15NDh1ak9STW85l3FLajJ6RlNkS05qR0NxM1ZCalVKZ1dqRlE5Mm9qK1A0eHArNWlKSzdrWnYzMTBWU3NtZU9kdENEaTVuQUx5V3lZQWRvNW8IeiIsIm1hYyI6Ijg2ODkwMzZmZTI0OTU0NTgyMDE3Y2U3OTViMmUwYmQ3YTk3ZGE1YmNiOWVkODEyNGVlMjMzZDE5YWM9MjRhYmIifQ==" }
```
If your authentication is unsuccessful you'll receive a message like:
```JSON
{ "status" : "Error", "message" : "Check your credentials" }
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
{ "status" : "Ok", "message" : [ { "Algoritmos e Estruturas de Dados I" : [ { "tipo" : "PL", "assiduidade" : "78" }, { "tipo" : "TP", "assiduidade" : "92" } ] }, { "Algoritmos e Estruturas de Dados II" : [ { "tipo" : "PL", "assiduidade" : "64" }, { "tipo" : "TP", "assiduidade" : "72" } ] }, { "Análise Numérica" : [ { "tipo" : "TP", "assiduidade" : "27" } ] }, { "Arquitetura de Computadores" : [ { "tipo" : "PL", "assiduidade" : "71" }] }] }
```
## [GET] exams
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing all of the exams that the student can attend.
```JSON
{ "status" : "Ok", "message" : [ { "2017-06-05" : [ { "assignee" : [ "André Ribeiro Pinto", "José Manuel Torres" ], "subject" : "Algoritmos e Estruturas de Dados II", "typology" : "EX", "course" : "INN2", "time" : "18:00", "room" : [ "208", "210" ] }, { "assignee" : [ "Feliz Ribeiro Gouveia", "José Manuel Torres", "Luis Borges Gouveia", "Nuno Magalhães Ribeiro", "Paulo Rurato", "Pedro Sobral", "Rui Silva Moreira" ], "subject" : "Laboratório de Projeto Integrado", "typology" : "EX", "course" : "INN3", "time" : "20:00", "room" : [ "205" ] } ] } ] }
```
## [GET] grades/{type}
Please check bellow the accepted `types` when using the `[GET] grades` endpoint.
### {final}
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
#### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing all of the final grades for the student.
```JSON
{ "status" : "Ok", "message" : { "CET" : { "Programação de Aplicações WEB" : [ { "unidade" : "Introdução à Algoritmia e Programação", "nota" : "12" }, { "unidade" : "Concepção e Implementação de Sítios Web", "nota" : "14" }, { "unidade" : "Sociologia e Ética da Web", "nota" : "14" }, { "unidade" : "Técnicas de Programação Estruturada para a Web", "nota" : "11" }, { "unidade" : "Fundamentos de Programação para a Web", "nota" : "15" }, { "unidade" : "Bases de Dados para a Web", "nota" : "14" }] } } }
```
### {detailed}

The endpoint is only available using HTTP GET method. It requires a valid token field on the payload and will fail if the requirements aren't met. To get a token please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)

#### Response

The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The message, if successful, is a JSON string containing all of the detailed grades for the student.
```JSON
{ "status" : "Ok", "message" : { "2011\/12" : { "Projecto Integrado de Aplicações Web do Lado do Cliente" : [ { "unidade" : "Projecto Integrado de Aplicações Web do Lado do Cliente", "elemento" : "Projecto de Grupo", "nota" : "16" }, { "unidade" : "Projecto Integrado de Aplicações Web do Lado do Cliente", "elemento" : "Teste Escrito", "nota" : "8.5" } ], "Comunicação Educacional para a Web" : [ { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_1", "nota" : "16" }, { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_2", "nota" : "13" }, { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_3", "nota" : "17" }, { "unidade" : "Comunicação Educacional para a Web", "elemento" : "Projeto_4", "nota" : "15" } ] } } }
```
## [GET] menu/{language}
The endpoint is only available using HTTP GET method. It doesn't require any kind of authentication. The languages supported are `pt` and `en`.
#### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the all of the available menus for every cafeteria.
```JSON
{ "status" : "Ok", "message" : { "Cantina FCS" : [ { "SEG" : [ " Creme de agrião ou Canja | Rissóis de marisco | Lombo assado" ] }, { "TER" : [ " Sopa de alho-francês ou Canja | Massa de atum | Alheira com batata a murro" ] }, { "QUA" : [ " Sopa de penca ou Canja | Peixe-espada assado | Esparguete à bolonhesa" ] }, { "QUI" : [ " Sopa de espinafres ou Canja | Red-fish no forno | Frango estufado" ] }, { "SEX" : [ " Creme de legumes ou Canja | Tentáculos de pota à lagareiro | Rolo de carne" ] } ], "Bar Sede" : [ { "SEG" : [ " Sopa de legumes | Filetes panados com salada russa | Massa à lavrador" ] }, { "TER" : [ " Sopa de nabos | Maruca à Bulhão Pato | Frango no churrasco" ] }, { "QUA" : [ " Sopa primavera | Posta de salmão com molho verde | Alheira com grelos" ] }, { "QUI" : [ " Sopa de couve-flor | Bacalhau com natas | Fêveras de porco grelhadas com cebolada" ] }, { "SEX" : [ " Sopa do cozido | Perna de lula assada | Lombinhos de frango panados" ] } ] } }
```
## [GET] queue
The endpoint is only available using HTTP GET method. It doesn't require any kind of authentication.
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the information of the attending queue at the request time.
```JSON
{ "status" : "Ok", "message" : { "A" : { "number" : 9, "last_update" : "18:48:00", "desc" : "Ingresso-Regime Geral", "waiting" : 0 }, "C" : { "number" : 56, "last_update" : "19:57:30", "desc" : "Secretaria de Alunos", "waiting" : 0 } } }
```
## [GET] schedule
The endpoint is only available using HTTP GET method. It requires a valid `token` field on the payload and will fail if the requirements aren't met. To get a `token` please refer to [[POST] Login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the schedule of the current semester for each day.
```JSON
{ "status" : "Ok", "message" : { "2017-05-02" : [ { "inicio" : "18:00", "termo" : "20:00", "tipo" : "TP", "sala" : "109", "unidade" : "Algoritmos e Estruturas de Dados II" } ], "2017-03-28" : [ { "inicio" : "18:00", "termo" : "20:00", "tipo" : "TP", "sala" : "109", "unidade" : "Algoritmos e Estruturas de Dados II" } ], "2017-05-03" : [ { "inicio" : "20:00", "termo" : "22:00", "tipo" : "PL", "sala" : "208", "unidade" : "Multimédia II" }, { "inicio" : "20:00", "termo" : "22:00", "tipo" : "TP", "sala" : "109", "unidade" : "Matemática II" } ] } }
```
## [GET] teachers/{parameters}
Please check bellow the accepted `parameters` when using the `[GET] teachers` endpoint.
### {all}
The endpoint is only available using HTTP GET method. It doesn't require any kind of authentication.
#### Response
The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The `message`, if successful, is a JSON string containing the names and initials for every teacher.
```JSON
{ "status" : "Ok", "message" : [ { "sigla" : "ABP", "nome" : "Abel Salgado" }, { "sigla" : "ADE", "nome" : "Adérito Seixas" }, { "sigla" : "API", "nome" : "Adriana Pimenta" }, { "sigla" : "JMC", "nome" : "Aguiar Coelho" }, { "sigla" : "COR", "nome" : "Alberto Correia" }, { "sigla" : "ALD", "nome" : "Aldina Manuela" }, { "sigla" : "NAR", "nome" : "Alexandra Arcanjo" }, { "sigla" : "IAS", "nome" : "Alexandra Martins" }, { "sigla" : "AEC", "nome" : "Alexandrine Carvalho" }, { "sigla" : "ALI", "nome" : "Alice Martins" }, { "sigla" : "AMB", "nome" : "Allison Byrne" }, { "sigla" : "ACP", "nome" : "Álvaro Campelo" } ] }
```
### {inital}

The endpoint is only available using HTTP GET method. It doesn't require any kind of authentication.

#### Response

The response is a JSON with the `status` and `message` keys. `status` indicates the status of the endpoint calling. The message, if successful, is a JSON string containing the contacts and the hours that the teacher can meet with students. Returns also the last time those information were updated.
```JSON
{ "email" : "csoares@ufp.edu.pt", "schedule" : { "Atendimento (Porto)" : [ "Quarta das 13:00 às 14:00", "Quarta das 16:00 às 18:00", "Quinta das 18:00 às 19:00" ] }, "name" : "Prof. Doutor Christophe Soares", "last_update" : "2017-01-29" }
```