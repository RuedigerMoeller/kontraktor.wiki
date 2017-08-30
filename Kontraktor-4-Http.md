Table of Contents
=================

   * [Overview](#overview)
   * [JavaScript](#javascript)
      * [API](#api)
      * [Kontraktor-Client (javascript)](#kontraktor-client-javascript)
         * [Connecting a Java Service from JavaScript](#connecting-a-java-service-from-javascript)
         * [Browser](#browser)
      * [Kontraktor-Server (javascript)](#kontraktor-server-javascript)
         * [Connecting a Javascript Service from java](#connecting-a-javascript-service-from-java)
            * [Cross language Callbacks](#cross-language-callbacks)
      * [Common API](#common-api)
         * [class DecodingHelper](#class-decodinghelper)
         * [class KPromise](#class-kpromise)
   * [Http4k WebApp / SPA support](#http4k-webapp--spa-support)
      * [Server Builder](#server-builder)
         * [Resource path](#resource-path)
            * [elements](#elements)
            * [allDev - Development mode](#alldev---development-mode)
            * [html imports](#html-imports)
            * [Transpilers](#transpilers)
            * [Handling raw http requests](#handling-raw-http-requests)
         * [File serving](#file-serving)
         * [Http API (adaptive long poll)](#http-api-adaptive-long-poll)
         * [WebSocket API](#websocket-api)
      * [Long Polling vs WebSockets](#long-polling-vs-websockets)
      * [Security](#security)
         * [SSL](#ssl)
         * [Remoting](#remoting)
      * [Servlet Adapter](#servlet-adapter)

# Overview

kontraktor-http ..

* provides npm modules to connect java service(s) from nodejs or browser
* provides npm modules to implement a kontraktor service in JavaScript
* adds more network connectors to kontraktor: HttpConnector (Long Poll, Push) and WebSocketConnector
* fundamentals of session handling/timeout/cleanup for browser clients

In addition, optimizations + packaging for webapps ('Http4k' on top of undertow):
 
* inlining of polymer-style imports (link tag, rel='import')
* inlining of scripts, css
* minification of js
* machinery to integrate transpilers (babel/jsx, coffeescript included)

# JavaScript
Kontraktor provides some npm modules enabling communication of browser or nodejs processes with
a java implemented remote kontraktor service. There is also support to implement a remote service
with javascript and connect it from java clients/services.

Kontraktor-javascript currently is not as broad regarding network transport and communication support.

Limitations:
* only json encoding supported

**Javascript clients** (nodejs/browser):
* http-longpoll and websockets are available to connect with kontraktor-java

**Javascript implemented services/servers** (nodejs):
* websockets only

## API

## Kontraktor-Client (javascript)

The npm kontraktor-client package makes use of es6 proxies in order to enable seamless invocation of methods on a remote actor reference.
If this is turned off (KCLient option), one has to use `tell( methodname, arg0,arg1,.. )` for `void` remote methods, and 
`ask( methodname, arg0,arg1,.. )` for remote methods returning a Promise.

>**Remote methods returning nothing (no return value, void) need to be called prepending a '$'**, else an empty
promise mapping will be created which might never get cleaned up (as no response is sent by remote party.

### Connecting a Java Service from JavaScript

First, the **Java 'service'** we will be talking to:
(exposed via Http Long-Poll Publisher, see below for websocket example)
```java
public class Greeter extends Actor<Greeter> {

    public IPromise<String> greet(String name, long duration ) {
        Promise res = new Promise();
        delayed(duration,() -> res.resolve("Hello "+name));
        return res;
    }

    public static void main(String[] args) {
        new HttpPublisher(AsActor(Greeter.class),"localhost", "/test", 8888)
            .serType(SerializerType.JsonNoRef)
            .publish( x -> System.out.println("DISCONNECTED:"+x));
    }

}
```

The **Javascript Client** (note: browser example would look similar but use different import mechanics dependent on using babel, Http4k or whatever)
```javascript
const kontraktorClient = require("kontraktor-client");
const kclient = new kontraktorClient.KClient();

kclient.connect("http://localhost:8888/test").then( (remote,e) => {

  remote.greet('Kontraktor',1000).then( (r, e) =>
    console.log("received: '"+r+"'")
  );

});
```

### Browser

Easiest way is to get latest client bundles from unpkg.com.

```
wget -O kontraktor-common.js https://unpkg.com/kontraktor-common/kontraktor-common.js
wget -O kontraktor-client.js https://unpkg.com/kontraktor-client/kontraktor-client.js
```
(both are available also via npm).

```html
<script src="kontraktor-common.js"></script>
<script src="kontraktor-client.js"></script>
```

there is a ES5 client for use in older browsers (onyl tell/ask semantics):
```
#wget -O js4k.js https://unpkg.com/kontraktor-common/js4k.js
```

check examples, e.g. [this example](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/webapp-spa/http-ws-javascript-es6)
for real world code.

## Kontraktor-Server (javascript)

Kontraktor provides an easy way to expose an ES6 class to other JavaScript or Java processes.
 
**Greeter Service:**
```javascript
const kontraktor = require("kontraktor-server");
const KPromise = kontraktor.KPromise;

class Greeter {

  greet(aString,time) {
    const res = new KPromise();
    setTimeout( () => res.complete("Hello " + aString,null), time );
    return res;
  }

}

const server = new kontraktor.KontraktorServer(new Greeter(),{port:3999});
```

**Greeter Client** (same as above, but different connector)

```javascript
const kontraktorClient = require("kontraktor-client");
const kclient = new kontraktorClient.KClient();

kclient.connect("ws://localhost:3999","WS").then( (remote,e) => {

  remote.greet('Kontraktor',1000).then( (r, e) =>
    console.log("received: '"+r+"'")
  );

});
```
Because of the dynamic nature of JavaScript, there are some differences to kontraktor-java:

* if a method does not return a Promise, but a regular JavaScript object, a Promise is automatically
generated. So return type on client side is always 'none' or Promise.
* Remote Sub-Actor Refs need explicit creation
* for JavaScript remote services, only websocket/json transport is supported

### Connecting a Javascript Service from java

There are two ways to connect from Java:
* untyped. `tell` (if Promise is returned) and `ask` (for void methods) methods are
available to invoke remote methods.
* typed. A Dummy Actor reflecting proper methods an types is provided. This can be used
to enable type safe invocation and code completion.

**Untyped Greeter Client**

```java
public class UntypedGreeterClient {

    public static void main(String[] args) {
        Actor remote = (Actor) new WebSocketConnectable()
            .actorClass(Actor.class)
            .url("ws://localhost:3999")
            .serType(SerializerType.JsonNoRef)
            .connect((x, y) -> System.out.println("disconnect " + x + " " + y)).await();

        remote.ask("greet","Kontraktor", 1000 )
            .then((r, e) -> System.out.println(r));
    }
}
```

**Typed Greeter Client**

As remote proxy generation requires subclasses of `Actor`, we cannot use interfaces here,
so an empty implementation is provided:
```java
public class IGreeter extends Actor<IGreeter> {

    public IPromise<String> greet(String name, long duration ) {
        throw new NotImplementedException(); //DUMMY
    }

}
```

actual typed client code is like
```java
public class TypedGreeterClient {

    public static void main(String[] args) {
        IGreeter remote = (IGreeter) new WebSocketConnectable()
            .actorClass(IGreeter.class)
            .url("ws://localhost:3999")
            .serType(SerializerType.JsonNoRef)
            .connect( (x,y) -> System.out.println("disconnect " + x+" "+y)).await();

        remote.greet("World", 1000)
            .then( r -> System.out.println(r) );
    }

}
```

#### Cross language Callbacks

(see also [code examples java](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/docsamples/src/main/java/docsamples/jsinterop)
and [matching javascript examples](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/docsamples/src/main/javascript).
 as well as general [Kontraktor-Core documentation](https://github.com/RuedigerMoeller/kontraktor/wiki/Kontraktor-4-Core)
 regarding promises and callbacks).


```javascript
const kontraktor = require("kontraktor-server");

class KServer {

  withCallback(astring, callback) {
    callback.complete("hello",'CNT');
    callback.complete(astring,'CNT');
    callback.complete(null,null);
  }

}

const server = new kontraktor.KontraktorServer(new KServer(),{port:3998});
```

JavaScript client call (note '$' because `withPromise` does not return anything)
```javascript
kclient.connect("ws://localhost:3998","WS").then( (remote,e) => {

  remote.$withCallback('its me', (r, e) => {
    console.log("withCallback received ", r, e);
  });

})
```

Untyped java client
```java
public class UntypedSampleServiceClient {
    public static void main(String[] args) {
        Actor remote = (Actor)new WebSocketConnectable()
            .actorClass(Actor.class)
            .url("ws://localhost:3998")
            .serType(SerializerType.JsonNoRef)
            .connect( (x,y) -> System.out.println("disconnect " + x+" "+y)).await();

        remote.tell("withCallback",
            "Hi",
            (Callback) (r, e) -> System.out.println("callback:"+r+" "+e)
        );
    }
}
```

Typed java client:
```java
// type declaring dummy
public class ISampleService extends Actor<ISampleService> {

    public void withCallback(String astring, Callback callback) {
        throw new NotImplementedException();
    }
}

// usage:
public class TypedSampleServiceClient {
    public static void main(String[] args) {
        ISampleService remote = (ISampleService) new WebSocketConnectable()
            .actorClass(ISampleService.class)
            .url("ws://localhost:3998")
            .serType(SerializerType.JsonNoRef)
            .connect( (x,y) -> System.out.println("disconnect " + x+" "+y)).await();

        remote.withCallback(
            "Hi",
            (r, e) -> System.out.println("callback:"+r+" "+e)
        );
    }
}
```

## Common API

Helpers for client and server usage scenarios.

### class DecodingHelper

As kontraktor uses fast-serialization to transform java objects to json, resulting json
objects might look somewhat 'awkward', however there is API to hook into decoding and apply 
transformation to incoming json messages as well as API to generate valid json structures to 
communicate with a java implemented service.

typically java objects received from a kontraktor-java service have the json form
```json
{
  "typ": "x.y.javaclass",
  "obj": { "field": "value", .. }
}
```
usually this can be processed easily (Tip: Stick to simple types, Map, List, Arrays, String). However it can be somewhat tricky
to create valid java-json objects when calling service-methods from a javascript client.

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

Its also possible to fall back to "Unknown" class at java service side. Any json can be expressed as
a tree of 'Unknown' objects.

```java
public class JavaXX extends Actor<JavaXX> {
    public IPromise<String> aMethod(Unknown un) {
        ...
    }
}
```

```javascript
remoteservice.aMethod( { any: ['object'], structure: 13 } )
  .then( (res,err) => {
    console.log(res,err)
  })
```

**Example**

think of the following Pojo argument of a service:
```java
// service
public class TestActor extends Actor<TestActor> {

    public IPromise<TestPojo> plainPojo(TestPojo in) {
        return new Promise(in);
    }

}

// Pojo
public class TestPojo implements Serializable {
    Map aMap = new HashMap();
    List<String> strings = new ArrayList<>();
    String someString;
    //[..]
}
```

javascript client
```javascript
const kontraktorClient = require("kontraktor-client");
const coder = new kontraktorClient.DecodingHelper();

new kontraktorClient.KClient().useProxies(true).connect("http://localhost:8888/test").then( (app,e) => {

  // construct java deserializable Pojo (see above)
  const pojo = coder.jobj(
    "docsamples.jsinterop.javaserves.TestPojo",
    {
      aMap: coder.jmap({"A": 1, "B": 2}),
      strings: coder.jcoll("list", ['1', '2', '3']),
      someString: 'Blabla'
    }
  );
  app.plainPojo( pojo ).then( (r, e) => {
    console.log("plainPojo returned ", r, e);
  });

})
```

Note that java objects received by a transformed, so **you cannot pass a java object received back to a 
java service** without 'reformatting' JSon as outlined above. Reasoning is, that its more important for
productivity to receive ~well formatted json objects as roundtrip scenarios are rare.

How the incoming java-object looks like (automatically transformed by kontraktor-client):
```
{ 
  strings: [ '1', '2', '3', _typ: 'list' ],
  aMap: [ 'A', 1, 'B', 2, _typ: 'map' ],
  someString: 'Blabla',
  _typ: 'docsamples.jsinterop.javaserves.TestPojo' 
}
```

a dump of this snippet (from above) 
```javascript
coder.jobj(
  "docsamples.jsinterop.javaserves.TestPojo",
  {
    aMap: coder.jmap({"A": 1, "B": 2}),
    strings: coder.jcoll("list", ['1', '2', '3']),
    someString: 'Blabla'
  }
)
```
yields the json a java service expects (see also fast-serialization JSon doc's):
```
{
  "typ": "docsamples.jsinterop.javaserves.TestPojo",
  "obj": {
    "aMap":{
      "typ":"map",
      "obj": [2,"A",1,"B",2]
    },
    "strings": {
      "typ":"list",
      "obj": [3,"1","2","3"]
    },
    "someString":"Blabla"
  }
}
```

### class KPromise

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

# Http4k WebApp / SPA support

Http4k is a layer on top of Undertow and Kontraktor specialized on SPA clients.

Features:
* true non-blocking/asynchronous Java-Server
* tight cross language integration
* inlining of html imports (link rel='import')
* inlining of scripts, css
* minification of js
* machinery to integrate transpilers (babel/jsx, coffeescript included)

All preprocessing is done **dynamically**, so no build step is required. In **development mode** files are served without minification/inlining, when running in **production mode** optimization takes place upon first request and is cached.

Http4K in production mode generates a single huge index.html from your application (however its possible to partition those). As bandwidth is improving every year, but latency stays constant (physics) its usually faster 
to load a single large application file instead of loading hundreds of smallish fragments. The limiting factor is latency, not bandwidth.

Check out [spa example](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/webapp-spa/http-ws-javascript-es6)
for a Single Page Application skeleton example (incl. packaging, server push, login+session handling, websocket or longpoll, inlink handling)

Check out [html-import example](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/webapp-spa/misc/html-import-sample) for minimal
example demonstrating html-imports (and shim).

## Server Builder

In order to configure a webserver, a builder api is provided. Its up to the app developer which parts of the configuration should be
exposed in a configuration file and what file format is used (not part of kontraktor-http, see kontraktor-web if a more frameworky 
approach is preferred).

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

### Resource path

The "resourcePath" component provides packaging, mapping and preprocessing of resources used by your web app 
(html, css, js, transpilation, html imports).

#### elements

`elements(path,path1)` constructs a virtual file root. E.g. `elements("./src/web", "./bower_components", "./web/node_modules") will
create a virtual file root consisting of all subdirectories of the directory list given. Once a GET request is received, these
directories are searched in order for the first match.

This enables:
* shortening of pathes in your html/javascript code
* 'mount' a common js-component directory without the need to copy javascript libs to each project

Note that's its an option. Its easy to shoot oneself in the foot getting all too trickiy with resource path (especially when 
using relative pathes in html-imports). 

#### allDev - Development mode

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

**Prodmode Packaging**

In Prodmode, resources are inlined (css, html-import, scripts) and minified. All GET requests to 
files ending with "index.html" are transformed. Its possible this way to split your app by having 
e.g. "index.html", "blogeditor**index.html**" etc. .

>Sometimes you don't want a file to get inlined (e.g. src is dynamic), set the attribute ´no-inline="true"´ to the
tag.

#### html imports

(see example [html-import example](https://github.com/RuedigerMoeller/kontraktor/tree/trunk/examples/webapp-spa/html-import-sample) )
Html imports (`<link rel='import' href='..'>`) are inlined in prodmode, this involves correction of relative pathes in images, scripts
 etc. . Both path correction and inlining of a html-import can be prevented completely by doing 
 `allDev(true).inline(false)` in the builder or punctually using the `no-inline='true'` attribute.

Currently only Chrome support html imports out of the box, so you need to use chrome when in devmode.

>relative pathes given in html import href attribute have to be according to the virtual file root constructed by `èlements()`,
not according to actual directory structure. Trouble can be avoided if `èlements()` consists of a single file root.

#### Transpilers

Its possiblbe to transform files based on ending before sending out the response.
```java
Http4K.Build(cfg.getHost(), cfg.getPort())
[..]
    .resourcePath("/")
        .elements( .. ).allDev(DEV)
        .transpile("jsx",new JSXTranspiler().opts(new BabelOpts().debug(DEV)))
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

>Transpiled artifacts are not inlined in ProdMode

Currently there is no special support for sourcemaps, this will be adressed in a future release.

#### Handling raw http requests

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

### File serving

`fileRoot(urlpath,directory)` simply publishes a filetree. Other than with resource path, no transformations or
preprocessing is applied to served content. 

```java
Http4K.Build(cfg.getHost(), cfg.getPort())
    .fileRoot("files", "./x/y/files")
    [..]
    .build()
```

### Http API (adaptive long poll)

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

### WebSocket API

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

## Security

### SSL

Though the underlying undertow server supports SSL, kontraktor does not make any attempt on supporting
this. Use a **reverse proxy** like HAProxy or nginx in order to add https on-top of a kontraktor
server. It just does not make sense to have this implemented within each component, just re-use the
excellent and efficient implementations of available reverse proxies (and that's also an inkarnation of
'microservice' pattern).

### Remoting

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

## Servlet Adapter

todo

