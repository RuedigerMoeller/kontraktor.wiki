## Short introduction to Actors

An actor is similar to a class, except

* a method call (or msg) delivers results asynchronous
* all methods of an actor are executed single threaded (no parallelism)

Technically this is implemented by associating a message queue with each instance of an actor class. The actor's excecution thread then will read messages (method calls) from this queue and process them in order.

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* because of the asynchronous message passing, actor based applications can be distributed later on without the need to change the source. Design for distributability. Decide at deployment time.

### Why another actor framework and not Akka

Akka is a great framework and has paved the way by making the Actor pattern popular and well known. I have taken many ideas from Akka. In my opinion Actors are the way to deal with future challenges 
like 
* massive multi core CPU's (number of CPU's is increasing constantly)
* distributed, high avaiability applications
* defer the decision on what runs distributed to deployment time (create applications which are inherently distributable by default, even if not required in the first place).

Why Kontraktor:

* Writing stuff is my way to get a deep understanding of a topic
* Akka is somewhat Scala'ish, some boilerplate code is required when using it from Java. Kontraktor is for Java.
* Kontraktor uses a typed Actor implementation (tools like code-completion and refactoring work for actors)
* Kontraktor has a more explicit Actor/thread assignment.
* Kontraktor 2.x has a different model for remoting/distribution than Akka.
* Kontraktor has a strong focus on performance, throughput and efficiency.

### General attitude/mission statement

Performance and programmer productivity are frequently diametral targets. Kontraktor aims for high convenience and abstraction while implementing the foundation with a major focus on performance. 

* High level of abstraction over performance, but
* highly optmized foundation (encoding/decoding/remoting/logging). The deeper down the softwarestack, the more important efficient implementation is. 
* fanatic DRY. A class or Actor defined in a source file already provides all necessary information regarding structure of data and call interface. There is no need for additional information/message definitions or schema's. Encoding for persistence or remoting should be invisible at application level.

you'll see some applications get trivial once handcrafted multithreading, bit+byte fiddling + interfacing boilerplate is removed.

## Getting started with actors

### project setup

### messages

```java
```

### what is happening behind the scenes ?

### this and self()
Inside an actor 'this' references directly to the actor method implementation, so calls on "this" work
the same as in usual classes.
However if an actor needs to pass a reference to itself to to the outside or wants to enqueue a message to itself instead of directly calling it, `self()` can be used.
`self()` refers to the queue backed proxy object of an actor, its called the actor reference. All method calls done on self() are not exectuted directly, but are enqueued to the actors mailbox. 

example for `self()` vs `this`
```java
    public void $someActorMethod(int x) {
        if ( x == 0 )
            return;
        else if ( x <= 100 ) {
            $computeSomething(x); // normal direct method call
        } else {
            self().$someActorMethod(100);   // enqueue message to self
            self().$someActorMethod(x-100); // enqueue message to self
        }
    }
```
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
