
    Please note: This page needs further improvment as is subject of change

The frontend utilizes a RESTful-API to retrieve historical and real-time data from the backend as well as to persist the users preferences.

All endpoints are available under subpaths of `/api`

To separate user data from the gathered data there are distinct endpoints for both of them, each defining their own versions as well. 

#Gathered data

All endpoints to the data api are available under subpaths of `/api` followed by `/data` and the api version, e.g. `/api/data/v1`. To always use the last version exchange the version code with the keyword _current_ as such `/api/data/current`

See the belonging reference for more details:
+ [data - version 1](https://github.com/OpServ-Monitoring/opserv-backend/wiki/RESTful-API-reference:-data-v1)

#User preferences

Similar to the data api, all endpoints to the preferences api are available under subpaths of `/api` followed by `/preferences` and the api version, e.g. `/api/preferences/v1`. To always use the last version exchange the version code with the keyword _current_ as such `/api/preferences/current`

See the belonging reference for more details:
+ [preferences - version 1](https://github.com/OpServ-Monitoring/opserv-backend/wiki/RESTful-API-reference:-preferences-v1)