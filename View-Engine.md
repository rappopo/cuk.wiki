Everyone should know that writing HTML output as string literal is boring and too cumbersome. There must be a way to avoid this mess: that's why folks from Mozilla created one of the most awesome view/templating engine called Nunjucks. And that's why [CUK View](https://github.com/rappopo/cuk-view/wiki) chooses to use Nunjucks as its view engine.

Goto your `app-dir` and install CUK view:

```
$ npm install --save @rappopo/cuk-view
```

Let's start with: where should you put your template files & utils? Like all CUK packages, they all go to [cuks folder](Packages#cuks-folder)

|Path|Description|
|----|-----------|
|`<app-dir>`|
|&nbsp;&nbsp;&nbsp;&nbsp;`/cuks`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/view`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/template`|Your template .njk files go here|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/global`|Your global variables or functions go here|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`/filter`|Your custom filters go here|

## View Path

Nunjucks always thinks that your views are in one or more template directory. And you use relative path to those directories to get access to your view files. Nunjucks then looks for your view file and the one that match at first, that's the one that Nunjucks is going to pick. Even when another file with the same name in different folder exists.

I don't like that. I like the `<pkgId>:<name>` pattern. It's short & precise. Nunjucks way gives me a big headache because of CUK's modularity concept where view directories are scattered all over the place.

So now forget about the Nunjucks way for a moment, this is how you're going to do in CUK:

- your view file
  ```html
  <!-- <app-dir>/cuks/view/hello/buddy.njk -->
  <p>Hello {{ name }}! How are you today?</p>
  ```
- your route file
  ```js
  // <app-dir>/cuks/route/hello_buddy.js
  module.exports = function (cuk) {
    return {
      handler: async ctx => {
        const locals = { name: 'James Bond' }
        ctx.render('app:/hello/buddy', locals)
      }
    }
  }
  ```

Like I said before, short & precise isn't it?

Couple of things to remember:

- You should use `.njk` as file extension for your view file. This is the only extension recognized by CUK view
- No need to put file extention in `ctx.render` method
- No camel cased name, straight to the file path
- Use `<pkgId>:<name>` pattern also **inside** your templates

## Template

CUK View is Nunjucks with [all its glories](https://mozilla.github.io/nunjucks/templating.html). Built-in tags & filters are supported out of the box. The only thing to remember is, when you're inside CUK template, to use `<pkgId>:<name>` pattern instead of pointing to template file directly:

```
<!-- <app-dir>/cuks/view/template/hello.njk -->
{% extends 'view:/layout' %}
{% include 'app:/partials/header' %}
<p>Hello world!</p>
```

## Globals & Filter

CUK View comes with a few useful global & filter functions added:

|Name|G/F|Description|Usage Example|
|----|----|-----------|-----|
|`helper`|G|[Service Helpers](Core-Package#service-helpers)|`{% set all = helper('core:pkgs')() %}`|
|`config`|G|Get package config|`{% set cfg = config('auth') %}`|
|`_`|G|Lodash functions|`{% set name = _.camelCase('James Bond') %}`|
|`ctx`|G|App context|`{{ ctx.request.body\|dump }}`|
|`split`|F|Split string to array|`{% set days = 'S,M,T,W,T,F'\|split(',') %}`|
|`push`|F|Push item to array|`{% set days = days\|push('S') %}`|
|`indexOf`|F|Item index in array|`{{ days\|indexOf('F') }}`|

As you can see above, CUK View is quite reckless & notoriously dangerous! So please use it with cautions!!

If you think that all those built-in functions above are not enough, you still have the chance to make your own variables & functions added. All you need to do is just writing a tiny wrapper around your code:

#### Custom Filter

- Name will be constructed automatically as camel cased `<pkgId>` and file path
- Your filter function:
  ```js
  // <app-dir>/cuks/view/filter/my_filter.js
  module.exports = function (cuk) {
    return (value, start, len) => {
      return value.substr(start, len)
    }
  }
  ```
- Filter call inside your template:
  ```html
  <!-- <app-dir>/cuks/view/template/my_tpl.njk
  {% set fullname = 'James Bond 007' %}
  <p>My name is {{ fullname|appMyFilter(6, 4) }}</p>
  ```

#### Custom Globals

- It may return either a variable or a function
- Name is constructed automatically as camel cased `<pkgId>` and file path
- Your globals wrapper:
  ```js
  // <app-dir>/cuks/view/global/my/super/secret_recipe.js
  const secret = '...my.super.secret.recipe...'
  module.exports = function (cuk) {
    return secret
  }
- To take advantage of app context `ctx`, wrap your wrapper with another function with parameter named `ctx`
  ```js
  // <app-dir>/cuks/view/global/body.js
  module.exports = function (cuk) {
    return ctx => {
      return ctx.request.body || {}
    }
  }
  ```
- Globals call inside your template:
  ```html
  <!-- <app-dir>/cuks/view/template/recipe.njk
  <p>My recipe for today: {{ appMySuperSecretRecipe }}</p>
  ```

## Components

Components is very similar to Nunjucks's macro: reusable chunk of contents wrapped inside a function. The difference is that components can be written with pure JavaScript and available straight after restart, on **all** templates.

Components is a huge topic, I can't summarize everything in a few paragraphs. Please [click here](https://github.com/rappopo/cuk-view/wiki/Components) for in depth infos.