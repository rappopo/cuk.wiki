Let's start with the easy one. Goto your `app-dir` and invoke this command below to install CUK Static, package that provides service to serve static resources:

```
$ npm install --save @rappopo/cuk-static
```

By default, static resources will be mounted in `/assets/*` virtual directory:
- `http://<domain>[:<port>]/assets/path/to/my/image.jpg` for resource belongs to application
- `http://<domain>[:<port>]/assets/<pkgId>/path/from/package.jpg` for resource belongs to a CUK package

To change the mount point and more, please [see here](https://github.com/rappopo/cuk-static/wiki/Install-&-Setup).

By default, your `<app-dir>/cuks/static/public` will be mapped as your app's public folder. This means that everything you put in this folder will be world readable/downloadable:

```
<app-dir>
  /cuks
    /static
      /contract.pdf       => http://.../assets/contract.pdf
      /image
        /cute-pic.jpg     => http://.../assets/image/cute-pic.jpg
        /logo.png         => http://.../assets/image/logo.png
      ...
```

Remember that your app is actually a CUK package too? The same thing goes here: if a public folder inside a package exists, it will be automatically mounted too: 

```
http://.../assets/pkg1/image/country.jpg
http://.../assets/pkg2/doc/manual.pdf
``` 

What if you want more folders to share as public folders? [Resource file](https://github.com/rappopo/cuk-static/wiki/Resource-File) is the answer:

- Assume you want to share an already existing jquery installation in ./node_modules/jquery/dist
- Start by creating its resource file in `<app-dir>/cuks/static/resource.json`
- Put these in it:
  ```
  {
    "/jquery": "./node_modules/jquery/dist"
  }
  ```
- Save it and restart CUK

Now your jquery is accessible through this url:

```
http://.../assets/jquery/jquery.min.js
```

For more info about static resources, please [click here](https://github.com/rappopo/cuk-static/wiki)