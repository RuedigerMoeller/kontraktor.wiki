# Overview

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

# Kontraktor's Actor/Eventloop model

Kontraktor implements an ansychronous Actor/Eventloop model similar to what is known from e.g. Node.js and many networking centric libraries. The advantage of asynchronous programming is that throughput is decoupled from latency, that's why any attempt of building distributed systems using traditional multithreading + blocking IO is doomed to fail (people do regardless most often resulting in ridiculously slow and fragile systems).

To avoid "alienation" and name clashes with javax.concurrent, Kontraktor 3's terminology is borrowed from EcmaScript 5, 6 and 7. In addition most of public articles/blogs dedicated to EcmaScript's promises also apply to Kontraktor, which reduces the amount of documentation on my side :).

Namely:

 * "Futures" are called "Promise". Kontraktor's Promise class is similar to Java 8's Completeable Future and follows a naming scheme as known from EcmaScript 6 Promises (with minor adaptions)
 * Promise.then, Promise.catchError, Promise.all, Promise.race like EcmaScript 6, ('all','race' located at Actors class).
 * async/await/yield (stackbased implementation). These are methods of the Promis class.

