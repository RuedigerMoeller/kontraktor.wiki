## Short introduction to Actors

An actor (in Kontraktor) is similar to a class, except

* a method call (== message) is executed asynchronous. To avoid confusion, as a convention all
  asynchronous methods are flagged with a '$' as first character of method name. Kontraktor automatically transforms a method call into a message which is put onto a queue (mailbox). The queue is processed asynchronous and single threaded.
* all methods (=messages) of an actor are executed single threaded (no parallelism). There is no shared state (kontraktor allows to explicitely break this using annotations to allow synchronous access to e.g. immutable state of an actor)

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* actor based applications can be distributed with ease. Design for distributability. Decide at deployment time.
* Threads are a limited resource. As network latency is bound to physics, there will be no improvement regarding latency regardless of hardware improvements.
 
A busy distributed system tends to have a lot of requests/messages in flight. If a thread is consumed for each (blocking) remote request (as with synchronous RPC/Messaging) the number of requests in flight is limited to the amount of threads your hardware is able to support. As the number of messages in flight easily can be in the hundreds of thousands in a busy distributed application, synchronous request/response **always** perform poorly (cpu is shuffeling threads, everybody is waiting ..). There is no magical solution to this, so its required to use an asynchronous style of programming (e.g. with Actors) when crossing machine (or even thread) boundaries in order to make use of your hardware's capabilities.

Even worse, the trend to cloud deployment and WAN-distributed applications will increase network hop latency even more so blocking, synchronous request/response per client throughput lowers to ridiculous levels (like < 50 per second).

### messages vs methods

Current actor frameworks remind on first attempts of object orientation in C: a method was called handcrafted like 'receive( objectPtr, "methodName")' and the receiving class had kind of manual dispatch for incoming methods. In Kontraktor, all public methods of an actor class are automatically converted into asynchronous messages. The arguments of an asynchronous method make up a message object put on to the actors mailbox. This keeps code boilerplatefree. Refactoring, code completion and other common tools still work. Its also possible to subclass actors and override message handling (async methods).

```java
// method call
int result = obj.getXY();

// actor message
actor.$getXY().then( (result, error) -> { .. } );
```

### what is happening behind the scenes ?

Technically actors are implemented by associating a message queue with each instance of an actor class. The actor's excecution thread then will read messages (method calls) from this queue and process them in order.
An actor instance divides into 2 parts. 

* the real implementation
* an instrumented facade, the "Actor Ref". The actor refs gets generated behind the scenes and is a subclass of the Actor implementation class, but any public method call is translated into putting a message (made of the method's arguments) to the mailbox of the actor. 

The actor ref only is accessible to outer code. This way its guaranteed no foreign threads accidentally access an actor's state concurrently. 

### this and self()
Inside an actor, 'this' denotes the actor implementation class, so calls on "this" work
the same as in usual classes.
However if an actor needs to pass a reference to itself to the outside or wants to enqueue a message to itself, `self()` can be used.

example for `self()` vs `this`
```java
    public void $someActorMethod(int x) {
        $computeSomething(x);          // normal direct method call
        self().$computeSomething(x);   // enqueue message to self
    }
```
**Type issues with `self()` when subclassing**

Kontraktor uses some generics trickery in order to have the self() method return the type of the current class as one does not want to cast like `((ActorSubclass)self()).actorSubclassMethod()`. Therefore its required
to define an Actor class like
```java
public class MyActor extends Actor<MyActor> { .. }
```
This way the return type of `self()` is correctly defined. This gets even more complicated once a class deriving Actor needs be subclassed.
This can be done like this:
```java
// abstract class extending actor
public abstract class AbstractService<T extends AbstractService> extends Actor<T> {
...
}
```

an Actor class subclassing this then is defined like:
```java
public class ConcreteService extends AbstractService<ConcreteService> {
...
}
```

If this gets too complicated (deeper hierarchy of inheritance), its always possible to overload self() returning the appropriate return type like
```java
public MyConcreteClass self() { return (MyConcreteClass)super.self(); }
```
 

### Constraints

As Kontraktor generates classes at runtime, one should stick to the Callback interface defined by
Kontrakor as this is recognized by the Runtime and treated special. Note that 'special' Classes like `Callback` are recognized only if part of the arguments of a method, not when nested inside an object graph (performance consideration, cannot deep scan object graph at runtime for each method call).

Overloading is not supported for public message-methods (so each method must have a distinct name). **Overriding** is supported.

### Callbacks, Futures and Promises, Spore's

**Callbacks** are a common pattern of asynchronous communication/message passing. The built in `Callback`
interface of Kontraktor looks like this

```java
public interface Callback<T> extends Serializable
{
    public void receive(T result, Object error );
}
```
example of a message requiring a callback
```java
public void $whatTimeIsIt( Callback<Long> result ) {
    result.receive( System.currentTimeMillis(), null );
}
```
example of a call to such a message:
```java
anActor.$whatTimeIsIt( (res,err) -> System.out.println(res) );
```
The difference to "normal" non-actor callback usage is, that Kontraktor will automatically run
the callback method inside the callers actor thread. This is important as a naive callback approach introduces multithreaded access to your actor state, as the callback method will run in a foreign thread.

**Note:** The built-in `Callback` class is recognized and transformed by Kontraktor (args of a message are scanned). In case of remoting, automatic Callback ID registration/deregistration is done behind the scenes. 
So defining your own `Callback` interfaces will not work or will work with limitations only (see `@InThread`).

A `Future` is like a callback created on receiver side. Futures enable some elegant programming patterns, though it requires some time to get used to them.

```java
public Future<Long> $whatTimeIsIt() {
    return new Promise(System.currentTimeMillis());
}
```
the sender then does:
```java
anActor.$whatTimeIsIt()
    .then( (res,err) -> System.out.println("Time is:"+res) );
    // .then( .. ) .map( .. )
```
or (more convenient but slower)
```java
anActor.$whatTimeIsIt()
    .timeoutIn(1000)
    .onResult( res -> System.out.println("Time is:"+res) )
    .onError(  err -> System.out.println("Error is:"+err) )
    .onTimeout( to -> System.out.println("Timeout !") );
```

What's happening:
* when the sender invokes the `$whatTimeIsIt()` message, it synchronously obtains a future object (generated by Kontraktor behind the scenes). 
* Once the message is taken+processed from the mailbox of the receiving actor, the result of the "Promise" is automatically forwarded to the `Future` object held by the sender. The "then" method of the future gets called int the processing thread of the sender (guarantee of single-threadedness).

A future having obtained a result is called "fulfilled". The "Promise" object can be passed to further processing, "fulfillment" can be arbitrary delayed.

example: returning an unfulfilled promise
```java
public Future<Long> $whatTimeIsItIn(long millis) {
    Promise<Long> p = new Promise<>(); // unfulfilled
    // fulfill the promise with a delay
    delayed( 
      millis, 
      () -> p.receive( System.currentTimeMills, null /*no error*/) );
    return p; // unfulfilled
}
```
or like this
```java
public Future<Long> $whatTimeIsItInInternet() {
    Promise<Long> p = new Promise<>(); // unfulfilled
    // fulfill the promise with a delay
    $crawlInternetForCurrentTime().then( 
      (r,e) -> p.receive( r, e ); // fulfil promise
    );
    return p; // unfulfilled
}

public Future<Long> $crawlInternetForCurrentTime(long millis) {
    Promise<Long> p = new Promise<>(); // unfulfilled
    // crawl internet, when time found p.receive( time, null );
    [..]
    return p; // unfulfilled
}
```
the unfulfilled promise in this example is fulfilled once the internet crawling
message has been processed successful.

**yield**

`yield( future, future, ..).then(.)` allows to execute the given `then`-closure once all futures have completed and receives an array of completed futures. Their result can be acessed using future[i].getResult().

**streaming**

In contradiction to a future, a callback may receive several result objects. When planning to do this with remoted actors, the sender of a callback has to send "Actor.CONT" as an error object for each non-final response to signal more results might be received. If an error is signaled or the error object is null, internal housekeeping will release the data structures required to route a callback result coming in from a remote actor.
E.G. ```callback.receive( someObject, CONT ); callback.receive( someObject, CONT ); callback.receive( someObject, null );```

####Spore's

**Note:** The idea of sending code to data instead vice versa is not new (e.g. query languages like SQL, map reduce), however I took the name "Spore" from a Scala lib to avoid introducing another terminology.

The original actor model defines a pure asynchronous message passing system. It misses one important pattern.

You can
* move data to code (send/receive messages from an actor)
* move code to data (e.g. map-reduce, sql)

The idea is not exactly new, however with statically compiled languages this is hard to implement. Using Kontraktor "Spores" we can pass a snipped of code to an (e.g. remote) actor. This snipped of code then works on the receiving actors data (using the receiving actors thread) and talks back to the sender via a callback "channel".

In distributed systems its cheaper to send a snipped of code and let it work on the data in a remote actor instead of streaming the a data set over the wire to the receiving actor to do some computation. 

An examples is query-like functionality. A remote actor owns a big collection and you want to compute some aggregation or just filter the collection and send some results back.

```java
store.$stream(
    new Spore() {
        // LOCAL init is executed at sender side
        int hits; // state used in remote
        {
            hits = 0; // intialize / capture state on caller side
        }
        // REMOTE method executed remotely/in foreign actor, receiver side
        // you can access any state captured (held by the spore object directly)
        public void remote(Object input) {
            if ( input instanceof SampleRecord &&
                ((SampleRecord) input).getHits() > 10 && 
                ((SampleRecord) input).getHits() < 100 ) {
                    receive(input, Callback.CONT); // send back
                    hits++;
                }
            } else {
                if ( Callback.FIN.equals(input) ) {
                    // send back and signal finish
                    receive(hits,Callback.FIN);
                }
            }
        }
    }.then( (result, error) -> {
            if ( Callback.FIN.equals(error) ) {
                System.out.println("Hits:"+result);
            }
            System.out.println("local received match "+result);
    });
);
```

message declaration on receiver side:

```java
public void $stream( Spore spore ) {
    // stream data to the spore
    store.values().forEachRemaining( (v) -> spore.remote(v) );
    // signal finish to spore 
    spore.remote(Callback.FIN);
}
```

**Constraint** A spore must not access fields of its enclosing class as the hidden `this$0` reference is automatically cleared during serialization. This is not a real constraint, you can capture any state from the outer class as shown above in the initializer block of the `Spore` which is executed on caller side. Note you can  introduce parallelism accidentally by accessing the parent class from an anonymous spore.

**Update** since kontraktor 2.0-beta3 its recommended to listen to remote results in a different way like:
```java
store.$stream(
    new Spore() {
        // REMOTE method executed remotely/in foreign actor, receiver side
        // you can access any state captured (held by the spore object directly)
        public void remote(Object input) {
            [...]
        }
    }.then( (result, error) -> {
        // LOCAL this method is invoked on sender side and receives
        // the results evaluated remotely by the spore
    });
);
```
This avoids nasty issues caused by accidental serialization of local state/lambdas.

### Actor Lifecycle

Actors need explicit lifecycle management. `$stop()` terminates an actor. `$close` terminates an actor and in addition closes the associated network connection (in case of remoting). As one can handout multiple remote actor references via a single connection, calling `$stop` on a remote actor will just stop the actor, `$close` will close the connection and therefore invalidate all actor references obtained/routed via the associated connection. 

### @Callerside, @InThread

For pragmatice reasons, its possible to declare methods @Callerside. This means they are executed in the calling actors thread. They are executing directly on the actor-proxy instance, so they cannot access fields of the actor (they will be empty/unitialized). However they may invoke messages on the target actor.

There are two major applications for this
* utility methods, which finally delegate to 'non-@callerside' methods.
* breaking the encapsulation and access local actor state. This can be useful to access final fields of an actor e.g. to put an actor to a hashmap. Ofc an application may also decide to allow synchronous access to synchronized/threadsafe fields of an actor. 

As @Callerside methods execute on the actor-proxy instance, its required to delegate to the real actor instance. e.g.:
```java
@Callerside public int getMyActorId() {
    return getActor().actorId;
}
```
**Warning 1** this does not work when using a remoted actor.

**Warning 2** this way concurrent (multiple threads) access to local actor state is possible. You need to apply traditional thread-safe programming patterns then (volatile, atomic's, ConcurrentHashMap). 

@InThread allows to wrap interfaces into a thread-changing proxy. Its used by Kontraktor internally to implement core interfaces like `Callback` Check the sourcecode of kontraktor for examples.

### Misc (blocking code, timers)

**Never block an actors execution thread** as this will easily starve execution of other actors or create deadlocks because the mailbox of the blocked actor does not accept messages anymore.

In order to call blocking code (e.g. a synchronous webservice, synchronous database interface, access to remote file system) use `Actor.exec`:

```java
public void $myActorMethod(..) {
   exec( () -> return dataBase.doBlockingOperation() )
     .onResult( r -> ... ) 
     .onError( e -> ... );
   // or just '.then( (res, err) -> ... )'
}
```

Its possible to execute a closure with delay using `delayed`.
Example (from 4K source):
```java
    public void $runPing(long millis) {
        if ( System.currentTimeMillis() - lastPong >= NUM_MISSING_PONGS_FOR_TIMEOUT * millis ) {
            server.removeSession(context);
            self().$onClose();
            self().$stop();
        }
        if ( ! isStopped() ) {
            server.sendWSPingMessage(context);
            // trigger next ping
            delayed(millis, () -> $runPing(millis)); 
        }
    }
```

### Scheduling Actors onto Threads
> Use course grained Actor designs. Actors are meant to replace threads, not to replace classes.

#### ElasticScheduler

By default each Actor gets a dedicated `ElasticScheduler` having a default queue size of 32768 (see `ElasticScheduler.DEFAULTQSIZE`) and a single thread assigned. 
Its possible to assign several Actors to the same ElasticScheduler instance. A M to N mapping of actor to threads can achieved by assigning a number of threads (default is 1) to a shared `ElasticScheduler`. 

`ElasticScheduler` then laod balances N actors to M thread using a unique runtime profiling based dispatching algorithm which minimizes context switches and cache misses. Compared to plain `java.*.Executor` driven dispatching actor messages on to random threads (=Cache miss+Context switches), kontraktor's `ElasticScheduler` keeps a dynamically recomputed Actor-to-Thread affinity in order to achieve maximum performance (=reduce context swicthes and cache misses).

If an ElasticScheduler has assigned e.g. 4 threads and 50 actors, it will initially try to run all actors on a single thread, adding new threads (up to 4 in this example) only if current threads cannot handle the load. As (backoff'ed) spin looping is used to poll actor queues, this also reduces CPU usage in low load scenarios.

details see following blog-posts:

http://java-is-the-new-c.blogspot.de/2014/10/alternatives-to-executors-when.html

http://java-is-the-new-c.blogspot.de/2014/10/experiment-cache-effects-when.html

http://java-is-the-new-c.blogspot.de/2014/10/follow-up-executors-and-cache-locality.html

#### QueueSizes

#### Deadlocks

#### Dealing with stopped/blocked actors

### Logging

By default, logging is done to sysout. (Note there are also some global flags to increase verbosiness in case you run into trouble e.g. `ElasticScheduler.DEBUG_SCHEDULING` in case of deadlock trouble or `DispatcherThread.DUMP_CATCHED` to let kontraktor print stacktraces on exceptions put into a future.

Kontraktor logs asynchonously. In order to redirect log to your favourite logger its possible to plug in an adaptor (example of redirecting log to a remote node):

```java
Log.Lg.$setLogWrapper(
     (Thread t, int severity, Object source, Throwable ex, String msg) -> {
         String exString = null;
         if (ex != null) {
             StringWriter sw = new StringWriter();
             PrintWriter pw = new PrintWriter(sw);
             ex.printStackTrace(pw);
             exString = sw.toString();
         }
         if (actor.isStopped()) {
             if (Log.Lg.getSeverity() <= severity)
                 Log.Lg.defaultLogger.msg(t, severity, source, ex, msg);
         } else {
             actor.$remoteLog(severity, nodeId + "[" + source + "]", exString == null ? msg : msg + "\n" + exString);
         }
     }
);
Log.Lg.warn(this, " start logging from " + nodeId);
```

Note this only replaces the internal (synchronous) logwriter, the asynchronous handling of logging is kept.

## Remoting

### Overview + Remoterefs model

Kontraktor has a different model for actor distribution than the original actor model proposes. The original actor model assumes, actors can reach each other via a uniform network infrastructure. 

In Kontraktor, a point to point chain is built implicitely. An actor reference (proxy) to a remote actor routes all calls using the connection it was obtained from. This means if an actorref is passed from A=>B=C, a message send onto the actor ref from process C will take the route C=>B=>A (and reverse in case of a callback or future returned).

Advantages are:
* network can be heterogenous (e.g. some actors are reachable via LAN, some are reachable via websockets or plain http, still they can interact).
* there is no need for a central registry tracking the location of actors

Disadvantages are, that one has to avoid passing remote references along several hops, as this will create overhead and latency depending of the number of hops. 
As I believe its convenient to have a high level of abstractions, its still true that fully "transparent" remoting isn't really achievable in practice. Philosophy of Kontraktor is to design an application distributable upfront (by adding "remoteable" Actor-Interfaces even when running single process). Depending on real world deployment and performance requirements one then may choose level of distribution at deployment time.
Remoteable Actors should avoid handing out/requiring actor refs in their public service interface in order to avoid strong coupling and message routing overhead. Service-Style interface design is preferable here (not mandatory ofc).

In case e.g. a Gateway component acting as a mediator facade to assign (sharded) backend services to client applications, handing out remote refs to backend actors does not inflict overhead as there will be kind of routing / message forwarding anyway.

So Kontraktors distribution model matches real infrastructire topology better compared to the vision of a homogenous network topology.

### Access Control/Security

Frequently not all messages available on an actor interface should made available to remote clients. Kontraktor provides the @Local annotation to flag 'unremotable' methods. Additionally, this can be configured (depends on transport stack, e.g. 4K server allows to forbid/allow methods available for web clients by configuration files). One probably would like clients to disallow calling $stop() on a remote actor ;).

### TCP

Exposing actors via TCP is straight forward. Note all arguments must be serializable.

See example code here: 

https://github.com/RuedigerMoeller/advcalendar2014/blob/master/src/main/java/keyvalue/KVServer.java

related blog post: http://java-is-the-new-c.blogspot.de/2014/12/a-persistent-keyvalue-server-in-40.html

see 'Getting started with Kontraktor remoting' for details

### Http/WebServices

its possible to generically expose an actor via http. JSon / KSon encoding is used then for communication. As string encodings and HTTP protocol semantics add additional constraints, this can be used with simple structured actors only (no passing of references etc.).
This feature is not officially supported in 2.0 as there is neither enough documentation nor enough test coverage.
I actually have a working application allowing to expose Java actors to JavaScript clients seamlessly over websockets (even implementation of actors in JS + calling them from Java is possible). 

####netty adaptor, Websockets
alpha, see 4k webserver project (alpha)
I am currently also investigating ways to plug into new jee 7 servlet 3.1 async features.

### Message Bus, Many to Many
fast-cast could be used for basic 1:N reliable UDP messaging. A convenience wrapper built upon kontraktor might be released later (2015).