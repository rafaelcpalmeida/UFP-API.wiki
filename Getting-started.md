## Contents
1. <a href="#available-endpoints">Available endpoints</a>
2. <a href="#intro">Intro</a>
3. <a href="#instructions">Instructions</a>

## Intro 
These pages serve as the API's documentation. Available endpoints and setup instructions can be found below.

## Instructions
These are post-installation instructions. If you're looking for installation instructions refer to the [README](https://github.com/rafaelcpalmeida/UFP-API#instalation) file.

The [[POST] login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login) endpoint returns an `AES 256` encrypted string. It uses Lumen's built in encrypt functions, more information can be found at [Lumen documentation](https://lumen.laravel.com/docs/5.4/encryption). In order to work properly the `APP_KEY` option of your `.env` file MUST be a 32 character randomly generated string.

## Available endpoints
At the moment the available endpoints of the API are:
* [[POST] login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
* [[GET] atm](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-atm)
* [[GET] assiduity](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-assiduity)
* [[GET] grades/{type}](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-gradestype)
* [[GET] menu/{language}](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-menulanguage)
* [[GET] queue](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-queue)
* [[GET] schedule](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-schedule)