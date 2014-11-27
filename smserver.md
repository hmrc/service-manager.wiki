#SM Server
Service Manager also has a feature for allowing integration tests and remotely starting services

run 
```
smserver
``` 
and it will run a service that can fire up services on demand

## API

| Path                                   | Supported Methods | Description  |
| -------------------------------------- | ------------------| ------------ |
|```/ping```             |        GET        ||
|```/start```             |        POST        || Start up a set of services, see example below
|```/stop```             |        POST        ||
|```/version_variable```             |        GET        ||

### Start Example

```
[
    {"serviceName": "TEST_ONE", "runFrom": "SNAPSHOT"},
    {"serviceName": "DROPWIZARD_NEXUS_END_TO_END_TEST", "runFrom": "SNAPSHOT"},
    {"serviceName": "PLAY_NEXUS_END_TO_END_TEST", "runFrom": "SNAPSHOT"},
    {"serviceName": "PLAY_NEXUS_END_TO_END_TEST", "runFrom": "SNAPSHOT", "appendArgs" = [ "-Dfoo=bar" ]}
]
```
