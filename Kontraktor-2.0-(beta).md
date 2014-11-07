> This is a highlevel description of the Kontraktor actor framework. For a hands-on example driven introduction refer to the "Getting Started" wiki page.

## Short introduction to Actors

An actor (in Kontraktor) is similar to a class, except

* a method call (== message) delivers results asynchronous. To avoid confusion, as a convention all
  asynchronous methods are flagged with a '$' as first character of method name.
* all methods (=messages) of an actor are executed single threaded (no parallelism). There is no shared state (kontraktor allows to explicitely break this using annotations to allow synchronous access to e.g. immutable state of an actor)

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* actor based applications can be distributed with ease. Design for distributability. Decide at deployment time.

### General attitude/mission statement

Performance and productivity are diametral targets frequently. Kontraktor aims for high convenience and abstraction while implementing the foundation with a strong focus on performance. 

* High level of abstraction over performance, but
* highly optmized foundation (encoding/decoding/remoting/logging). The deeper down the softwarestack, the more important efficient implementation is. 
* fanatic DRY. A class or Actor defined in a source file already provides all necessary information regarding structure of data and call interface. There is no need for additional information/message definitions or schema's. Encoding for persistence or remoting should be invisible at application level.

you'll see some applications get trivial once handcrafted multithreading, bit+byte fiddling + interfacing boilerplate is removed.

### messages vs methods

Current actor frameworks remember me on first attempts of OO in C, where a method was sent manually like 'receive( objectPtr, "methodName")' and the receiving class had kind of manually dispatch for incoming methods. In Kontraktor all public methods of a class are converted to asynchronous messages, the arguments of a method are converted to a message object put on the actors mailbox. This keeps code boilerplatefree, also refactoring, code completion and other common tools still work. Its also possible to subclass actors and override message handling.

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

The actor ref is made accessible to outer code, this way its guaranteed, that no foreign threads accidentally access an actors state concurrently. 

There are other actor frameworks out there requiring explicitely definition and dispatch of messages, however I think Kontraktor's (more restrictive) model of "message == asynchronous method call" reduces boilerplate, keeps type safety (refactoring, code completion still work) and therefore is advantageous.


### this and self()
Inside an actor 'this' references directly to the actor method implementation, so calls on "this" work
the same as in usual classes.
However if an actor needs to pass a reference to itself to to the outside or wants to enqueue a message to itself instead of directly calling it, `self()` can be used.
`self()` refers to the queue backed proxy object of an actor, its called the actor reference. All method calls done on self() are not exectuted directly, but are enqueued to the actors mailbox. 

example for `self()` vs `this`
```java
    public void $someActorMethod(int x) {
        $computeSomething(x);          // normal direct method call
        self().$computeSomething(x);   // enqueue message to self
    }
```
**Type issues with `self()` when subclassing**

### Constraints

As Kontraktor generates classes at runtime, one should stick to the Callback interface defined by
Kontrakor as this is recognized by the Runtime and treated special. Note that 'special' Classes like `Callback` are only recognized when part of the arguments of a method, not when nested inside an object graph (performance consideration, cannot deep scan object graph at runtime).

Overloading is not supported for public message-methods. So each method must have a distinct name. **Overriding** is supported ofc.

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
The difference to "normal" non-actor callback usage is, that Kontraktor will automatically call
the callback's method inside the callers actor thread. This is important as a naive callback approach introduces multithreaded access to your actor state, as the callback method will run in a foreign thread.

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
anActor.$whatTimeIsIt().then( (res,err) -> System.out.println("Time is:"+res) );
```

What's happening:
* when the sender invokes the `$whatTimeIsIt()` message, it synchronously obtains a future object (generated by Kontraktor behind the scenes). 
* Once the message is taken+processed from the mailbox of the receiving actor, the result of the "Promise" is automatically forwarded to the `Future` object held by the sender. The "then" method of the future gets called int the processing thread of the sender (guarantee of single-threadedness).

A future having obtained a result is called "fulfilled". The "Promise" object can be passed to other calles and the "fulfillment" can be arbitrary delayed.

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
message has been processed successful. Ofc the internet crawling could be done by a completely different actor running on another machine.

**yield**

`yield( future, future, ..).then(.)` allows to execute the given then-closure once all futures have completed. You receive an array of completed futures. Access their result using future[i].getResult().

**streaming**

In contradiction to a future, a Callback can may receive several result objects. When planning to do this with remoted actors, the sender of a callback has to send "Actor.CONT" as an error object for each response to signal more results might be received. Else internal housekeeping will release the data structures required to route a callback result coming in from a remote actor.
E.G. `callback.receive( someObject, CONT );`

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
        int hits; // state used in remote
        {
            hits = 0; // intialize / capture state on caller side
        }
        // method executed remotely/in foreign actor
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

        // this method is invoked on sender side and receives
        // the results evaluated remotely by the spore
        public void local(Object result, Object error) {
            if ( Callback.FIN.equals(error) ) {
                System.out.println("Hits:"+result);
            }
            System.out.println("local received match "+result);
        }
    }
);
```
message declaration on receiver side:
```java
public void $stream( Spore spore ) {
    // stream data to the spore
    store.values().forEachRemaining( (v) -> spore.remote(v) );
    // signal finishe to spore 
    spore.remote(Callback.FIN);
}
```
another example: using a spore to count elements of foreign (remote) actor:
```java
store.$stream(
    new Spore() {

        int count = 0;

        @Override
        public void remote(Object input) {
            if (Callback.FIN.equals(input)) {
                receive(count, Callback.FIN);
            } else {
                count++;
            }
        }

        @Override
        public void local(Object result, Object error) {
            System.out.println("Number of entries "+result);
        }
    }
);
```

**Remoting Constraint** A spore must not access fields of its enclosing class as the hidden `this$0` reference is automatically cleared during serialization. This is not a real constraint, you can capture any state from the outer class as shown above in the initializer block of the `Spore` which is executed on caller side. Note you can accidental introduce parallelism by accessing the parent class from an anonymous spore, especially if it is used locally (this$0 will not be nulled then).
 
```java
remoteRef.$someMethod(
    new Spore() {
        List capturedFromOuter;
        {
            // intialize / capture state
            capturedFromOuter = someFieldOfOuterClass; 
        }
        public void remote(Object input) {
            // code to be executed remotely
        }
        public void local(Object result, Object error) {
            // code receiving results sent by the remote() method
        }
    }
);
```

### actor lifecycle

Actors need explicit lifecycle management. `$stop()` terminates an actor. `$close` terminates an actor and in addition closes the associated network connection (in case of remoting). As one can handout multiple remote actor references via a single collection, calling `$stop` on a remote actor will just stop the actor. `$close` will close the connection and therefore invalidate all actor references obtained/routed via the associated connection. 

### @Callerside, @InThread
### misc (blocking code, timers)
### logging, metrics

## Remoting

### Overview + Remoterefs model

Kontraktor has a different model for actor distribution than the original actor model description proposes. In the original Actor model, an Actor Ref is location transparent. So if Actor A sends a reference to itself to B, and B forwards to C, all calls of C onto A's remote ref will be directly routed to A.

The original actor model assumes all actors are reachable via a uniform network infrastructure. 

In Kontraktor, a point to point chain is built implicitely. An actor obtaining an actor ref remembers the connection source of the actor ref. This eases things and reduces bandwidth (and encoding) requirements when passing remote references. So if A passes a remoteref ref(A) to B, and B passes the ref to C. A call from C onto ref(A) results in a message flow C => B, B => A (and reverse in case of a callback).

Advantage besides a simpler implementation is, that one can deal more easily with heterogenous network structures. E.g. a MiddleLayer-Actor-Server may pass an Reference of a Backend Service to an JavaScript implemented Actor living in the browser via Http which would not be possible without point-2-point routing as a browser cannot talk directly to the backend service network wise.

A backdraw is, that one has to avoid passing remote references doing more than 2 hops, as this will create overhead and latency depending of the number of hops. Anyway "transparent remoting" isn't really transparent and will never be, so in practice Kontraktor's approach has many advantages. 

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