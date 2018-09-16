The following libraries are exposed and ready to use throughout applications & packages:

- `path`: instantiated with `require('path')`
- `util`: instantiated with `require('util')`
- `_`: instantiated with `require('lodash')`
- `fs`: instantiated with `require('fs-extra')`
- `globby`: instantiated with `require('globby')`
- `moment`: instantiated with `require('moment')`
- `debug`: instantiated with `require('debug')`
- `deleteEmpty`: instantiated with `require('delete-empty')`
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