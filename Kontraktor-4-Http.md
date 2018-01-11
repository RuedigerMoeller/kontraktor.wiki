# Overview

This document focusses on building WebApp's based on kontraktor-http, for microservice related use cases, kontraktor-http just adds 2 new connectors in order to remote actors via http-long-poll and websockets. In addition it provides some annotations to implement REST services using the actor model (see examples).

An SPA backing Web Server is seen by kontraktor as an Actor which is remoted via Http or WebSocket and json-encoding.
By connecting, the (JS) client obtains a remote-reference to the main Server Actor. It might then call methods (=send Messages) on this remote reference. Its even possible to create "sub-actors" (e.g. subservices / session) and hand out references to those to the remote client (e.g. to hold per-client serverside state or credentials handling).

The Web Server (Http4k) enforces a pure Single Page Application model: It provides transpilation / bundling of a html client, and expects the client app to talk to the backend using the API provided by the remoted actors on server side. There is no server side html rendering at all. 

Kontraktor-http ..

* adds Http+WebSocket-Connectors (=remoting of Actors via Http/WebSockets + Json instead TCP/Binary)
* provides npm modules to connect java service(s) from nodejs or browser ('kontraktor-client')
* fundamentals of session handling/timeout/cleanup/resurrection for browser clients
* webserver incl. npm emulation, jsx transpilation, bundling

## Other Documents and examples:

[React/JSX/JNPM Example](https://github.com/RuedigerMoeller/InstrinsicReactJSX)

[Details on React/JSX Transpilation](https://github.com/RuedigerMoeller/kontraktor/wiki/Kontraktor-4-React-JSX)

[React starter templates and scaffolding](https://github.com/RuedigerMoeller/react-with-java-starter-templates)

[various example projects](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples)

# Communicating with Java-Actors from Browser

Example:
```javascript
import React, {Component} from 'react';
import ReactDOM from 'react-dom';
import {KClient} from 'kontraktor-client'; // java connectivity + required by hot reloading internally

export class App extends Component {
  [...]
  componentDidMount() {
    if ( ! this.server ) {
      this.kclient = new KClient().useProxies(false); // recommended for backward compatibility
      this.kclient.connect("/api")
        .then( (server,error) => { // KPromise (!, differs from ES6 promise unfortunately)
          if ( server ) {
            this.server = server;
            server.ask("greet", "me")
              .then( (greeting, error) => this.setState({ msg: greeting ? greeting : ""+error }) );
          } else
            this.setState({ msg: ""+error });
        });
    }
  }
  [...]
}
```

In order to model asynchronous communication, Promises and Callbacks are used. Kontraktor manages transparent mapping of Promises from Java to the JavaScript client.

## Case 1: server function returning nothing (fire and forget)

Java Server Side Actor:
```java
public void getData( String data ) {
    //[...]
}
```

Browser:
```javascript
server.tell("getDate", "data");
```

## Case 2: server function returning a Promise

Java Server Side Actor:
```java
public IPromise<String> greet( String whom ) {
    Promise result = new Promise();
    result.resolve("Hello "+whom);
    return result;
}
```

Browser:
```javascript
server.ask("greet", "me")
  .then( (greeting, error) => this.setState({ msg:greeting ? greeting : ""+error }) );
```

Note that the Promise class of kontraktor differs from ES6-Promises. Its created 'unresolved' and can be resolved/rejected by calling those methods explicitely.

## Case 3: server function using a Callback

**Note:** the callback has to be the last argument in the method and only one callback per method is allowed.

Example (from kontraktors hot-reloading FileWatcher.java also using remoted actors). Simple publish-subscribe
```java
    // uses callback and also returns KPromise
    public IPromise addListener(Callback fileWatcher) {
        watchers.add(fileWatcher);
        return resolve();
    }

    private void fireChange(String webPath) {
        // cleanup disconnected + fire to connected
        watchers = watchers.stream().filter( cb -> ! cb.isTerminated() ).collect(Collectors.toList());
        watchers.forEach( w -> w.pipe(webPath));
    }
```

Browser:
```javascript
const hmrcl = new KClient().useProxies(false);
let addr = "ws://" + window.location.host + "/hotreloading";
// subscribe to filewatcher
hmrcl.connect(addr, "WS").then((conn, err) => {
  if (err) {
    console.error("failed to connect to hot reloading actor on '" + addr + "'. Hot reloading won't work.");
    return;
  }
  conn.ask("addListener", 
    // callback
    (libname, e) => { 
      console.log("a file has changed _appsrc/" + libname);
      if (kimports[libname]) {
        // fetch new source and patch
      }
    }
  )
  // returned promise
  .then( (r, e) => {
      if (r)
        console.log('connected to hmr server');
      else
        console.log('could not subscribe to hmr server');
    });
  });
```

## ES6 Proxies

kontraktor-client optionally makes use of es6 proxies in order to enable seamless invocation of methods on a remote actor reference.

This is turned on by default (my bad), however I recommend to turn this off (browser compatibility).

```javascript
const kclient = new KClient().useProxies(false);
```

If this is turned **on** one can call methods on remote actor references directly instead of `tell` and  `ask` variants:

`server.tell( "methodname", arg0,arg1,.. )` can be written as `server.$methodname(arg0,arg1,..)`,
`server.ask( "methodname", arg0,arg1,.. )` can be written as `server.methodname(arg0,arg1,..)` when proxies are enabled.

>**Remote methods returning nothing (no return value, void) need to be called prepending a '$'**, else an empty
promise mapping will be created which might never get cleaned up (as no response is sent by remote party.

# En- and Decoding Java/JavaScript Objects

## use built in argument mapping 

```java
public void typeTest( int i, String s, double d, int intarr[], String strarr[], double darr[] )
```

```javascript
server.tell("typeTest", 1, "string", 4, [1,2,3], ["asd","ert"], [ "double", 1,2,3.23] );
```
**Note:** the double array needs marked explicitely in the first entry, else an int array will be assumed.

## Use `Unknown` on java side to receive arbitrary json structures

```java
public void typeTest1(Unknown unk)
```

```javascript
server.tell("typeTest1", {
  some: [1, "string", 4, [1,2,3], ["asd","ert"], [ "double", 1,2,3.23]], 
  stuff: 1, 
  and: { nested: 'Object'} 
});
```
Inspect the 'Unknown' instance in your java debugger and check the API to obtain the values.

**Caveat**: for numbers, the corresponding java type is narrowed to minimum. E.g. json '1' will be represented as Byte. When accessing numbers untyped always cast like `((Number)unknown.get("num")).intValue()`.

## Use fast-json-serialization to return/pass java objects to your javascript client

List/Maps/Arrays and serializable Pojo's can be returned by an Promise or Callback. Use the browser's debugger to explore the exact resulting json structure. 

## Advanced encoding/decoding

kontraktor client provides 'DecodingHelper' in order to ease the creation of valid formatted json structures. This way strong typed methods on the server can be called.

**class DecodingHelper** 
* **jobj( type, jsObj )** - create a java object with given type from a jsobject
* **jarray( type, list )** - create a java array of given type from a javascript array. If type is omitted result is Object[]
* **joa( jsArr )** - create Object[] from a js array
* **jcoll( type, list )** - encode a valid java collection sequence (e.g. ArrayList) from a javascript list
* **jmap( type, list )** - create a java Map from either a javascript [key value, .. ] array or 
in case of Map<String,*>, one can pass a regular js object  
* **jsmap(jmap)** - the only reverse transformation: create a javascript object from a java Map<String,*>

see also [fast serialization / json encoding](https://github.com/RuedigerMoeller/fast-serialization/wiki/JSON-serialization)
for detailed information on how to create valid java-json objects.

## class KPromise

KPromise works different compared to ES6 Promises, it's similar to kontraktor-java promises 
(see [Kontraktor-Core documentation](https://github.com/RuedigerMoeller/kontraktor/wiki/Kontraktor-4-Core)))

```javascript
class KPromise {
  
  // Emitter side
  
  // send result or error to promise, makes it complete
  // can be called once
  complete(r,e) {}
  reject(err) {}     // === complete(null,error)
  resolve(result) {} // === complete(result,null)
  
  // receiver side, add a callback handling result or error
  then(cb) {}

}
```

# Http4k WebApp Builder 

Http4k is a layer on top of Undertow and Kontraktor specialized on SPA clients.

Features:
* true non-blocking/asynchronous Java-Server
* tight cross language integration
* ES6 style import's
* jsx transpilation
* optional transpile to ES5 using google clojure compiler
* minification of js
* inlining of scripts, css
* inlining of html-imports (link rel='import')
* machinery to integrate transpilers (babel/jsx, coffeescript included)

All preprocessing is done **dynamically**, so no build step is required. In **development mode** files are served without minification/inlining, when running in **production mode** optimization takes place upon first request and is cached.

Http4K in production mode generates a single huge index.html from your application. As bandwidth is improving every year, but latency stays constant (physics) its usually faster 
to load a single large application file instead of loading hundreds of smallish fragments. The limiting factor is latency, not bandwidth.

Check out [React spa example](https://github.com/RuedigerMoeller/InstrinsicReactJSX). In addition there are numerous examples in the kontrakor repository.

## Server Builder

In order to configure a webserver, a builder api is provided. Its up to you to expose selected parameters in some config file.

**Example**
```java
// create server actor
MyWebApp myHttpApp = AsActor(MyWebApp.class);
myHttpApp.init(); // async !

Http4K.Build("localhost", 8081)
    .resourcePath("/") // url path
        .elements("./src/main/web","./src/main/node_modules")
        .allDev(DEVMODE)
        .buildResourcePath()
    .httpAPI("/api", myHttpApp)
        .serType(SerializerType.JsonNoRef)
        .setSessionTimeout(5*60_000)
        .buildHttpApi()
    .build();
```

configures and starts a WebApp server backed by an actor handling client calls via Htttp/Json kontraktor remoting.

## Resource path

The "resourcePath" component provides packaging, mapping and preprocessing of resources used by your web app 
(html, css, js, transpilation, html imports).

### elements

`elements(path,path1)` constructs a virtual file root. E.g. `elements("./src/web", "./bower_components", "./web/node_modules") will
create a virtual file root consisting of all subdirectories of the directory list given. Once a GET request is received, these
directories are searched in order for the first match.

This enables:
* shortening of pathes in your html/javascript code
* 'mount' a common js-component directory without the need to copy javascript libs to each project

Note that's its an option. Its easy to shoot oneself in the foot getting all too trickiy with resource path (especially when 
using relative pathes in html-imports). 

### allDev - Development mode

This defines wether the resourcePath component runs in development (no packaging/bundling/caching) or production mode.
Note that this actually breaks down to several subsettings. In case of problems with packaging (e.g. app runs in devmode, but not
prodmode) it can be useful to turn off specific features in order to chase a problem.

actual implementation:
```java
    public BldResPath allDev(boolean dev) {
        inline(!dev); // inline css, js and imports
        stripComments(!dev);
        minify(!dev);
        cacheAggregates(!dev); // cache aggregated files (changes in single files are ignored until next serever restart)
        compress(!dev);
        return this;
    }
```
### handling a link (e.g. from confirmation mail)

```java
    .resourcePath("/") // url path
        .handlerInterceptor( exchange -> {
            String requestPath = exchange.getRequestPath();
            if ( requestPath == null || !requestPath.startsWith("/inlink/") ) 
                return false;
            // ensure proper threading by dispatching it to the app actor (-thread)
            exchange.dispatch();
            myHttpApp.handleDirectRequest(exchange);
            return true;
        })
```

implementation of `handleDirectRequest` on WebApp Actor:

```java
    public void handleDirectRequest(HttpServerExchange exchange) {
        Log.Info(this,"direct link path:"+exchange.getRelativePath());
        exchange.setResponseCode(200);
        exchange.getResponseHeaders().put(Headers.CONTENT_TYPE, "text/html; charset=utf-8");
        exchange.getResponseSender().send( "Hello there, "+exchange.getRequestPath() );
    }
```

### Prodmode Packaging

In Prodmode, resources are inlined (css, html-import, scripts) and minified. All GET requests to 
files ending with "index.html" are transformed. Its possible this way to split your app by having 
e.g. "index.html", "blogeditor**index.html**" etc. .

>Sometimes you don't want a file to get inlined (e.g. <script src> is dynamic), set the attribute ´no-inline="true"´ (e.g. `<script src='../x.js' no-inline="true"/>`).

### enable google clojure for transpiling down to ES5

(on resourcePath builder element)
```java
   .jsPostProcessors(new ClojureJSPostProcessor()) // uses google clojure transpiler to ES5 (PRODMODE only)
```

## Transpilers

Its possiblbe to transform files based on ending before sending out the response.
```java
Http4K.Build(cfg.getHost(), cfg.getPort())
[..]
    .resourcePath("/")
        .elements( .. ).allDev(DEV)
        .transpile("jsx",
            new JSXIntrinsicTranspiler(DEVMODE)
                .configureJNPM("./src/main/web/node_modules","./src/main/web/jnpm.kson")
                .autoJNPM(true)
                .hmr(DEVMODE) // support required for hot reloading
            )
        .buildResourcePath()
[..]
    .build();
```

interface transpiler:
```java
public interface TranspilerHook {
    byte[] transpile(File f) throws TranspileException;
}
```

## Handling raw http requests

Frequently its required to handle incoming links with special pathes (e.g. registration confirmation link out of a mail, 
generate a print preview, dynamic redirection, .. ).

```java
Http4K.Build(cfg.getHost(), cfg.getPort())
    .resourcePath("/")
        .elements( .. )
        .handlerInterceptor( exchange -> {
            // can be used to intercept (e.g. redirect or raw response) all requests coming in on this resourcepath
            String requestPath = exchange.getRequestPath();
            if ( requestPath == null || !requestPath.startsWith("/direct/") ) {
                return false; // continue default processing
            }
            exchange.dispatch();
            myHttpApp.handleDirectRequest(exchange);
            return true;
        })
        .buildResourcePath()
    .build();
```

Note that the call to `myHttpApp.handleDirectRequest` is an asynchronous call on the web app actor proxy (actual method
will run inside webapp actor's thread). The exchange object given is direct undertow API.

A response could look like this (WebApp Actor):

```java
public void handleDirectRequest(HttpServerExchange exchange) {
    exchange.setResponseCode(200);
    exchange.getResponseHeaders().put(Headers.CONTENT_TYPE, "text/html; charset=utf-8");
    exchange.getResponseSender().send( "<html>Hello</html>" );
}
```

## File serving

`fileRoot(urlpath,directory)` simply publishes a filetree. Other than with resource path, no transformations or
preprocessing is applied to served content. 

```java
Http4K.Build(cfg.getHost(), cfg.getPort())
    .fileRoot("files", "./x/y/files")
    [..]
    .build()
```

## Http API (adaptive long poll)

The http remoting connector uses "adaptive long polling" to achieve server push. The kontraktor-client 
starts long polling as soon an unreplied promise or an active callback exists. If there are no outstanding
responses or subscriptions (callbacks), no long polling is performed.

This way there is no request overhead in case your web app does not require server push.

```java
MyHttpApp myHttpApp = AsActor(MyHttpApp.class);
[..]
Http4K.Build("localhost", 8080)
    .resourcePath("/")
        .elements(..)
        .buildResourcePath()
        .httpAPI("/api", myHttpApp)
            .serType(SerializerType.JsonNoRef)
            .setSessionTimeout(5*60_000)
            .buildHttpApi()
    .build();
```

## WebSocket API

```java
MyHttpApp myHttpApp = AsActor(MyHttpApp.class);
[..]
Http4K.Build("localhost", 8080)
    .resourcePath("/")
        .elements(..)
        .buildResourcePath()
    .websocket("/ws", myHttpApp)
        .serType(SerializerType.JsonNoRef)
        .build()
    .build();
```

Note that session aliveness is checked by cyclic pinging with websockets.

## Long Polling vs WebSockets

todo

## html imports (DEPRECATED)

Note: html imports have not made it into the standard, so this is deprecated. Once chrome will drop native support of html imports, there is no browser left supporting this in development mode natively (required for debugging) ...

(see example [html-import example](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/webapp-spa/html-import-sample) )
Html imports (`<link rel='import' href='..'>`) are inlined in prodmode, this involves correction of relative pathes in images, scripts
 etc. . Both path correction and inlining of a html-import can be prevented completely by doing 
 `allDev(true).inline(false)` in the builder or punctually using the `no-inline='true'` attribute.

Currently only Chrome support html imports out of the box, so you need to use chrome when in devmode.

>relative pathes given in html import href attribute have to be according to the virtual file root constructed by `èlements()`,
not according to actual directory structure. Trouble can be avoided if `èlements()` consists of a single file root.


# Security

## SSL

Though the underlying undertow server supports SSL, kontraktor does not make any attempt on supporting
this. Use a **reverse proxy** like HAProxy or nginx in order to add https on-top of a kontraktor
server. It just does not make sense to have this implemented within each component, just re-use the
excellent and efficient implementations of available reverse proxies (and that's also an inkarnation of
'microservice' pattern).

## Remoting

As message routing involves reflective access, special caution needs to be taken for public facing
web servers. Therefore the facade Actor (e.g. your App main Actor) can be tagged with
@Secured. If the facade actor is tagged like that, only methods having the @Remoted annotations
will be reachable from remote calls (Warning: if you forget @Remoted, you'll see a "unknown method" error
server side). If the facade is tagged @Secured, all sub actors (e.g. session actors) of the facade
are also @Secured.

A simpler (but unsafer) variant is the opposite: An Actor method which should not be calleable from remote
can be tagged @Local.

Note that @Secured makes it technically **impossible** for a remote process to call not-@Remoted methods.
Its safe.

# Servlet Adapter

todo

