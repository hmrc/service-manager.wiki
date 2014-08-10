#SM Server
Service Manager also has a feature for allowing integration tests and remotely starting services

run 
```
smserver
``` 
and it will run a service that can fire up services on demand

## API

| Path                                   | Supported Methods | Example  |
| -------------------------------------- | ------------------| ------------ |
|```/ping```             |        GET        ||
|```/start```             |        POST        ||```[{"serviceName": "TEST_ONE", "runFrom": "SNAPSHOT"},
                               {"serviceName": "DROPWIZARD_NEXUS_END_TO_END_TEST", "runFrom": "SNAPSHOT"},
                               {"serviceName": "PLAY_NEXUS_END_TO_END_TEST", "runFrom": "SNAPSHOT"}]```
|```/stop```             |        POST        ||
|```/version_variable```             |        GET        ||
