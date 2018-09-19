One of CUK's main goals is to have a complete modularity. One big app should be built piece by piece with modules designed for one specific job. Those modules need to also be reusable, meaning the same module can be used to form another one big app without modification. If one needs some adjustments, it could be achieved through an easy to maintain configuration file.

It just like Lego bricks system: put many small bricks to form a thing. And that's what CUK wants to achieve: 
- If you want to make a web app, then you need [CUK HTTP](https://github.com/rappopo/cuk). 
- If you want to serve static files, you add [CUK Static](https://github.com/rappopo/cuk-static). 
- Need database connectivity? Put [CUK Model](https://github.com/rappopo/cuk-model) in it. 
- And [CUK Route](https://github.com/rappopo/cuk-route) so you can build web route easily. 
- And [CUK Log](https://github.com/rappopo/cuk-log) so you know who's visiting your site. 
- And.. and... and by now you've certainly got the picture, don't you?

## CUK Package

CUK package is just a normal npm package. To be considered as a valid CUK package, it must obey:

- package name must consist one of the following name pattern:
  - `@rappopo/cuk-*` for packages released by me
  - `rcuk-*`, `*-rcuk-*`, `rappopo-cuk-*` or `*-rappopo-cuk-*` for packages made by community members
- everything in CUK shares a common practice. Codes are wrapped in a function with `cuk` parameter as its arguments. `cuk` itself is variable that holds **the mother of all evils** :imp: :scream: 
- it needs to have `index.js` in package root and contain at least the following snippets:
  ```js
  'use strict'
  module.exports = function (cuk) {
    return Promise.resolve({
      id: '<pkgId>'
    })
  }
  ```
- CUK sees your application itself is **also** a package with `pkgId` equals `app`. It'll also be treated the same as any other packages

More on this: [Package Development](Package-Development)

A package basically serves two purposes: **to provide** a new service (e.g: servicing HTTP middleware), and/or **to participate** in an existing service (e.g: adding more HTTP middleware). Let's go in details:

## Bootstrap File

Every CUK package that provide a service needs a bootstrap file. That is the `boot.js` file, located in the root directory of package. 

At boot, CUK'll go through all installed packages and look for those `boot.js` files. If found, its codes will get executed. 

The codes usually serve as foundations to create one or more services. The service files aren't part of the bootstrap file itself. They have to be stored in `cuks` folder ([see below](#cuks-folder)) followed by `<pkgId>` that owns this service. This service then starts to crawl looking for matched service files inside all `cuks` folder in **all* installed packages **and** your app. 

## `<pkgId>:<name>` pattern

To distinguish what service file belongs to which package, all functions/resources created by services files are named using `<pkgId>:<name>` pattern format:
- `pkgId` is the id of a package (incl. your app, that **always** equals to `app`) owning the service
- `name` is the name that is constructed automatically from file path using [lodash's `_.camelCase`](https://lodash.com/docs/4.17.10#camelCase) function

This name pattern is so important in CUK and appears everywhere so I suggest you start to get used to it.

Example: CUK Core defines a service called [`helper`](Core-Package#service-helpers). At boot, CUK will looks for helper's service files in all `cuks/core/helper` folders and creates a long list of all helpers it found. You then can call a particular helper with name patterns below to get its underlying function/object:

|Helper call|Description|
|-----------|-----------|
|`helper('core:funcOne')(...)`|defined by `core` package with service file named `func_one.js`|
|`helper('dev:funcOne')(...)`|defined by `dev` package|
|...|

## Cuks Folder

`cuks` folder plays a big role in a CUK application. Located in root dir of any CUK package, it is the place where all service files reside and participate on service boot.

Let me gives you an example: you have routines that'll be called multiple times, and you want to protect some of your routes from unauthorised guest. It is immediately clear that the routines need to be written as service helpers while for your route protection HTTP middleware is the right answer.

Base on those facts, these are steps that needs to be done:
- Goto your `app-dir`
- `$ mkdir -p cuks/core/helper` because CUK Core (pkgId: `core`) owns Service Helpers
- `$ nano cuks/core/helper/my_routine.js` to create a helper named `app:myRoutine`
- Put these as its content:
  ```js
  module.exports = function (cuk) {
    return params => {
      // write your codes here
    }
  }
  ```
- Save it and later on you can call it like this: `helper('app:myRoutine')(params)`
- `$ mkdir -p cuks/http/middleware` because CUK HTTP (pkgId: `http`) owns HTTP Middleware
- `$ nano cuks/http/middleware/authenticate.js` to create a middleware named `app:authenticate`
- And put these snippet as its content:
  ```js
  module.exports = function (cuk) {
    return (opts) => {
      return (ctx, next) => {
        // your codes here
        return next()
      }
    }
  }
  ```
- Save it and later on you can use it in your [route files](Routes#route-path--files)
 
## Cuks Data Folder

There is also one particular `cuks` folder that behave differently. That is `cuks` folder located in `data-dir`. Its purpose isn't to participate on service boot, rather to make your `data-dir` to look more organized. If a package needs to store resources on `data-dir`, that is the place to do so.

For example, you start to develop a custom html-to-pdf package. Your package crawls for web contents, convert those to PDF documents, now where should you store the documents? Thats where `cuks` in `data-dir` plays its role. You need to put those in: `<data-dir>/cuks/<your-pkgId>`.


