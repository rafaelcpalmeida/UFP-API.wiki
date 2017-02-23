## Contents
1. <a href="#binaries">Available endpoints</a>

<a name="endpoints" />
## Getting Binaries
At the moment the available endpoints of the API are:
* [GET] atm
* [GET] atm
* [GET] atm
            $app->get('', 'APIController@getMB');
            $app->get('assiduity', 'APIController@getAssiduity');
            $app->get('grades/{type}', 'APIController@getGrades');
            $app->get('schedule', 'APIController@getSchedule');