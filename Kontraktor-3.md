## Overview

Kontraktor provides an abstraction layer to build distributed or client/server applications with little effort and high flexibility making system distribution and network infrastructure a deployment time decision

The smallest distributable entity is made up by a service having an asynchronous API (**Actor** [or eventloop, isolate, ..]).  
These actors can be distributed as needed using various networking "connectors". Of course they can also run inside a single process providing a message passing paradigm instead of traditional multi threading.

As Kontraktor frees applications from networking and marshalling details, it provides a quite mighty abstraction which has many use cases e.g. server for Single Page Web Apps (SPA's), gaming back end infrastructure toolkit or as a foundation layer for (micro-)service oriented system architectures.

* High Level, High Performance, High Productivity 

  Kontraktor implements a high performance asynchronous remote message passing scheme featuring a pluggable transport. Wether you are connecting Actors/Services locally, via Http (Long/Short Polling), WebSockets or TCP, binary encoded messages or json for interoperability: Your application code keeps the same.

* Back to simplicity
  
  Kontraktor strips away unnecessary networking details and differences. E.g. a webserver in Kontraktor is not "special", its just an actor "published" via Http made up in a few lines of code. Another 2 lines of code expose it via TCP or WebSocket (concurrently).  
  As all communication can be reduced to basic patterns like "send", "request/response", "subscribe/stream", its unnecessary to have a WebSocket Service application look differently to a TCP service or Http application. Same applies to marshalling / physical encoding format.

* Typed Actors/(Micro-)Services, nonblocking Asynchronous foundation. 
  
  Actors are modelled as a special kind of Java classes, so messages become asynchronous method calls. This keeps existing tooling (refactoring, code completion), reduces boilerplate and keeps code maintainable.  
In additiona Kontraktor provides ES6/7 style Promises, async/await, asynchronous IO supporting File and Network Access

* Non invasive and open
  
  Use Kontraktor Actors to partition your application into distributable asynchronous services. Its not meant to provide a new paradigm to build your applications. Kontraktor's actively supports interaction/mix up with idiomatic multithreaded code. Optional cross platform json marshalling enables exposure of service interfaces to outer systems.

* Peer to Peer model for distributed applications. Service oriented Actors
  
  Kontraktor features a service oriented peer-to-peer or client-server model of distribution. In my opinion, this better matches the reality of heterogenous infrastructure (e.g. some nodes are connected via TCP in LAN, others via websockets or http) and enables a higher degree of decoupling. 

* JavaScript interoperability, Android + Java 7 client support.

 Currently the Java universe is a bad fit for modern responsive JavaScript powered browser app's typically served by Node.js servers. Kontraktor aims to close the gap, by enabling seamless (ahem) communicaton amongst JavaScript clients and Kontraktor Java Servers.  

## Kontraktor's Actor / Eventloop model

Kontraktor implements an asychronous Actor / Eventloop model similar to what is known from e.g. Node.js and many network centric libraries. One advantage of asynchronous programming is decoupling of latency and throughput. By not blocking/consuming a thread with each request (as in synchronous RPC, many REST API's), one can support a significant higher number of "requests in flight".

### Eventloop, mailbox, callbackqueue

To get an idea of what an actor model is, checkout google :). If you are familar with e.g. the Browser's or Node.js event loop than this pretty much is the same what in Kontraktor makes up an Actor:

A class with an asynchronous public API behind a queue (=mailbox) and a dedicated Thread pulling + processing events (=async method calls in Kontraktor) from the queue.

State held by an Actor's implementation cannot be accessed from other threads this way (except if explicitely exposed, but that's pragmatic tweaking ;) ). 

Technically, an Actor divides into the actual Actor class implementation and a proxy object (Actor Reference) which automatically transforms all method calls into messages put to the mailbox.  
The Actors thread ("DispatcherThread") then picks them and invokes the associated methods on the "real" Actor. This way all processing and data access is kept single threaded.  
Only the Actor Ref (Proxy) is handed out to other components of the application.

The size of the mailbox queue is bounded. If the queue is full because of overload, the sender gets blocked. There is an option to throw an exception to the enqueuer (caller) in this case.

Besides the untyped methods `tell` (=send message fire and forget) and `ask` (=send message and get a promise returned) Kontraktor provides a typed actor model. All public mehtods of an Actor class automatically are transformed to actually enqueue a message to the actor's mailbox. This has many advantages, namely
 * reduces boilerplating (no message classes needed)
 * refactoring, intellisense works like on normal classes
 * no `if then else if` manual dispatch of messages
 * Actors can implement interfaces and are inheritable
 * Type safety, no accidental ignoring of messages

An Actor has a fixed assignment to a thread ("DispatcherThread"), however many actors can be scheduled on the same thread.

### Async API

To avoid "alienation" and name clashes with javax.concurrent, Kontraktor 3's terminology is borrowed from EcmaScript 5, 6 and 7. In addition most of public articles/blogs dedicated to EcmaScript's promises also apply to Kontraktor, which reduces the amount of documentation on my side :).

Namely:

 * "Futures" are called "Promise". Kontraktor's Promise class is similar to Java 8's Completeable Future and follows a naming scheme as known from EcmaScript 6 Promises (with minor adaptions+extensions)
 * Promise.then, Promise.catchError, Promise.all, Promise.race like EcmaScript 6, ('all','race' located at Actors class).
 * async/await/yield (stackbased implementation). These are methods of the Promise class.

If you are not familar with Futures/Promises style async programming here are some resources:

In addition I'll try to give a brief explanation:

* a `Callback` is a lambda function created at caller side and then passed to an actor method. The receiving method then can send an arbitrary amount of objects to the caller. It works similar to a communication channel. Note Kontraktor always ensures a callback method is invoked in the callers thread. This is an important property some other actor implementation lack of. Actually a callback is an event put onto the callers mailbox (=eventloop queue). 
* a `Promise` is somewhat similar to a Callback, but created by the callee. The caller then registers a lamda receiving the result thrown in by the callee. Note that unlike to callbacks, only one result or error can be sent to a Promise. 
* `Promise.await` enters the event-poll loop and returns once the the promise is resolved. This means other messages potentially modifying your Actor's state are processed meanwhile. Note that 'await' does not block a thread this way. If await is called from a a non-actor thread, the thread is blocked until the Promise is resolved.
* `Promise.yield(), Promise.yield(timeMillis)`, 'yield()' enters the eventloop processing messages from mailbox if available and returns if queue(s) are empty. This can be useful if an actor method enqueues a lot of callbacks to self() or does a long iteration. 'yield(timeMillis)' enters event loop polling for other messages for the given amount of milliseconds.
* a `Spore` is a snippet of code sent to and processed by the receiver (remotely or at least inside the thread of another actor). This enables e.g. to send code to a remote actor, let it work on remote data and stream results back to the callee (=sender).
* `Actor.current()` delivers the currently active actor. As the Actor class implements the `Executor` interface, this can be used in case to keep up the single main processing thread guarantee (e.g. when using self defined listener patterns and want to execute listener notification inside the actor thread), `Actor.inside()` allows to check wether current code is executed inside an actor thread.
* `Actor.delayed(timeMs,Runnable)` is similar EcmaScript's 'setTimeout` (execute given runnable delayed on the actor's thread).
* `Actor.exec(Callable)` enables executing blocking operations (e.g. database queries) in a thread pool. The result of the callable will be delivered thread safe inside the actor's thread to the promise returned by 'exec'. This way the actor thread is not blocked.
* `Actor.stop()` stops execution of current actor. If there are no other actors are scheduled on it, the associated thread will terminate.
* `Actor.serialOn( key, promise )` enables guaranteed order of processing by key. Useful to implement non-blocking transactional processing.

## Kontraktor's Remoting 

As actor's use message passing to communicate/share data, its easy to just route messages over a network link in order to distribute applications.

The concrete implementation of message remoting is transparent to your application. An actor can be "published" using various "ActorPublisher" implementations. Vice versa clients can obtain a remote reference to an actor using various "ConnectableActor" implementations. A "remote reference" to an actor is kind of a proxy object: all messages sent to this object are automatically forwared via network.
Kontraktor manages automatic forwarding of messages to remote actor references and Callbacks/Promises on a peer to peer base.

The following network link options are available

 * TCP blocking IO (up to 2.2 million remote calls per second, Intel Xeon Haswell 2.5 Ghz)
 * TCP NIO non-blocking IO (up to 1.9 million remote calls per second), can serve many clients/connections because of NIO.
 * WebSockets (via Undertow embedded webserver). (up to 2 million messages per second).
 * Http-Long Poll (~0.5 million messages per second)
 * Http-Short Poll (~0.5 million messages per second). Only useful with many clients (Actor acts as webserver)
 * Http-Plain (no callback streaming support, but tell + ask) (~0.5 million messages per second)

The following encodings are available (they all directly support Java's Serializable and Externalizable interfaces, so zero to none extra work for application code):

 * fast serialization binary (java to java only). Best performance.
 * minbin binary json (java to java, java to javascript).
 * Json (java to java, java to javascript)
 * more might be added in the future if needed (e.g. protobuf, sbe)

The following non-java clients exist

 * JavaScript actor client (js4k.js). Allows to back a Single Page Application with Kontraktor Actors with a few lines of code (see examples). Supports json encoding only. Can transparently choose using WebSockets or Http-LongPoll or plain Http (no server push then).
 * Android / 1.7 compatible kontraktor-bare client library (lightweight, does *not* include kontraktor as a dependency)

### Remote Actor references and ConnectableActor

Let's use a chat server as an example.
 The chat server would create a session actor instance for each client connecting. 
 In order to let two clients communicate, it would just pass a remote actor reference of Client1 to Client2 and vice versa. 
 As Kontraktor remoting is peer to peer, if Client1 calls a `Client2.tell("Hello there")`, the message call would get routed to the server, the server then would route it to Client2 (overall 2 network hops).
 Ofc it would be more efficient to connect Client1 to Client2 directly, without routing each message through the server. To do this, a ConnectableActor can be passed. `ConnectableActor` basically represents the necessary information to let Client1Actor build up a connection to Client2Actor.

E.g. when building a Service oriented distributed system/infrastructure, a ServiceRegistry could serve "ConnectableActor's" for various services such that clients of those services are capable connecting them directly. 
 If a ServiceRegistry would hand out Remote Actor Refs instead, all messages would be routed "through" the Service Registry (which makes it somewhat similar to a traditional MessageQueue middleware, but that's so SPOF and SPOC and shouldn't have survived the last century, but has unfortunately).

### Classpath and distributed deployment

If used naively, Kontraktor distributed applications require all application classes be present on the classpath of all nodes.
 Designing Remoted Actor interfaces with care and discipline, it is possible to provide a minimal jar containing only the interface and pojos used within the interface methods to clients (see example).
 The Android/1.7 client package enables a standalone connectivity via Json, even not requiring kontraktor.jar in the classpath. Only a subset of kontraktor, sufficient to implement a client is provided (similar to js4k.js JavaScript client).
 An automated deployment utility, capable to rollout changes from a "master" to a set of remote VM's is in the making and already has successfully been deployed in a customers project.

## JavaScript interop additions

Kontraktor implements some Undertow Http Handlers supporting Single Page Apps.

### DependencyResolver

Dependency resolution of JavaScript libraries can be really painful and tends to end up in mess and redundancy (source version, minified version, aggregates of different .js libs). Many copies of the same libraries.

DependencyResolver addresses that:

 * provide kind of a classpath for .js libraries
 * define dependencies of .js libs and automatically aggregate them in correct order into a single file at runtime. The aggregate then can be minified and compressed as a whole.
 This way all .js modules can be loaded with a single http request. Tools like require.js tend to produce a lot of http request's. Frequently its not bandwidth but limited amount of connections which slows down a web app's startup. Doing this dynamically (actually only once per server start) avoids to clutter .js libs and derivates (minified etc.) accross your projects.
 * classpathishly resolve and aggregate resources (e.g. html or css snippets as used with modern javascript frameworks) into a single file at runtime.
 * Potentially transpilers could be run automatically at runtime also. Unfortunately the Nashorn engine seems not mature enough currently (1.8_45) to flawlessly execute big js programs such as typescript, traceur and babel. I was successful with dynamic coffeescript though). Expect more in future releases.

## Security

### unremotable Actor methods

Actor methods annotated with "@Local" cannot be called from remote. This is implemented at receiver side in central dispatch, so there is no way of bypassing this from remote.


### SSL 

(Server Side) SSL-Encryption is supported for Http and WebSocket Remoting. Client Certificate support can be added as the underlying Undertow Webserver currently used actually supports this. Subclassing the `Http4k` enables arbitrary tweaking of the Undertow configuration and setup used.