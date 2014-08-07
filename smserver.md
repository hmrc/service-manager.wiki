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
|```/start```             |        POST        ||
|```/stop```             |        POST        ||
|```/version_variable```             |        GET        ||
