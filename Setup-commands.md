## /* Run server */
* cd /project-path
* node .

## /* Run client */
* cd /project-path/client
* ng serve

## /* Create new model */
* slc loopback:model
## /* Generate models SDK */
* npm install --save @mean-expert/{loopback-component-realtime,loopback-sdk-builder}
* cd to/loopback/project
* cd client
* rm -rf client/sdk
* cd ..
* ./node_modules/.bin/lb-sdk server/server.js client/sdk

## Build SDK
* ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk

## /* Angular CLI*/
* [Angular CLI](https://github.com/angular/angular-cli)

