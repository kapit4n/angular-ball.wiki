## /* Instal loopback*/
* npm install -g loopback-cli

## /* Run server */
* cd /project-path
* node .

## /* Run client */
* cd /project-path/client
* ng serve

## /* Create new model */
* lb model
* slc loopback:model

## /* Generate models SDK */
* npm install --save @mean-expert/{loopback-component-realtime,loopback-sdk-builder}
* cd to/loopback/project
* cd client

## /* Generate relations SDK */
* apic loopback:relation
* lb relation

## Build SDK
* cd angular-ball
* rm -rf client/sdk
* ./node_modules/.bin/lb-sdk server/server.js client/sdk

## /* Angular CLI*/
* [Angular CLI](https://github.com/angular/angular-cli)
* ng generate component my-new-component
* ng g module my-module
