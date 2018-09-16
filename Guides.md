## Application Structure

A CUK application needs to obey certain rules to allow boot process to run properly. This include a good understanding of where you should put your files.

### Project Directory

Project directory, or application folder, or `app-dir` is the directory to hold all your application files. It is the directory where you put `package.json`. It is the root. 

So to create a CUK application, you need to:

- `$ mkdir myapp` create a new application with `myapp` to be the `app-dir`
- `$ cd myapp` goto your newly created, empty `app-dir`
- `$ npm init` start making `package.json` by answering mandatory questions
- `$ npm install --save @rappopo/cuk` install CUK Core Loaders
- then install as many CUK packages as you need `$ npm install --save @rappopo/cuk-http ...`
- `$ nano index.js` or open your favorite editor to create your boot file named `index.js`
- put these on it and save:
  ```js
  'use strict'
  const boot = require('@rappopo/cuk/boot')
  boot().then(cuk => {})
  ```
- `$ node index.js` or `$ npm start` to start CUK

After a while, boot process completed and your application is ready to serve.

### Data Directory



## Packages

### Boot Process

### CUKS Loaders

## HTTP Server

### KoaJS

### Middleware

### Session

### Security

## Static Resources

### Public Folder

### Static Resources

## Routes

## View Engine

### Skinning

## Database

### Connection

### Schema

### Fixture

### Hooks

## User Authentication

### Role & Permission

## REST Api

## Internationalization

## Logging

### Access Log

## Task Scheduler

## More