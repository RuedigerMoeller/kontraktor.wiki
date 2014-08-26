## Short introduction to Actors

An actor is similar to a class, except

* a method call (or msg) delivers results asynchronous
* all methods of an actor are executed single threaded (no concurrency)

Technically this is realized by associating a message queue with each instance of an actor. The actor's excecution thread then will read messages (method calls) from this queue and process them in order.

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* because of the asynchronous message passing, actor based applications can be easily distributed later on without the need to change the source. This does not work well with 'normal' classes as a synchronous method calls are hit massively by network latency.

### Why another actor framework and not Akka

Akka is a great framework and has paved the way by making the Actor pattern popular and well known. I have taken many ideas from Akka. In my opinion Actors are the way to deal with future challenges 
like 
* massive multi core CPU's (number of CPU's is increasing constantly)
* distributed, high avaiability applications
* defer the decision on what runs distributed to deployment time (create applications which are inherently distributable, even if not required in the first place).

BUT:

* Writing stuff is my way to get a deep understanding of a topic
* Akka is somewhat Scala'ish, some boilerplate code is required when using it from Java. Kontraktor is for Java, code is very compact, no definition of message classes or actor is interfaces required.
* Kontraktor uses a typed Actor implementation (tooling like code completion and refactoring still work)
* Kontraktor differs in design philosophy as it orients for a course grained actor design. The majority of your code still will be plain OOP. A Kontraktor Actor can be seen as kind of replacements for multithreading and to structure your application its possible to run your actors distributed for scaling or other reasons.
* Kontraktor Actors can be assigned more explicitely to threads. There is no magic pony execution service. Has advantages and disadvantages ofc.
* Kontraktor 2.x has a different model for remoting/distribution.
* Building distributed/SOA/microservice apps with ease is key focus.
* Kontraktor has a stronger focus on performance and throughput.

### General attitude/mission statement

Performance and programmer productivity are frequently diametral targets. Kontraktor aims for high convenience and abstraction while implementing the foundation with a major focus on performance. 

* High level of abstraction over performance, but
* highly optmized foundation (encoding/decoding/remoting/logging). The deeper down the softwarestack, the more important efficient implementation is. 
* fanatic DRY. A class or Actor defined in a source file already provides all necessary information regarding structure of data and call interface. There is no need for additional information/message definitions or schema's. Encoding for persistence or remoting should be invisible at application level.

you'll see some applications get trivial once bit+byte fiddling and interfacing boilerplate is removed.

## Getting started with actors

### project setup

### messages

```java
```

### what is happening behind the scenes ?
### this and self()
### constraints
### callbacks, futures and promises
### actor lifecycle
### @Callerside, @InThread
### misc (blocking code, timers)
### logging, metrics

## Remoting

### Overview + Remoterefs model
### close, stop
### access control/security
### TCP
### Http/WebServices
####encoding
####pipelining
####netty adaptor
### Websockets
### Message Bus, Many to Many
### Spores
