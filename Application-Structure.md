A CUK application needs to obey certain rules to allow boot process to run properly. This include a good understanding of where you should put your files.

## Project Directory

Project directory, or application folder, or `app-dir` is the directory to hold all your application files. It is the directory where you put `package.json`. It is the root. 

So to create a CUK application, you need to:

- `$ mkdir myapp` create a new application with `myapp` to be the `app-dir`
- `$ cd myapp` goto your newly created, empty `app-dir`
- `$ npm init` start making `package.json` by answering mandatory questions
- `$ npm install --save @rappopo/cuk` install CUK Core Loaders
- then install as many CUK packages as you need `$ npm install --save @rappopo/cuk-http ...`
- `$ nano index.js` or open your favorite editor to create your boot file named `index.js`
- put these on it and save:
  ```js
  'use strict'
  const boot = require('@rappopo/cuk/boot')
  boot().then(cuk => {})
  ```
- `$ node index.js` or `$ npm start` to start CUK

After a while, boot process completed and your console shows a giant :fist: symbol, meaning that your application is ready.

At boot, CUK automatically creates two directories underneath `app-dir` if they don't exist yet:
- `cuks` directory where you're going to put your own files to be booted automatically
- `data` directory which serves as data directory (see below)

Your project directories now looks like these:

```
/
  /home
    /user
      /myapp
        /cuks
        /data
          /config
          /cuks
          /tmp
        /node_modules
           /...
        /index.js
        /package.json
```

## Data Directory

Data directory or `data-dir` is a special folder to hold all your configuration files, upload folder, temporary files and many more. By default it'll be created automatically at start and is named `data` underneath your `app-dir`. Inside `data-dir` there are three subfolders automatically created: 

- `config` where all configuration files live
- `tmp` where all temporary files should be saved
- `cuks` where CUK packages save their own data (don't confuse: the same name, but this time is for data)

But sometimes you want to have a `data-dir` that lives outside the `app-dir`.

I work alot with Raspberry Pi in read-only filesystem lately. On this situation, I usually create two seperate partitions: root fs, which is read-only; and another one is a read/write partition for data.

In this case, CUK can be configured to run this way:

```
/
  /home
    /user
      /myapp
        /cuks
        /node_modules
           /...
        /index.js
        /package.json
/data
  /myapp
    /config
    /cuks
    /tmp
```

All you have to do is just put `DDIR` flag to `data-dir` above:

```
$ DDIR=/data/myapp node index.js
```

CUK will no longer use the default `data-dir`, instead it'll use the new one above. You can safely delete the default `data` directory under `app-dir` to avoid confusion.
