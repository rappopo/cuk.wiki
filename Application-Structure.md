A CUK application needs to obey certain rules to allow boot process to run properly. This include a good understanding of where you should put your files.

## Project Directory

Project directory, or application folder, or `app-dir` is the directory to hold all your application files. It is the directory where you put `package.json`. It is **the** root. 

So to create a CUK application, you need to:

- `$ mkdir myapp` create a new application with `myapp` going to be the `app-dir`
- `$ cd myapp` goto your newly created, empty `app-dir`
- `$ npm init` start making `package.json` by answering mandatory questions
- `$ npm install --save @rappopo/cuk` install CUK Core Loaders
- `$ npm install --save @rappopo/cuk-http ...` then install as many CUK packages as you need 
- `$ nano index.js` or open your favorite editor to create your bootstrap file named `index.js`
- put these on it and save:
  ```js
  'use strict'

  const boot = require('@rappopo/cuk/boot')
  boot().then(cuk => {})
  ```
- `$ node index.js` or `$ npm start` to start CUK

After a while, boot process completed and your console shows a giant :fist: symbol, meaning that your application is ready.

At boot, CUK automatically creates two directories under the `app-dir` if they don't exist yet:
- `cuks` directory where you're going to put your [service files](Packages#cuks-folder)
- `data` directory which serves as data directory (see below)

Your project directories now looks like these (on *nix system):

|Path|Description|
|----|-----------|
|/|Root partition|
|&nbsp;&nbsp;&nbsp;&nbsp;/home|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/user|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/myapp|Your `app-dir`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/cuks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/data|Your `data-dir`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/config|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/cuks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/tmp|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/node_modules|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/...|npm packages live here|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/index.js|Your bootstrap file|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/package.json|

## Data Directory

Data directory or `data-dir` is a special folder to hold all your configuration files, upload folder, temporary files and many more. By default it'll be created automatically at start and named `data`, located under your `app-dir`. Inside `data-dir` there are three subfolders automatically created: 

- `config` where all configuration files live
- `tmp` where all temporary files should be saved
- `cuks` where CUK packages save their own data (don't confuse: the same name, but this time is for data)

But sometimes you want to have a `data-dir` that lives outside the `app-dir`.

I work alot with Raspberry Pi in read-only filesystem lately. On this kind of situation, I usually create two separate partitions: root fs, which is read-only; and another one is a read/write partition for data.

In this case, CUK can be configured to run this way (on *nix system):

|Path|Description|
|----|-----------|
|/|Root partition|
|&nbsp;&nbsp;&nbsp;&nbsp;/home|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/user|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/myapp|Your `app-dir`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/cuks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/node_modules|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/...|npm packages live here|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/index.js|Your bootstrap file|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/package.json|
|/data|Data partition|
|&nbsp;&nbsp;&nbsp;&nbsp;/myapp|Your `data-dir`|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/config|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/cuks|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/tmp|

All you have to do now is just put `DDIR` flag to `data-dir` above:

```
$ DDIR=/data/myapp node index.js
```

CUK will no longer use the default `data-dir`, instead it'll use the new one above. You can safely delete the default `data` directory under `app-dir` to avoid confusion.
