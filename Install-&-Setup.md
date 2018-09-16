TL;DR:

- `$ mkdir <app-dir>` create new directory as application directory
- `$ cd <app-dir>` goto your app dir
- `$ npm init` init your app like any other node app
- `$ npm install --save @rappopo/cuk` install core loaders
- install as many CUK packages as you need: `$ npm install --save @rappopo/cuk-http ...`
- `$ nano index.js` to create your boot file
- put these on it and save:
  ```js
  'use strict'
  const boot = require('@rappopo/cuk/boot')
  boot().then(cuk => {})
  ```
- `$ npm start` to start CUK

