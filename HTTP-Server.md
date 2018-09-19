To provide a HTTP service on CUK app, you need to install [CUK HTTP](https://github.com/rappopo/cuk-http/wiki) first:

```
$ npm install --save @rappopo/cuk-http
```

## A normal KoaJS app

A CUK HTTP app is basically a normal [KoaJS](https://koajs.com/) based app. Nothing more, nothing fancy. CUK only provide you with tools & methods to make your life easier.

CUK HTTP comes with many KoaJS modules exposed through `cuk.pkg.http.lib`. You can then use those libraries directly like this:

```js
module.exports = function (cuk) {
  const { Koa, app, koaMount, koaCompose } = cuk.pkg.http.lib
  // do whatever you want with those vars
}
```

## Features

Configuration file is located in `<data-dir>/config/http.json`. It is NOT automatically created, therefore, if you want to change some settings you need to create it first and then do some customizations.

CUK HTTP also comes with the ability to automatically minify textual output such as HTML, CSS or JSON output. Whether you want this feature to be activated or not, you can easily set it in config file above.

## HTTP middleware

As a service provider, CUK HTTP offers its unique feature that allows you to create and maintain middleware easily. 

Middleware is something that is NOT automatically activated. You need to tell your app where and when it should be used. Middleware should also reusable so you don't have to write the same function all over the place. That's what CUK HTTP middleware becomes handy: all middleware functions have unique names, can be called anywhere in app **and** inside packages, and easily extendable.

This is how you define a middleware:

```js
// <app-dir>/cuks/http/middleware/my_middleware.js
module.exports = function (cuk) {
  return () => {
    return async (ctx, next) => {
      // write your codes here
      ...
      return next()
    }
  }
}
```

And this is how you use it inside [CUK Route](https://github.com/rappopo/cuk-route/wiki)'s route file:

```js
// <app-dir>/cuks/route/my_route.js
module.exports = function (cuk) {
  const { helper } = cuk.pkg.core.lib
  return [{
    method: 'GET',
    middleware: 'app:myMiddleware',                  // just put its <pkgId>:<name>
    handler: async ctx => {
      ctx.body = 'your response here'
    }
  }, {
    method: 'POST',
    middlware: 'http:bodyParser, app:myMiddleware',  // many middleware combined into one
    handler: async (ctx, next) => {
      ctx.body = ctx.request.body
    }
  }]
}
```

## More

More on this package, [please click here](https://github.com/rappopo/cuk-http)
