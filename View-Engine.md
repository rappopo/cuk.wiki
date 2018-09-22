Everyone should know that writing HTML output as string literal is boring and too cumbersome. There must be a way to avoid this mess: that's why folks from Mozilla created one of the most awesome view/templating engine called Nunjucks. And that's why [CUK View](https://github.com/rappopo/cuk-view/wiki) chooses to use Nunjucks as its view engine.

Goto your `app-dir` and install CUK view:

```
$ npm install --save @rappopo/cuk-view
```

Let's start with: where should you put your template files & utils? Like all CUK packages, they all go to [cuks folder](Packages#cuks-folder)

|Path|Description|
|----|-----------|
|`<app-dir>`|
|&nbsp;&nbsp;&nbsp;&nbsp;/cuks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/view|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/template|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/global|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/filter|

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
  ```javascript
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
- Use `<pkgId>:<name>` pattern also **inside** your templates (for macro, includes or extends):
  ```
  {% extends 'view:/layout' %}
  {% include 'app:/partials/header' %}
  <p>Hello world!</p>
  ```
  
## Globals & Filter

## Components