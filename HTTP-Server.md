To provide a HTTP service on CUK app, you need to install CUK HTTP first:

```
$ npm install --save @rappopo/cuk-http
```

A CUK HTTP app is basically a normal [KoaJS](https://koajs.com/) based app. Nothing more, nothing fancy. CUK only provide you with tools & methods to make your life easier (I certainly hope 🙏).

CUK HTTP comes with many KoaJS modules exposed through `cuk.pkg.http.lib`. You can then use those libraries directly like this:

```js
module.exports = function (cuk) {
  const { Koa, app, koaMount, koaCompose } = cuk.pkg.http.lib
  // do whatever you want with those vars
}
```

Configuration file is located in `<data-dir>/config/http.json`. It is NOT automatically created, therefore, if you want to change some settings you need to create it first and start some customizations.

CUK HTTP also comes with the ability to automatically minify textual output such as HTML, CSS or JSON output. Whether you want this feature to be activated or not, you can 
