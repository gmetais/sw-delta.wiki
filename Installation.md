You'll need to compile your own `sw-delta.js` Service Worker file, so that the library AND your configuration are both combine into a single JS file. This compilation is done with Browserify.


## Prerequisites

* NodeJS is installed on your system.
* Your project is npm ready (it has a package.json file). Otherwise, you need to `npm init` your project.


## Install Browserify and sw-delta

Get to your project's source and write:
```npm install browserify sw-delta --save-dev````


## Create your configuration file

Create a file called `standalone-sw.js` in your project's source. This is the source file that will be compiled, so there's no need to make it accessible on the internet. Copy the following code inside:

```js
var SwDelta = require('../../index');

var settings = {
    files: [
        '/assets/*.js'
    ],
    removeCookies: true
};

var swDeltaInstance = new SwDelta(settings);

self.addEventListener('fetch', swDeltaInstance.onFetch);

self.addEventListener('activate', function () {
    console.log('[sw-delta service worker] Activated');
});
```

## Adapt the settings to your needs

Change the settings object according to [the API](https://github.com/gmetais/sw-delta/wiki/api).

## Compile

Inside `package.json`, find the `"scripts": { }` object (create it if needed) and add this line:

```
"scripts": {
    "sw-delta-compile": "browserify -r ./<your path to>/standalone-sw.js:sw-delta --standalone worker > ./<destination path>/sw-delta.js"
}
```

## Compile

Now (and after each modification) to your settings. Get to your project's source and write:
```
npm run sw-delta-compile
```

If everything went right, you should find your newly created file at `./<destination path>/sw-delta.js`.