When it comes to making a (web)route in KoaJS, your method may vary. There are in fact many outstanding libraries to help you creating routes easily, and I choose the most simplest one (in my opinion): [koa-router](https://github.com/alexmingoia/koa-router). Coupled with [koa-mount](https://github.com/koajs/mount) (which already bundled with CUK HTTP), it would become THE perfect answer of Koa routing problem.

Let's start by invoking this command in your `app-dir`:

```
$ npm install --save @rappopo/cuk-route
```

When you start CUK by now, Koa router class will be instantiated and made available to your app and all loaded packages.

If you ever want to do something with this class directly, just go and do like this:

```js
module.exports = function (cuk) {
  const { Router } = cuk.pkg.route.lib
  const { app } = cuk.pkg.http.lib
  const router = new Router({ 
    prefix: '/myroute'
  })
  router.get('/one', async ctx => {
    ctx.body = 'One!'
  })
  app
    .use(router.routes())
    .use(router.allowedMethod())
}
```

But that's too generic and boring. What about to use the CUK Route's way?

## Route Path & Files

In short:

- All your route files should live in `<app-dir>/cuks/route/*`
- Route path, by default, will be constructed automatically based on path and filenames
- Application route path start directly from the root, while package's route paths are prefixed with its `pkgId`
- [More on route path](https://github.com/rappopo/cuk-route/wiki/Route-Path)

Route file itself can be written in many forms:

- [Raw body content](https://github.com/rappopo/cuk-route/wiki/Route-File#raw-body-content) - the most basic one. Returned string will be assigned as `ctx.body` sent to the browser
  ```js
  module.exports = function (cuk) {
    ...
    return '<p>Your content here...</p>'
  }
  ```
- [View content](https://github.com/rappopo/cuk-route/wiki/Route-File#raw-body-content) - returned string is a [CUK View](https://github.com/rappopo/cuk-view/wiki) template name and its content will be rendered by view engine before sent to the browser
  ```js
  module.exports = function (cuk) {
    ...
    return 'app:/my/view'
  }
  ```
- [Simple object](https://github.com/rappopo/cuk-route/wiki/Route-File#simple-object) - returns an object like the following example (*recommended way*):
  ```js
  module.exports = function (cuk) {
    ...
    return {
      method: 'GET',
      middleware: 'app:routeMiddleware',
      path: '/my/custom/route/path',
      handler: async (ctx, next) => {
        ...
        ctx.render('app:/my/view')
      }
    }
  }
  ```
- [Array of simple objects](https://github.com/rappopo/cuk-route/wiki/Route-File#array-of-simple-objects) - returns an array of many route objects:
  ```js
  module.exports = function (cuk) {
    ...
    return [{
      method: 'GET',
      middleware: 'app:routeMiddleware',
      path: '/my/custom/route/path',
      handler: async (ctx, next) => {
        ...
        ctx.render('app:/my/view')
      }
    }, {
      ...
    }]
  }
  ```
- [Route object](https://github.com/rappopo/cuk-route/wiki/Route-File#route-object) - pretty much the same as above except it contains a global options for routes:
  ```js
  module.exports = function(cuk) {
    ...
    return {
      middleware: 'app:globalMiddleware',
      param: {
        globalParam: (globalParam, ctx, next) => {
          ...
          return next()
        }, ...
      },
      route: [
        {
          method: 'GET',
          middleware: 'app:routeMiddleware',
          path: '/my/custom/route/path',
          param: {
            routeParam: (routeParam, ctx, next) => {
              ...
              return next()
            }
          },
          handler: async (ctx, next) => {
            ...
            ctx.render('app:/my/view')
          }
        }, ...
      ]
    }
  }
  ```


