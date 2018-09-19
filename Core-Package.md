CUK Core package is the one that sets the basic foundation of any CUK apps. It defines and sets the boot process, it provides basic functions to build app & packages, and it'll be automatically installed when you try to install any CUK packages to your project because all CUK packages depend on this.

To force install this package, invoke this command inside your `app-dir`:

```
$ npm install --save @rappopo/cuk
```

This package also carries a handful of the most excellent, the most useful open source libraries ever created; without them CUK framework wouldn't be exists. These are automatically exposed too, so that application & packages could use them right away.

## Exposed Libraries

The following libraries are exposed and ready to use:

- `path`: instantiated with [`require('path')`](https://nodejs.org/api/path.html)
- `util`: instantiated with [`require('util')`](https://nodejs.org/api/util.html)
- `_`: instantiated with [`require('lodash')`](https://lodash.com/)
- `fs`: instantiated with [`require('fs-extra')`](https://github.com/jprichardson/node-fs-extra)
- `globby`: instantiated with [`require('globby')`](https://github.com/sindresorhus/globby)
- `moment`: instantiated with [`require('moment')`](https://momentjs.com/)
- `debug`: instantiated with [`require('debug')`](https://github.com/visionmedia/debug)
- `deleteEmpty`: instantiated with [`require('delete-empty')`](https://github.com/jonschlinkert/delete-empty)
- `CukError`: base class for all CUK Error

Usage example:

```js
'use strict'

module.exports = function (cuk) {
  const { _, moment } = cuk.pkg.core.lib
  const now = moment().format('YYYY-MM-DD HH:mm:ss')
  ...
}
```

## Boot Process

## Hooks

## Service Helpers

A helper is a service function designed to be easily called throughout packages and application. When CUK boots, it'll look for [`cuks/core/helper`](Packages#cuks-folder) folders on all packages (**including** the one in `<app-dir>`) and put those functions it found on CUK object tree.

A function named `helper`, (hence the name), specifically build to manage those helpers is then exposes as library in `cuk.pkg.core.lib` path.

All helpers are named after [`<pkgId>:<name>`](Packages#pkgidname-pattern) pattern format, where `pkgId` is the package ID that owns the helper and `name` is constructed automatically from file path with [lodash's camelCase](https://lodash.com/docs/4.17.10#camelCase) function.

### How to make one?

Helpers need to be put in `<app-dir>/cuks/core/helper`. So please do these steps below to create a helper:

- Goto your application directory
- `$ mkdir -p cuks/core/helper`
- `$ cd cuks/core/helper`
- `nano my_first_helper.js`
- Put this as content:
  ```js
  'use strict'
  
  module.exports = function(cuk) {
    return (name, agent) => {
      return `Hello ${name}, you're agent number ${agent}`
    }
  }
  ```
- Save it and after restart, CUK'll automatically assign a name for your helper: `app:myFirstHelper`

If you intend to create many helpers, it is advisable to groups those inside folders. CUK will obey and put those folders into consideration:

|File Path|Name|
|---------|----|
|/first||
|&nbsp;&nbsp;&nbsp;&nbsp;/type||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/item1.js|app:firstTypeItem1|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/item2.js|app:firstTypeItem2|
|&nbsp;&nbsp;&nbsp;&nbsp;/second||
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/item.js|app:secondItem|

### And how to call those helpers?

Anywhere in your app, do like this:

```js
module.exports = function (cuk) {
  const { helper } = cuk.pkg.core.lib
  ...
  const packages = helper('core:pkgs')()                         // calling existing helper from 'core' package
  console.log(packages)                                          // displays all installed packages
  const agent = helper('app:myFirstHelper')('James Bond', '007') // calling user created app helper
  console.log(agent)                                             // prints: Hello James Bond, you're agent number 007
  ...
}
```

### Where is the list of all available helpers in this package?

[Here](Helpers)

