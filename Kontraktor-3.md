# Overview

Kontraktor provides an Eventloop/Actor based high level networking abstraction layer with a strong focus on distributed and asynchronous service oriented architecture patterns.

* High Level, High Performance, High Productivity 

  Kontraktor implements a high performance asynchronous remote message passing scheme featuring a pluggable transport. Wether you are connecting Actors/Services locally, via Http Long Polling, Http Short Polling, Web Sockets or good ol' TCP: Your application code keeps the same. Distribution is a deployment time decision.

* Nonblocking Asynchronous foundation. 
  
  Node.js/javascript style Promises, async/await. Asynchronous IO utils for File and Network Access

* Typed Actors/(Micro-)Services
  
  Actors are modelled as a special kind of Java classes, so messages become asynchronous method calls. This keeps existing tooling (refactoring, code completion) working and also reduces boilerplating

* Non invasive and open
  
  Kontraktor does not force the migration or transformation of a whole infrastructure. With optional json based message encoding, its easy to connect to a kontraktor based service from any language using any paradigm and network transport (TCP, Websockets, Http).

* Peer to Peer model for distributed applications. Service oriented Actors
  
  Traditionally, Actor Systems provide full location transparency, assuming a homogenous network infrastructure. In addition this frequently creates software deployment coupling as each node of a cluster needs to have deployed all classes of a system.

  Kontraktor features a service oriented peer-to-peer or client-server model. This is a better match for heterogenous infrastructure (e.g. some nodes are connected via TCP in LAN, others via websockets or http). No cluster wide coupling.

* Reduce the pain of Concurrency by using message passing Actors/Services instead of Threads sharing memory
 
 However if traditional multithreading is a better fit for you: No problem. Use asynchronous programming in places where it shines most: when communicating over the network and do what ever suits you best inside your Actor/Service implementation.
