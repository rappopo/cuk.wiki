Let's start with the easy one. Goto your `app-dir` and invoke this command below to install CUK Static, package that provides service to serve static resources:

```
$ npm install --save @rappopo/cuk-static
```

By default, static resources will be mounted in `/assets/*` virtual directory:
- `http://<domain>:<port>/assets/path/to/my/image.jpg` for resource belongs to application
- `http://<domain>:<port>/assets/<pkgId>/path/from/package.jpg` for resource belongs to a CUK package

To change the mount point and more, please [see here](https://github.com/rappopo/cuk-static/wiki/Install-&-Setup).

## Public Folder

