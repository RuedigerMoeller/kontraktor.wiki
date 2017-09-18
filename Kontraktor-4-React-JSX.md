Table of Contents
=================

   * [React/JSX support](#reactjsx-support)
      * [react-intrinsic](#react-intrinsic)
         * [ES6 Import polyfill](#es6-import-polyfill)
            * [Development/Production mode](#developmentproduction-mode)
            * [Limits of ES6 import shim](#limits-of-es6-import-shim)
            * [klibmap](#klibmap)
            * [configuring http4k](#configuring-http4k)
            * [Integrating 3rd party react libs](#integrating-3rd-party-react-libs)
      * [react with babel](#react-with-babel)

# React/JSX support

Kontraktor-Http comes with two transpilers for

* **react-intrinsic**. This one uses a java implemented JSX Transpiler. No additional tools are required for this. The react intrinsic
transpiler relies on browser support for basic ES6 (classes). It only does react jsx transformations
and provides a polyfill for ES6 imports and the Object-spread operator. 
All modern browsers (Chrome, Safari, Edge)
support ES6 basic features (lambdas, proxies, classes) at time of writing.
Packaging + Minification is handled by the kontraktor webserver (prod/dev mode) without
requiring an extra build step.
* DEPRECTAED **react-babel**. This requires node6 and babel installed. It starts a demon in order to
make use of babel and browserifies extensive transpilation and packaging

## React-Intrinsic

Kontraktor contains a pure java implementation of npm, packaging and jsx-transpilation (with some limitations).

see a basic example [here](https://github.com/RuedigerMoeller/InstrinsicReactJSX) 

### (J)NPM 

Kontraktor provides a pure java implementation of npm. Once an import is discovered inside a .jsx file, jnpm automatically installs required libraries and their dependencies in a node_modules subdirectory on demand. It's also possible to directly use npm as kontraktors (production mode) bundler is capable to evaluate and bundle npm style library directories (node_modules) [however it's limited to a single node_modules dir per project, no node_modules_path, no hierarchical lookup].

Once the first request is done to a .jsx based webapp, jnpm will try to `npm install` missing libraries found in `import` statements. E.g. `ìmport React, {Component} from 'react'` will install react to configured node_modules dir if not already present. It's possible to specify version boundaries in a `jnpm.kson` file.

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

### ES6 Import polyfill

Browser's do not yet implement ES6 import's and even then, without broad adaption of http 2.0
packaging and bundling will be required for web apps.

#### Development/Production mode

In **development mode**, http4k does not bundle single jsx files in order to ease debugging.
Transpiled files are available in a (virtual) debug folder. E.g. chrome:

[[img/k-react-dev.png]]

As one can see, jsx code is expanded in the transpiled files.

In **production mode** (same as usual) http4k just inlines and minifies everything, so
the example reduces to a single request (index.html) with a size of 100kb.

[[img/k-react-prod.png]]

#### Limits of ES6 import shim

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

#### Klibmap

_**Recommendation: If one makes use of kontraktor's jnpm "java-npm" implementation (or directly uses npm),_**_
_**_definition of "klbimap" is superfluous. The easiest way is just to use npm or jnpm to manage dependencies. Kontraktor can properly resolve and package libraries contained in a node_modules subdirectory, it does not support more than one node_modules directories (so basically you need your own copy of node_modules per project)**_


It took like 17 years for the javascript ecosystem to unite onto a single import scheme, therefore several standards have evolved
which led to some pain and variation when using javascript libraries in a frontend app.
Depending on the import-flavour used, libs differ in packaging.

In order to support a proper polyfill, kontraktor-jsx establishes a map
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

**For all ES6 features beyond object spread and import/export you rely on the browser implementation** (e.g. ...rest).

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
