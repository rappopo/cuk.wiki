One of CUK's main goals is to have a complete modularity. One big app should be built piece by piece with modules designed for one specific job. Those modules need to also be reusable, meaning the same module can be used to form another one big app without modification. If one needs some adjustments, it could be achieved through an easy to maintain configuration file.

It just like Lego bricks system: put many small bricks to form a thing. And that's what CUK wants to achieve. 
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
- everything in CUK shares a common practice. Codes are wrapped in a function with `cuk` parameter as its arguments. `cuk` itself is THE mother of all evils :imp: :scream: 

- it needs to have `index.js` in package root and contain at least the following snippets:
  ```js
  'use strict'
  module.exports = function (cuk) {
    return Promise.resolve({
      id: '<pkgId>'
    })
  }
  ```

More on this: [Package Development](Package-Development)

A package basically serve two purposes: to provide a new service (e.g: servicing HTTP middleware), and/or to participate in an existing service (e.g: adding more HTTP middleware).

Before I go to the details, you need to know one thing first:

## CUK Loader

How could CUK knows that a package provide or participate in a service? 