## Short introduction to Actors

An actor is similar to a class, except

* a method call (or msg) delivers results asynchronous
* all methods of an actor are executed single threaded (no parallelism)

Technically this is implemented by associating a message queue with each instance of an actor class. The actor's excecution thread then will read messages (method calls) from this queue and process them in order.

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* because of the asynchronous message passing, actor based applications can be distributed later on without the need to change the source. Design for distributability. Decide at deployment time.

### General attitude/mission statement

Performance and productivity are diametral targets frequently. Kontraktor aims for high convenience and abstraction while implementing the foundation with a strong focus on performance. 

* High level of abstraction over performance, but
* highly optmized foundation (encoding/decoding/remoting/logging). The deeper down the softwarestack, the more important efficient implementation is. 
* fanatic DRY. A class or Actor defined in a source file already provides all necessary information regarding structure of data and call interface. There is no need for additional information/message definitions or schema's. Encoding for persistence or remoting should be invisible at application level.

you'll see some applications get trivial once handcrafted multithreading, bit+byte fiddling + interfacing boilerplate is removed.

## Getting started with actors

### project setup

### Hello Kontraktor

### messages vs methods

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

**Callbacks** are a common pattern for asynchronous communication/message passing. The built in Callback
interface of Kontraktor looks like this

```java
public interface Callback<T> extends Serializable
{
    public void receiveResult(T result, Object error );
}
```
example for a message requiring a callback
```java
public void $whatTimeIsIt( Callback<Long> result ) {
    result.receiveResult( System.currentTimeMillis(), null );
}
```
example of a call to such a message:
```java
anActor.$whatTimeIsIt( (res,err) -> System.out.println(res) );
```
The difference to "normal" non-actor callback usage is, that Kontraktor will automatically call
the callback's method inside the callers actor thread. This is important as a naive callback approach introduces multithreaded access to your actor state, as the callback method will run in a foreign thread.
This is a major hassle when using callbacks in a non-actor system: Callbacks frequently introduce multithreaded access to datastructures, as the callback method is not executred in the sender thread, but receiver thread.

**Note:** The built-in `Callback` class is recognized and transformed by Kontraktor (args of a message are scanned) and by Kontraktor transparent remoting (automatic Callback ID registration/deregistration). So defining your own Callback interfaces will not work or will work with limitations (see `@InThread`).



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
