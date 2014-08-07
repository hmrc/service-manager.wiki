Setting up
There are several configuration files:

config.json -> contains global config info
services.json -> the services that can be started by sm
templates.json -> template configuration for services
profiles.json -> groups of services to start and stop easily with one command
service-mappings.json -> Used for smserver for remote invocation on services

As a new user you will mostly care about services.json and config.json

config.json 
This is where you set your nexus repository details which sm uses to download and run binaries of services on your machine 

services.json
This is the meat of the operation, this file contains all of the services that are shared across your organisation. For example, let pretend we are working for a travel agency. This company has a TRAVEL_FRONTEND application, CUSTOMER_MICROSERVICE service and a PAYMENTS_MICROSERVICE. In this instance we would have a row for each microservice, the TRAVEL_FRONTEND may look like this:

`"TRAVEL_FRONTEND": {`
        `"name": "Frontend for allowing customers to testapps to peruse and purchase holidays over the internet",`
        `"type": "play",`
        `"location": "/travel-frontend",`
        `"hasServiceMappings": true,`
        `"defaultPort" : 8500,`
        `"hasMongo" : true,`
        `"healthcheck": {`
            `"url": "http://localhost:${port}",`
            `"response": ""`
        `},`
        `"sources": {`
            `"cmd": [`
                `"play",`
                `"start"`
            `],`
            `"extra_params": [`
                 `"-DFoo=false"`
            `],`
            `"repo": "git@github.com:organisation/travel-frontend.git"`
        `},`
        `"binary": {`
             `"artifact": "travel-frontend",`
             `"groupId":"foo/bar/foo/",`
             `"nexus": "/content/repositories/",`
             `"destinationSubdir" : "travel-frontend/target",`
             `"cmd": [`
                     `"./basicplayapp/bin/travel-frontend",`
                     `"-DProd.microservice.whitelist.useWhitelist=false",`
                     `"-DProd.mongodb.uri=mongodb://localhost:27017/somedb",`
                     `"-J-Xmx256m",`
                     `"-J-Xms256m",`
                     `"-J-XX:MaxPermSize=128m"`
            `]`
        `}`
    `}`

this config can then be stored in a shared repo and a different team, in a different part of the world could be responsible for this and you may be working on the PAYMENTS_MICROSERVICE. Now you dont even have to care about how to start this dependency up or if that changes, all you need to do is `sm --start TRAVEL_FRONTEND` and it will check out the code from the repo for you and start it up from source, nice! Alternativly pass the `-f` (binary) flag and it will download the binary from nexus and fire it up from binary.

So lets say we now have our several services set up in confignow in services.json, lets simplify how this might look in overview:

`{`
    `"TRAVEL_FRONTEND" : {`
       `...`
    `},`
    `"CUSTOMER_MICROSERVICE" : {`
       `...`
    `},`
    `"PAYMENTS_MICROSERVICE" : {`
       `...`
    `}`
`}`

So this sounds great, but suddenly the team working on the customer microservice has split the service into three giving us the below, oh no, now I have to start two more service which have to be communicated to me, everything i broken, nobody told me about the new services... but wait, not so fast sherlock :) 

`{`
    `"TRAVEL_FRONTEND" : {`
       `...`
    `},`
    `"CUSTOMER_STORE_MICROSERVICE" : {`
       `...`
    `},`
    `"CUSTOMER_REWARDS_MICROSERVICE" : {`
       `...`
    `},`
    `"CUSTOMER_FOO_MICROSERVICE" : {`
       `...`
    `},`
    `"PAYMENTS_MICROSERVICE" : {`
       `...`
    `}`
`}`

Enter profiles.json

This is a way to lump services together for common usages. In the first example we may have added a profile entry such as "TRAVEL_ALL" (below) which meanse we would have started with `sm --start TRAVEL_ALL`:

`{`
    `"ALL" : [ "*" ],`
    `"TRAVEL_ALL": ["TRAVEL_FRONTEND", "CUSTOMER_STORE_MICROSERVICE", "PAYMENTS_MICROSERVICE"],`
    `"CUSTOMER_DEV_PROFILE": ["CUSTOMER*"]`
`}`

so this means that the team that just added some more microservices just adds the new ones to the TRAVEL_ALL profile and nobody even needs to know that anything has changed, beautiful 

This brings us to service-manager-config
sm by default looks in $WORKSPACE/service-manager-config for its config, it can be customised. The easiest way to share config is to create a repo containing your config and check it outinto that location. Then each user can eith use the most recent version by pulling the repo occasionally or alternativly they can use any version in the repos history. It allows for a clean decoupling between the app and configurations.

More advanced configurations:

So your now using sm but your services.config is huge and full of duplicated configs. Theres an Ap... I mean config for that, templates.json. It's pretty simple, you just define a template, such as below. You can then remove all these duplicated configs in your services.json file and just add '"template" : "PLAY"' to your entry in services.json. sm takes the template first and then overlays the services.json config over the top of the template, so services.json takes precedence 

`{`
    `"DROPWIZARD" : {`
        `"type": "dropwizard",`
        `"versionEnv": "${SERVICE-ID}_VERSION",`
        `"pattern": "service.manager.serviceName=${SERVICE-ID}",`
        `"hasMongo": true,`
        `"hasServiceMappings": true,`
        `"healthcheck": {`
            `"url": "http://localhost:${port}/ping",`
            `"response": "pong"`
        `}`
    `},`
    `"PLAY": {`
        `"type": "play",`
        `"versionEnv": "${SERVICE-ID}_VERSION",`
        `"pattern": "service.manager.serviceName=${SERVICE-ID}",`
        `"hasMongo": false,`
        `"hasServiceMappings": false,`
        `"healthcheck": {`
            `"url": "http://localhost:${port}/ping/ping",`
            `"response": ""`
        `},`
        `"sources": {`
            `"extra_params": [`
                 `"-Drun.mode=Dev"`
            `],`
            `"cmd": [`
                `"sbt",`
                `"update",`
                `"start"`
            `]`
        `}`
    `}`
`}`

Great, so I want to fire up a service manually:

there is a contextual way to show how sm starts apps 
sm --showcmdfor SERVICE/PROFILE(s) (-f)

There is more???

Yes, sm also has a built in capability to help run integration tests. simply run smserver from the command line and it will open up a rest api on your machine...
This then allows your tests to request sm to start up an instance of any configured service on the machine to be used for testing against. The api is INSERT_HERE...
