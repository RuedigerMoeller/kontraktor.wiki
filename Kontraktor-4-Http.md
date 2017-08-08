Table of Contents
=================

   * [Table of Contents](#table-of-contents)
   * [Overview](#overview)
   * [JavaScript](#javascript)
      * [API](#api)
      * [Kontraktor-Client (javascript)](#kontraktor-client-javascript)
         * [Example](#example)
         * [Browser](#browser)
      * [Kontraktor-Server (javascript)](#kontraktor-server-javascript)
         * [Connecting a Javascript Service from java](#connecting-a-javascript-service-from-java)
      * [Common API](#common-api)
         * [class DecodingHelper](#class-decodinghelper)
         * [class KPromise](#class-kpromise)
   * [Http4k WebApp / SPA support](#http4k-webapp--spa-support)
      * [Builder](#builder)
         * [Resource path / link rel='import'](#resource-path--link-relimport)
         * [Resource inlining](#resource-inlining)
         * [Development mode](#development-mode)
         * [Transpilers](#transpilers)
         * [File serving](#file-serving)
         * [Handling raw http requests](#handling-raw-http-requests)
      * [Security](#security)
      * [Long Polling vs WebSockets](#long-polling-vs-websockets)
      * [Servlet Adapter](#servlet-adapter)

# Overview

kontraktor-http ..

* provides npm modules to connect java service from nodejs or browser
* provides npm modules to implement a kontraktor service in JavaScript
* adds more network connectors to kontraktor: HttpConnector (Long Poll, Push) and WebSocketConnector
* fundamentals of session handling/timeout/cleanup for browser clients

In addition, optimizations + packaging for webapps ('Http4k' on top of undertow):
 
* inlining of polymer-style imports (link tag, rel='import')
* inlining of scripts, css
* minification of js
* machinery to integrate transpilers (babel/jsx, coffeescript included)

All preprocessing is done **dynamically**, no build step required, no file clutter. In **development mode** files are served without minification/inlining, when running in **production mode** optimization takes place upon first request and is cached.

Http4K in production mode generates a single huge index.html from your application (however its possible to partition those). As bandwidth is improving every year, but latency stays constant (physics) its usually faster 
to load a single large application file instead of loading hundreds of smallish fragments. The limiting factor is the concurrent connection limit of browsers, not bandwidth.

(Example: http://juptr.io)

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

### Example

The following example contains most important variants:
* void method
* methods returning a promise
* a method having a callback
* a Pojo in an argument 
* a method using "Unkown" as type
* RemoteRefs: by creating another instance and returning it, a remoteref is returned. calls on this remoteref actually talk
to this second instance (`createAnotherOne`). Note: cleanup is missing, this will leak memory ..

First, the **Java 'service'** we will be talking to:

```java
public class TestActor extends Actor<TestActor> {

    public IPromise<String> getName() {
        return new Promise("TestActor "+System.identityHashCode(this));
    }
    public void plain( String arg, int arg1 ) {
        System.out.println("plain "+arg+" "+arg1);
    }
    public IPromise<String> plainPromise(String arg, int arg1 ) {
        return new Promise("plainPromise " + arg + " " + arg1);
    }
    public IPromise<String> plainCallback(String arg, int arg1, Callback cb ) {
        cb.pipe(arg).pipe(arg1).finish();
        return new Promise<>("plainCallback " + arg + " " + arg1);
    }
    public IPromise<TestPojo> plainPojo(TestPojo in) {
        return new Promise(in);
    }
    public void plainUnknown(Unknown in) {
        System.out.println("unknown"+in);
    }
    public void simpleTypes( String[] arr, int[] iarr ) {
        System.out.println(Arrays.toString(arr));
        System.out.println(Arrays.toString(iarr));
    }
    public IPromise<TestActor> createAnotherOne(String name) {
        TestActor testActor = AsActor(TestActor.class,getScheduler()); // use same thread to run it
        return new Promise<>(testActor); // remoteref !!
    }

    ///////////////////////////////// startup /////////////////////////////////////////////////////////

    public static void main(String[] args) {
        new HttpPublisher(AsActor(TestActor.class),"localhost", "/test", 8888)
            .serType(SerializerType.JsonNoRef)
            .publish( x -> System.out.println("DISCONNECTED:"+x));
    }
}

public class TestPojo implements Serializable {
    Map aMap = new HashMap();
    List<String> strings = new ArrayList<>();

    public TestPojo() {
        aMap.put("A",1);
        aMap.put("B",1);
        strings.add("1");
        strings.add("2");
        strings.add("3");strings.add("4");
    }
}
```

The **Javascript Client** (note: browser example would look similar but use different import mechanics dependent on using babel, Http4k or whatever)

>**Note the prepended '$' on 'void' methods**

```javascript
const kontraktorClient = require("kontraktor-client");

const KClient = kontraktorClient.KClient;
const KPromise = kontraktorClient.KPromise;
const coder = new kontraktorClient.DecodingHelper();
const kclient = new KClient();

kclient.useProxies(true).connect("http://localhost:8888/test").then( (app,e) => {
  app.$plain( "Hello", 1);

  app.getName().then((r, e) => {
    console.log("facade name:", r, e);
  });

  app.plainPromise( "Hello", 1 ).then((r, e) => {
    console.log("plainPromise returned ", r, e);
  });

  app.plainCallback( "hello", 1, (r, e) => {
    console.log("plainCallback returned ", r, e);
  });
  // construct java deserializable Pojo (see below)
  const pojo = coder.jobj(
    "docsamples.jsinterop.javaserves.TestPojo",
    {
      aMap: coder.jmap({"A": 1, "B": 2}),
      strings: coder.jcoll("list", ['1', '2', '3'])
    }
  );
  app.plainPojo( pojo ).then( (r, e) => {
    console.log("plainPojo returned ", r, e);
  });

  app.$simpleTypes(["A", "B", "C"], [1, 2, 3, -5]);

  app.$plainUnknown({
    x: "pasd",
    yyy: [1, 23, 1123, 123, 123, -1123],
    z: {text: "Halli"}
  });

  app.createAnotherOne("otherActor").then((other, err) => {
    if (other)
      other.getName().then((r, e) => console.log("othername:" + r));
    else
      console.error('failed to create dynamic actor ', other, err);
  });
});

```

### Browser

TODO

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

**Greeter Client**

```javascript
const kontraktorClient = require("kontraktor-client");
const kclient = new kontraktorClient.KClient();

kclient.connect("ws://localhost:3999","WS").then( (remote,e) => {

  remote.greet('Kontraktor',1000).then( (r, e) =>
    console.log("received: '"+r+"'")
  );

});
```
Because of the dynamic nature JavaScript provides, there are some differences to kontraktor-java:

* if a method does not return a Promise, but a regular JavaScript object, a Promise is automatically
generated. So return type on client side is always 'none' or Promise.
* Remote Sub-Actor Refs need explicit creation
* for JavaScript remote services, only websocket/json transport is supported

### Connecting a Javascript Service from java

There are two ways to connect from Java:
* untyped. `tell' (if Promise is returned) and `ask` (for void methods) methods are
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

Its also possible to fall back to "Unkown" class at java service side. Any json can be expressed as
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

### class KPromise

```javascript
class KPromise {

  complete(r,e)
  then(cb)

}
```
# Http4k WebApp / SPA support
todo
## Builder
todo
### Resource path / link rel='import'
todo
### Resource inlining
todo
### Development mode
todo
### Transpilers
todo
### File serving
todo
### Handling raw http requests
todo
## Security
todo
## Long Polling vs WebSockets
todo
## Servlet Adapter
todo

