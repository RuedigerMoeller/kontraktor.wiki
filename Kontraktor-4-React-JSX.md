# React/JSX support

Kontraktor-Http comes with:

* jnpm: npm-reimplementation for automatic download and resolvement of es6 imports
* a JSX transpiler (for .jsx files)
* built in bundling+minification (optional: transpilation to es-5 with integrated google clojure compiler)
* a "live editing" / "hot reloading" feature which let's you modify .jsx files without losing application / component state

see example [here](https://github.com/RuedigerMoeller/InstrinsicReactJSX)

## Environment/tools

Development requires an up-to-date chrome/safari/firefox browser. I am testing with chrome dev tools, so its recommended to use chrome for development.

Requires a jdk 8, no node/npm installation is required.

## Development/Production mode

In **development mode**, http4k does not bundle single jsx files in order to ease debugging.
Transpiled files are available in a (virtual) debug folder. E.g. chrome:

[[img/k-react-dev.png]]

As one can see, jsx code is expanded in the transpiled files.

In **production mode** (same as usual) http4k just inlines and minifies everything, so
the example reduces to a single request (index.html) with a size of 100kb.

[[img/k-react-prod.png]]

## (J)NPM 

Kontraktor provides a pure java implementation of npm. Once an import is discovered inside a .jsx file, jnpm automatically installs required libraries and their dependencies in a 'node_modules' subdirectory on demand. 

differences to npm:
* only a flat 'node_modules' directory is used/search. Cascaded/global 'node_module' directories are not supported.
* jnpm does not read/write a 'package.json' file. Instead it reads 'jnpm.kson' where one can place version boundaries for specific npm modules (see example project). It's possible to use npm later on as jnpm's creates exactly the same folder structure as npm.
* in order to "make clean", just delete your 'node_module' and press refresh on the browser, jnpm will automatically download and reinstall all missing packages then.
* jnpm never updates node modules automatically (it sticks with the version found in local 'node_modules'). See 'make clean' above on how to update you local npm modules to newest versions.

Once the first request is done to a .jsx based webapp, jnpm will try to install missing libraries found in `import` statements. E.g. `ìmport React, {Component} from 'react'` will install react to configured node_modules dir if not already present.

**Example:** a http4k webserver config with jsx transpilation + http+websocket based API.
```java
Http4K.Build("localhost", 8080)
        .resourcePath("/")
            .elements("./src/main/web/client","./src/main/web/lib","./src/main/web/node_modules")
            .transpile("jsx",
                new JSXIntrinsicTranspiler(DEVMODE)
                    .configureJNPM("./src/main/web/node_modules","./src/main/web/jnpm.kson")
                    .autoJNPM(true)
            )
            .allDev(DEVMODE)
            .buildResourcePath()
        .httpAPI("/api", app)
            .serType(SerializerType.JsonNoRef)
            .setSessionTimeout(10_000) // extra low to showcase session resurrection
            .buildHttpApi()
        .websocket("/ws",app)
            .serType(SerializerType.JsonNoRef)
            .sendSid(true)
            .buildWebsocket()
        .build();
```

**Example:** jnpm.kson config
```
JNPMConfig {
  versionMap:
    {
      react :  "~15.6.1"
      react-dom :  "~15.6.1"
      material-ui: "~0.19.0"
    }
  repo: "http://registry.npmjs.org/"
  transformFunction: "React.createElement"
}
```

## Limits of ES6 Import emulation

Browser's do not yet implement ES6 import's and even then, without broad adaption of http 2.0
packaging and bundling will be required for web apps (to many sync http-get requests).

The intrinsic jsx transpiler only supports a subset (sufficient for frontend apps) of
the official spec.

Namely:
* The **export** keyword is ignored, instead kontraktor automatically exports all top level
objects of a .jsx file.
* **default exports** are supported
* the `*` operator in imports is not supported

Example for import/export syntaxes understood by kontraktor-jsx
```javascript
import { HashRouter, Route, Switch, Redirect } from 'react-router-dom'
import { AppActions,Store as AppStore } from "./store.jsx";
import React, {Component} from 'react';
export class AppStore extends EventEmitter { .. }
export default FeedsState;
```

In addition, the jsx parser does not provide too detailed error messages, so its recommended to
use a jsx validating IDE for editing (e.g. intellij).

## adding non-npm packages / libraries: klibmap

<b><i>Recommendation: If one makes use of kontraktor's "java-npm" implementation (or directly uses npm), definition of "klibmap" is superfluous.</b> 

Kontraktor-jsx supports a global map
 of `[library file name] => () => libraryObject` in order to "fake" imported library objects.
 
For javascript libraries exporting objects to global `window` object, it might be required to
construct a 'virtual' library object.

**Example** (see 'events' entry in klibmap):
```html
<!doctype html>
<html lang="" style="height: 100%;">

<head>
...
</head>

<body>

  <div id="root" style="align-items: stretch; width: 100%;"></div>

  <!-- manual import as es6 imports are shimmed for jsx files only -->
  <script src="kontraktor-common.js"></script>
  <script src="kontraktor-client.js"></script>

  <script>
    // in order to make UMD builds work with 'import' we need a map of library filename to library Object,
    // as libs arent loaded yet, provide lambdas
    klibmap = {
      react: () => React,
      history: () => History,
      reactRouterDom: () => ReactRouterDOM,
      events: () => { return {  // events exposes global objects, so we need to construct a virtual lib object
        EventEmitter: EventEmitter,
      }}
    };
  </script>

  <script src="index.jsx"></script>
  <!-- take care: in dev mode index.jsx is loaded deferred (side effect of document.write -->
</body>

</html>
```
an import statement like `import {Component} from 'react.js'` then simply looks up 
`klibmap['react']['Component']`. Note lib name is taken without the .js extension.
The polyfill still provides **proper scope encapsulation**: No definitions are leaked to the browsers
`window` object,

**object spread polyfill** (really important for react) can be turned off (in case browsers implement it)    
in `JSXParser.SHIM_OBJ_SPREAD`. Note '...' is only polyfilled for **objects** not arrays or argument lists.

**For all ES6 features beyond object spread and import/export you rely on the browser implementation** (e.g. ...rest) in development mode, for production use clojure compiler integration to transpile down to es5.

The code for klibmap lookup and spread polyfill can be tweaked by overriding `JSXIntrinsicTranspiler.getInitialShims()`.

#### configuring http4k

```java
Http4K.Build("localhost", 8080)
    .resourcePath("/")
        .elements("./src/main/web/client","./src/main/web/lib")
        .transpile("jsx", new JSXIntrinsicTranspiler(DEVMODE,!DEVMODE))
        .allDev(DEVMODE)
        .buildResourcePath()
    .httpAPI("/api", app)
        .serType(SerializerType.JsonNoRef)
        .setSessionTimeout(TimeUnit.MINUTES.toMillis(30))
        .buildHttpApi()
    .build();
```

if you go with the more opinionated kontraktor-web, the default configuration can be tweaked
either by app.kson configuration file or (for rare options) by overriding methods of `UndertowWebServerMain` 
which serves as a base class for your server start up Java main class.

#### Integrating 3rd party react libs

Kontraktor does shim node's npm require, if an import cannot be resolved, a lookup on npmjs website is done and missing packages and dependencies are installed.

see example [project](https://github.com/RuedigerMoeller/InstrinsicReactJSX)

Future releases of kontraktor/react might add
* intelligent runtime-adaptive bundling/slicing 
* add further optimization (e.g. google's clojure compiler for production mode)

## react with babel

Disclaimer: I am only testing under Linux, so there might be path related issues under windows or mac. Pls report.
