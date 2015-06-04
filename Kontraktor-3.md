## Overview

Kontraktor provides an Eventloop/Actor based high level abstraction layer for distributed applications with a  focus on asynchronous (micro-)service oriented architecture patterns. 

This enables to make system distribution and network infrastructure a deployment time decision. 

* High Level, High Performance, High Productivity 

  Kontraktor implements a high performance asynchronous remote message passing scheme featuring a pluggable transport. Wether you are connecting Actors/Services locally, via Http Long Polling, Http Short Polling, Web Sockets or good ol' TCP: Your application code keeps the same. Distribution is a deployment time decision. Same applies to physical message encoding: it's pluggable, so not visible to the application but merely a configuration option.

* Nonblocking Asynchronous foundation. 
  
  Node.js/javascript style Promises, async/await. Asynchronous IO utils for File and Network Access

* Typed Actors/(Micro-)Services
  
  Actors are modelled as a special kind of Java classes, so messages become asynchronous method calls. This keeps existing tooling (refactoring, code completion) working and also reduces boilerplating.
This reduces the pain of concurrency by using message passing Actors/Services instead of threads sharing memory.
 However one isn't forced to use actors style concurrency, if traditional multithreading seems a better fit: Use asynchronous programming only in places where it shines most: when communicating to remote services  and do what ever suits you best inside your Actor/Service implementation.

* Non invasive and open, Pluggable Encoding
  
  Kontraktor does not force the migration or transformation of a whole infrastructure. With optional json based message encoding, its easy to connect to a kontraktor based service from any language using any paradigm and network transport (TCP, Websockets, Http).

* Peer to Peer model for distributed applications. Service oriented Actors
  
  Traditionally, Actor Systems provide full location transparency, assuming a homogenous network infrastructure. In addition this frequently creates software deployment coupling as each node of a cluster needs to have deployed all classes of a system.

  Kontraktor features a service oriented peer-to-peer or client-server model. This is a better match for heterogenous infrastructure (e.g. some nodes are connected via TCP in LAN, others via websockets or http). No cluster wide coupling.

* JavaScript interoperability

 Traditional tooling in the Java universe is a bad fit for modern responsive JavaScript powered browser app's. In addition, huge efforts are done to avoid JavaScript programming at all (transpilers, insanely complex frameworks). 
 From our observation, most of the workarounds are way more complex and error prone than learning and using JavaScript, therefore Kontraktor embraces interoperability with JavaScript clients (browser, Node.js) by providing a websocket and http/longpoll based javascript actor client library.

## Kontraktor's Actor / Eventloop model

Kontraktor implements an asychronous Actor / Eventloop model similar to what is known from e.g. Node.js and many network centric libraries. The advantage of asynchronous programming is that throughput is decoupled from latency, that's why any attempt of building distributed systems using traditional multithreading + blocking IO is doomed to fail (people do regardless most often resulting in ridiculously slow and fragile systems).

### Eventloop, mailbox, callbackqueue

I'll not explain the actor model here, you'll find excellent ressources on google.

In Kontraktor, an actor is scheduled on a single thread. It is guaranteed this is always the same thread. Method calls on the Actor's reference (`self()`) actually enqueue events to the actors mailbox. An Actor owns a second queue called "Callback Queue". Callback methods (of `Callback` and `Promise`) are put as events on the Callback queue so all code stays single threaded. The Callback Queue has priority (helps reducing queue sizes).
 The size of mailbox and calback queue is bounded. If the queue is full because of overload, the enqueuer is blocked. There is an option to throw an exception to the enqueuer (caller) in this case.

Besides the untyped methods 'tell' (=send message fire and forget) and 'ask' (=send message and get a promise returned) Kontraktor provides a typed actor model. All public mehtods of an Actor class automatically are transformed to actually enqueue a message to the actor's mailbox. This has many advantages, namely
 * reduces boilerplating (no message classes needed)
 * refactoring, intellisense works like on normal classes
 * no `if then else if` manual dispatch of messages
 * Actors can implement interfaces and are inheritable
 * Type safety, no accidental ignoring of messages

### Async API

To avoid "alienation" and name clashes with javax.concurrent, Kontraktor 3's terminology is borrowed from EcmaScript 5, 6 and 7. In addition most of public articles/blogs dedicated to EcmaScript's promises also apply to Kontraktor, which reduces the amount of documentation on my side :).

Namely:

 * "Futures" are called "Promise". Kontraktor's Promise class is similar to Java 8's Completeable Future and follows a naming scheme as known from EcmaScript 6 Promises (with minor adaptions)
 * Promise.then, Promise.catchError, Promise.all, Promise.race like EcmaScript 6, ('all','race' located at Actors class).
 * async/await/yield (stackbased implementation). These are methods of the Promise class.

If you are not familar with Futures/Promises style async programming here are some resources:

In addition I'll try give a brief explanation:

* a `Callback` is a lambda function created at caller side and then passed to an actor method. The receiving method then can send an arbitrary amount of objects to the caller. It works similar to a communication channel. Note Kontraktor always ensures a callback method is invoked in the callers thread. This is an important property other actor implementation lack. Actually a callback is an event put onto the callers mailbox (=eventloop queue). Note that Kontraktor automatically routes callback's to your local actor if a remote Actor is connected.
* a 'Promise' is somewhat similar to a Callback, however the callee creates and returns it. The caller then registers a callback lamda. The Promise class handles the edge case, that a result is available before the 'then' callback is registered. Note that unlike to callbacks, only one result or error can be sent to a Promise. Methods are similar to ES6 Promises 'complete(result, error)', 'resolve(result)', 'reject(error)' on callee side, for caller (or sender) side: 'then(result, error)', 'then(result)', 'thenAnd()', 'catchError(error)'.
* 'Promise.await' enters the event-poll loop and returns once the the promise is resolved. This means other messages potentially modifying your Actor's state are processed meanwhile. Note that 'await' does not block a thread this way. If await is called from a a "normal" non-actor thread, the thread is blocked until the Promise is resolved.
* 'Promise.yield(), Promise.yield(timeMillis)', 'yield()' enters the eventloop processing messages if available on mailbox or callback queue and returns if mailbox(es) are empty. This can be useful if an actor method enqueues a lot of callbacks to self() or does an operation of long duration. 'yield(timeMillis)' enters event loop polling for the given ymount of time.