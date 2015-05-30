# Overview

Kontraktor provides an Eventloop/Actor based abstraction layer with a strong focus on distributed and asynchronous SOA/microservices architecture patterns.

* Nonblocking Asynchronous foundation. 
Node.js/javascript style Promises, async/await. Asynchronous IO utils for File and Network Access

* Typed Actors
Actors are modelled as a special kind of Java classes, so messages become asynchronous method calls. This keeps existing tooling intact and also avoids a lot of boilerplating

* High Level, High Performance, High Productivity Networking
Kontraktor implements a high performance asynchronous remote message passing scheme featuring a pluggable transport. Wether you are doing Http Long Polling, Http Short Polling, WebSockets or good ol' TCP: Your application code keeps the same. Distribution is a deployment time decision.

* Peer to Peer model for distributed applications
Traditionally, Actor Systems provide full location transparency, in turn requiring a very homogenous network infrastructure. In addition this creates coupling as each node of a distributed systems needs to have all classes of the overall system deployed.

Kontraktor features a service oriented peer-to-peer or client-server model. This model is a better match for heterogenous infrastructure (e.g. some nodes are connected via TCP in LAN, others via websockets or http). No cluster wide coupling.
