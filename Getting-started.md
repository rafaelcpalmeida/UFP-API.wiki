## Contents
1. <a href="#available-endpoints">Available endpoints</a>
2. <a href="#intro">Intro</a>
3. <a href="#instructions">Instructions</a>

## Intro 
These pages serve as the API's documentation. Available endpoints and setup instructions can be found below.

## Instructions
These are post-installation instructions. If you're looking for installation instructions refer to the [README](https://github.com/rafaelcpalmeida/UFP-API#instalation) file.

The [[POST] login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login) endpoint returns an `AES 256` encrypted string. It uses Lumen's built-in encrypt functions, more information can be found at [Lumen documentation](https://lumen.laravel.com/docs/5.4/encryption). In order to work properly the `APP_KEY` option of your `.env` file MUST be a 32 character randomly generated string.

The API also supports encrypted responses. In order to receive responses in the encrypted format, you have to pass the `encrypted` key with `true` as its value on the request payload.

## Using endpoints
When the endpoint requires authentication you must pass the given token, previously calling the [login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login) method, `json encoded` in the body payload.

E.g.:

```JSON
{ "token": "eyJpdiI6ImVoSkFFY2VFXC9NTGpcLzBjSVFubktqdz09IiwidmFsdWUiOiJcL0xXVzg0VndHSXF1NHptNExQcXZkOEdkdXIwSlFSU1FjQk9FQmNhR1JCVFBNcGRBazlWVG54XC8reWRQQ0Y4T1o3WmFua3pzeFlWcnJicmZJSldxK2hpVVN5QVJQNkttVm9POFJVZkQ0RE13aDBiUjNpZXFVUFZoWGt1N1VBR1ZQIiwibWFjIjoiMTQ0MWNlZTU4Zjg0OTY0ZDIxYzg5MmFlNDA3YmUxOWJkNTJkMzgxNTdmNWY4ZjEzZThkNzg4NjA5NzNlYTIwMSJ9" }
```

## Available endpoints

At the moment the available endpoints of the API are:
* [login](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#post-login)
* [atm](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-atm)
* [assiduity](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-assiduity)
* [exams](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-exam)
* [grades](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-gradestype)
* [menu](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-menulanguage)
* [queue](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-queue)
* [schedule](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-schedule)
* [teachers](https://github.com/rafaelcpalmeida/UFP-API/wiki/Endpoints#get-teachersparameters)