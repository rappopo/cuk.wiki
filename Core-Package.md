## Service Helpers

A helper is a service function designed to be easily called throughout packages and application. When CUK boots, it'll look for [`cuks/core/helper`](Packages#cuks-folder) folders on all packages (INCLUDING the one in `<app-dir>`) and put those functions it found on CUK object tree.

A function named `helper`, (hence the name), specifically build to manage those helpers is then exposes as library in `cuk.pkg.core.lib` path.

All helpers are named after [`<pkgId>:<name>`]() pattern format., where:
- `pkgId` is the id of package owning the helper. In CUK, your application **is** actually also a package with id equals **`app`**
- `name` is the name that is constructed automatically from file path using lodash's `_.camelCase` function

Here is an example on how to call a helper:

```js
module.exports = function (cuk) {
  const { helper } = cuk.pkg.core.lib
  const packages = helper('core:pkgs')()
  console.log(packages) // will output all installed packages
  ...
}
```

## And how to make one?

Helpers always reside on `<app-dir>/cuks/core/helper`. So please do these steps below to create a helper:

- Goto your application directory
- `$ mkdir -p cuks/core/helper`
- `nano my_first_helper.js`
- Put this as content:
  ```js
  'use strict'
  
  module.exports = function(cuk) {
    return (name, agent) => {
      console.log(`Hello ${name}, you're agent number ${agent}`)
    }
  }
  ```
- Save it and after restart, CUK'll automatically assign a name for your helper: `app:myFirstHelper`

If you intend to create many helpers, it is advisable to groups those inside folders. CUK'll obey and put those folders into consideration:

```
/first
  /deep
    /fn1.js         => app:firstDeepFn1
    /fn2.js         => app:firstDeepFn2
/second
  /more.js          => app:secondMore
```



