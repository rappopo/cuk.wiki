|Base|Boot|Coll|Config|Is|Make|
|--|--|--|--|--|--|
|[dump](#helpercoredumparg)|[bootDeep](#helpercorebootdeepopts)|[collSortBy](#helpercorecollsortbycollection-array-column)|[configLoad](#helpercoreconfigloaddir-basename)|[isSet](#helpercoreissetvar)|[makeChoices](#helpercoremakechoicesitem-separator-formatter)|
|[merge](#helpercoremergesrc-object)|[bootFlat](#helpercorebootflatopts)||[configExtend](#helpercoreconfigextendsrc-dest-basename-suffix)|[isPromise](#helpercoreispromisevar)|[makeError](#helpercoremakeerrorobject)|
|[pkg](#helpercorepkgid)|[bootDeepAsync](#helpercorebootdeepasyncopts)|||[isAsyncFunc](#helpercoreisasyncfuncfunc)|[makeHash](#helpercoremakehashdata-algorithm-encoding)|
|[pkgs](#helpercorepkgsfilter)|[bootFlatAsync](#helpercorebootflatasyncopts)||||[makeId](#helpercoremakeidalphabet-length)|
||||||[makeOptions](#helpercoremakeoptionspkgid-path-opts)|
||||||[makePkgId](#helpercoremakepkgiddir)|
||||||[makeRelDir](#helpercoremakereldirdir-appdir-replacer)|

|Object|Parse|Pkg|
|--|--|--|
|[objectDelProp](#helpercoreobjectdelpropobject-props)|[parseUnitOfTime](#helpercoreparseunitoftimeunit-assecond-asduration)|[pkgByDir](#helpercorepkgbydirdir)|
|[objectPickBy](#helpercoreobjectpickbyobject-byobject-key)||[pkgByName](#helpercorepkgbynamename)|
|||[pkgInstallDir](#helpercorepkginstalldirname-cwd)|
|||[pkgTokenSplit](#helpercorepkgtokensplitname-pattern)|

## helper('core:dump')(...arg)

console.log version for deep object. Usefull for debugging.

### Arguments

- `arg`: one or more object to inspect. *Required*

### Returns

None. Instead, it shows object tree on your console

## helper('core:merge')(src, object)

Deep clone `src` object and merge with `object`

#### Arguments

- `src`: source object to merge to. *Required*
- `object`: object to merge with. *Required*

#### Returns

Returns merged object

## helper('core:pkg')(id)

Find matched package by its id.

#### Arguments

- `id`: package ID. *Required*

#### Returns

Returns matched package or throws Error

## helper('core:pkgs')([filter])

Find all packages with matched `filter`. If `filter` is empty, returns all installed packages.

#### Arguments

- `filter`: Lodash filter. *Optional*

#### Returns

Array of matched packages or empty if none is found.

## helper('core:bootDeep')(opts)

## helper('core:bootDeepAsync')(opts)

## helper('core:bootFlat')(opts)

## helper('core:bootFlatAsync')(opts)

## helper('core:collSortBy')(collection, array[, column])

## helper('core:configExtend')(src, dest, basename[, suffix])

## helper('core:configLoad')(dir[, basename])

## helper('core:isAsyncFunc')(func)

## helper('core:isPromise')(var)

## helper('core:isSet')(var)

## helper('core:makeChoices')(item[, separator[, formatter]])

## helper('core:makeError')(object)

## helper('core:makeHash')(data[, algorithm[, encoding]])

## helper('core:makeId')([alphabet[, length]])

## helper('core:makeOptions')(pkgId, path[, opts])

## helper('core:makePkgId')(dir)

## helper('core:makeRelDir')(dir[, appDir[, replacer]])

## helper('core:objectDelProp')(object, props)

## helper('core:objectPickBy')(object, byObject[, key])

## helper('core:parseUnitOfTime')(unit[, asSecond[, asDuration]])

Parse unit of time. Supported suffix: `y`, `M`, `w`, `d`, `h`, `m`, `s`, `ms`, `q`, `years`, `months`, `weeks`, `days`, `hours`, `minutes`, `seconds`, `milliseconds`, `quarters`, `year`, `month`, `week`, `day`, `hour`, `minute`, `second`, `millisecond`, `quarter`.

#### Arguments

- `unit`: number or string with unit of time. *Required, mixed*
- `asSecond`: if it `true`, returns as seconds instead of milliseconds. *Optional*, defaults to `false`
- `asDuration`: if it `true`, returns as [Moment duration](https://momentjs.com/docs/#/durations/) instead. *Optional*, defaults to `false`

#### Returns

Depends on arguments above, it could be numeric seconds, Moment's duration, or (default) numeric milliseconds. It throws Error if it fails to parse or something bad happened.

#### Usage Example

```js
...
const { helper } = cuk.pkg.core.lib
const ms = helper('core:parseUnitOfTime')('24h') // or `24 h` or `24 hour` or `24 hours`
...
```

## helper('core:pkgByDir')(dir)

## helper('core:pkgByName')(name)

## helper('core:pkgInstallDir')(name[, cwd])

## helper('core:pkgTokenSplit')(name[, pattern])