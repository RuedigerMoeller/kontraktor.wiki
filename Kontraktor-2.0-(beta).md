## Short introduction to Actors

An actor (in Kontraktor) is similar to a class, except

* a method call (== message) delivers results asynchronous
* all methods (=messages) of an actor are executed single threaded (no parallelism)

### Why Actor's

* Actors provide an easier way to deal with concurrency compared to conventional multithreading/locking. Especially once a system grows, lock-based multithreaded software gets out of control quickly (race conditions, deadlocks, starvation due to lock contention)
* actor based applications can be distributed with ease. Design for distributability. Decide at deployment time.

### General attitude/mission statement

Performance and productivity are diametral targets frequently. Kontraktor aims for high convenience and abstraction while implementing the foundation with a strong focus on performance. 

* High level of abstraction over performance, but
* highly optmized foundation (encoding/decoding/remoting/logging). The deeper down the softwarestack, the more important efficient implementation is. 
* fanatic DRY. A class or Actor defined in a source file already provides all necessary information regarding structure of data and call interface. There is no need for additional information/message definitions or schema's. Encoding for persistence or remoting should be invisible at application level.

you'll see some applications get trivial once handcrafted multithreading, bit+byte fiddling + interfacing boilerplate is removed.

## Getting started

### project setup

just add the kontraktor 2.x POM to your maven dependencies. A downloadable package will be provided once I am out of beta ..

e.g. sample pom (ofc set your name in there)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>
    <groupId>de.ruedigermoeller</groupId>
    <artifactId>kontraktor-basics-tutorial</artifactId>
    <version>1.0</version>

    <dependencies>
        <dependency>
          <groupId>de.ruedigermoeller</groupId>
          <artifactId>kontraktor</artifactId>
          <version>2.0-beta-1</version>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

### Hello Kontraktor

Now let's create a first actor.

```java
package org.nustaq.konktraktor.tutorial.basics;
import org.nustaq.kontraktor.Actor;
import org.nustaq.kontraktor.Actors;

/**
 * Created by ruedi on 09.10.14.
 */
public class HelloKontraktor extends Actor<HelloKontraktor> {

    public void $sayMalHello(String toWhom) {
        System.out.println("Hello "+toWhom);
    }

    public static void main(String arg[]) {
        HelloKontraktor actor = Actors.AsActor(HelloKontraktor.class);
        actor.$sayMalHello("me");
        System.out.println("I am probably faster");
    }

}
```

Looks like a normal class. However if you run it, you'll see
```
I am probably faster
Hello me
```

This is because:
`Actors.AsActor(HelloKontraktor.class);` trnasforms the given class into an Actor (by generating a wrapper and returning it). All public methods of an Actor get called **asynchronous**. So when you call `$sayMalHello()` the following happens:

* the method is called on the generated wrapper object of the actor instance. 
* the wrapper creates an event object from the arguments of the call
* the event object is put onto the actor's queue ("**mailbox**").
* the execution or **DispatcherThread** associated with the actor reads the event from the mailbox and calls it on the "real" actor class instance.

This way, all execution inside an actor is kept single threaded. Its true, wrapper generation magic adds hidden complexity, however if you have seen other actor libraries, you'll agree easily this avoids a lot of boilerplate coding, so its worth the trade. Only the reference of the (hidden) generated wrapper is handed out to the outer world of an actor, so its impossible to invoke public methods from an outside thread.

As the main thread executing the main method reaches the `System.out.println("I am probably faster");` faster than  the enqueing + dequeueing of the event from the actor's mailbox is happening, you see "*I am probably faster*" before the "*Hello*" message once you run the program. 

Because of the asynchronous nature of an actors public methods, these messages are **not allowed to return values** (will result in Runtime error when tried). The only return value allowed are Futures (see below).

####adding a Callback to receive a result

In order to show the mechanics of using a callback to return a result to the sender, I'll add a `Main` actor class. So we now have 2 actors, each with a dedicated execution thread (more on Threads and Schedulers later).

```java
import org.nustaq.kontraktor.Actor;
import org.nustaq.kontraktor.Callback;
import static org.nustaq.kontraktor.Actors.*;

public class HelloKontraktor extends Actor<HelloKontraktor> {

    public void $init() {
        Thread.currentThread().setName("HelloContraktor");
    }

    public void $sayMalHello(String toWhom) {
        System.out.println("Hello "+toWhom);
    }

    public void $callMeBack( String whom, Callback<String> cb ) {
        System.out.println("received callback in thread '"+Thread.currentThread().getName()+"'");
        cb.receive("Hello "+whom+", from callback", null );
    }

    public static class Main extends Actor<Main> {

        public void $main() {
            Thread.currentThread().setName("Main");

            HelloKontraktor actor = AsActor(HelloKontraktor.class);
            actor.$init();

            actor.$sayMalHello("me");
            actor.$callMeBack( "me again", (result, error) ->
                System.out.println("thread '"+Thread.currentThread().getName()+"': "+result)
            );
            System.out.println("I might be faster");

        }
    }

    public static void main(String arg[]) {
        ((Main) AsActor(Main.class)).$main();
    }
}
```

Running this yields:
```
```

### messages vs methods

```java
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

### constraints
### Callbacks, Futures and Promises, Spore's

**Callbacks** are a common pattern of asynchronous communication/message passing. The built in Callback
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

**Note:** The built-in `Callback` class is recognized and transformed by Kontraktor (args of a message are scanned) in case of remoting, automatic Callback ID registration/deregistration is done. 
So defining your own Callback interfaces will not work or will work with limitations only (see `@InThread`).

A `Future` is like a callback created on receiver side. Futures enable some elegant programming patterns, though on first sight, it requires some time to get used to them.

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
* Once the message is taken+processed from the mailbox from the receiving actor, the result of the "Promise" is automatically forwarded to the `Future` object held by the sender and the "then" method of the future is triggered, so the sender can process the result (in its own processing thread ofc).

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
the unfulfilled promise in this example is fulfilled once the (also returning a future) internet crawling
message has been processed successful. Ofc the internet crawling could be done by a completely different actor running on another machine.

**yield**

**streaming**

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

**Remoting Constraint** A spore must not access fields of its enclosing class as the hidden `this$0` reference is automatically cleared during serialization. This is not a real constraint, you can capture any state from the outer class as shown above in the initializer block of the `Spore` which is executed on caller side.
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