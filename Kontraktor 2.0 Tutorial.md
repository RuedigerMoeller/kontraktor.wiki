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
        System.out.println("processing method in thread '"+Thread.currentThread().getName()+"'");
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
Hello me
I might be faster
processing method in thread 'HelloContraktor'
thread 'Main': Hello me again, from callback
```

Note that the `receive()` method of the `HelloKontraktor` actor is called from the thread associated with it, while the calling actor (`Main`) receives the callback in its own thread. So processing inside an actor stays single threaded even when receiving callbacks.

This is because **Kontraktor scans the arguments** of a public method for `Callback` types. Instead of directly invoking the callback method, it puts an event onto 'Main' mailbox which the is consumed + executed by the thread associated with 'Main'.

***Pitfall 1***

Kontraktor scans arguments only, not the whole object graph of an argument. So this will fail
```java
    public void $callMeBackWRONG( String whom, MyArgClass myarg ) {
        System.out.println("processing method in thread '"+Thread.currentThread().getName()+"'");
        // now my execution thread will process the code of another actor. Multithreading by accident !
        myarg.getCallback().receive("Hello "+whom+", from callback", null );
    }

    static class MyArgClass {
        Callback cb;

        MyArgClass(Callback cb) {
            this.cb = cb;
        }

        public Callback getCallback() {
            return cb;
        }
    }
```

if the `$callMeBack` method would be changed this way, output would be:
```
Hello me
I might be faster
processing method in thread 'HelloContraktor'
thread 'HelloKontraktor': Hello me again, from callback
```

so if private actor state would get modified in the method, hidden concurrent access would happen. A useful method to detect this is the `checkThread()` method, which throws an exception once a second thread enters it. Ofc one cannot use `checkThread()` if advanced scheduling patterns such as `ElasticScheduler` are used (Dispatcher thread might change by the time then). 

***Pitfall 2***

The argument holding the Callback must be typed as 'Callback' so `$callMeBackWRONG( String whom, Object myarg )` would not work.

> Kontraktor provides a way to do actor-based concurrency without requiring boilerplate code, however there are limits (performance reasons, instrumentation limits). So stick to built in `Callback` class as described to avoid trouble.

Its possible to us other interfaces for actor callbacks using `inThread()` method or `@InThread` annotations, however this is skipped here to keeps things simple.

#### Futures

Futures represent a somewhat similar concept like Callbacks, however they allow for more elegant and concise solutions. Basically a Future is a Callback, which is not created by the caller but the callee. While a callback can receive a stream of results, a Future can receive a single result only.

***Access actor state asynchronously***

```java
import org.nustaq.kontraktor.Actor;
import org.nustaq.kontraktor.Actors;
import org.nustaq.kontraktor.Future;
import org.nustaq.kontraktor.Promise;

public class WelcomeToTheFuture extends Actor<WelcomeToTheFuture> {

    String internalState = "internal State";

    public Future<String> $getInternalState() {
        return new Promise(internalState); // fulfilled promise
    }

    public static class FutureMain extends Actor<FutureMain> {

        public void $main() {

            WelcomeToTheFuture welcome = Actors.AsActor(WelcomeToTheFuture.class);

            // get internal state asynchronously
            welcome.$getInternalState().then( (result, err) -> System.out.println(result) );
        }
    }

    public static void main(String arg[]) {((FutureMain) Actors.AsActor(FutureMain.class)).$main();}
}
```

Instead of passing a Callback as an argument, one passes the 'callback' closure to the 'then' or 'map' method of the future.

This can also be chained, e.g. one can chain `then(.).then(.).map(.)` to achieve ordered processing in an asynchronous fashion without blocking execution threads. The closure is invoked once the Future is fulfilled. 

From the view of the callee, a Promise is returned. `ǹew Promise(result)` is an immediately fulfilled promise, however its also possible to return an unfilfilled `Promise p = new Promise();[..]; return p;`, which is later 
fulfilled by calling `.receive(result, error)`.

Example:
```java
// get internal state asynchronously
welcome.$getInternalState().then( (result, err) -> System.out.println(result) );

welcome.$getInternalState()
   .map((result, err) -> {
       System.out.println("Map 0:"+result);
       return new Promise<>("Call returned:" + result);
   })
   .map( (result, err ) -> {
       System.out.println("Map 1:"+result);
       return new Promise<>(result.length());
   })
   .then( (result, error) -> System.out.println("then 0 received:"+result+".some other processing") )
   .then( (result, error) -> System.out.println("then 1 received:"+result+" finished") );
```
yields:
```
internal State
Map 0:internal State
Map 1:Call returned:internal State
then 0 received:28.some other processing
then 1 received:28 finished
```

Note that `map()` transforms the result while `then()` simply return the result originally received.
As always: All callback closures get executed in the calling actors thread automatically.

Futures allow for higher order functionality to organize paralellism and concurrency.

e.g. adding the following to the sample above:
```java
public Future $delayMe() {
    Promise unfulfilled = new Promise();
    delayed(1000, () -> unfulfilled.receive("done",null)); // built in utility
    return unfulfilled;
}

public static class FutureMain extends Actor<FutureMain> {

    public void $main() {

        WelcomeToTheFuture welcome = Actors.AsActor(WelcomeToTheFuture.class);
        // get internal state asynchronously
        welcome.$getInternalState().then( (result, err) -> System.out.println(result) );

        welcome.$delayMe().then( (r,e) -> System.out.println("delay finished") );
```
yields:
```
internal State
Map 0:internal State
Map 1:Call returned:internal State
then 0 received:28.some other processing
then 1 received:28 finished
delay finished
```

The $delay method returns an unfulfilled future which is later on triggered. Typical application of this occurs if a long running request to an external system is done (e.g. get some URL content).

Note pure future triggering [no result, just trigger future] like `delayed(1000, () -> unfulfilled.receive("done",null));` can be shortened to `delayed(1000, () -> unfulfilled.signal());`

***Parallelism by custom scheduling***

In an actor application, parallelism/concurrency is not solved using blocking mutexes and locks, instead kind of application defined "scheduling" of closures is used.

**Example:**
A class which repeats an action X times with an interval of Y millis.

```java
public class Repeater extends Actor<Repeater> {

    public Future $repeat(String tag, long millis, int count ) {
        Promise p = new Promise(); // unfulfilled
        // dummy implementation of some code:
        System.out.println("doing stuff "+tag+" "+count);
        if ( count > 0 ) {
            delayed( millis, () -> $repeat(tag, millis, count-1).then( (r,e) -> p.signal()) );
        } else {
            p.signal();
        }
        return p;
    }

    public static class RepeaterMain extends Actor<RepeaterMain> {

        public void $main() {
            Repeater rep = Actors.AsActor(Repeater.class);

            rep.$repeat("Task A", 1000, 5 ).then( (r,e) -> System.out.println("Task A finished"));
            rep.$repeat("Task B", 1500, 3 ).then( (r,e) -> System.out.println("Task B finished"));
            rep.$repeat("Task C", 500, 7 ).then( (r,e) -> System.out.println("Task C finished"));
        }

    }

    public static void main(String arg[]) {((RepeaterMain) Actors.AsActor(RepeaterMain.class)).$main();}
}
```
yields:
```
doing stuff Task A 5
doing stuff Task B 3
doing stuff Task C 7
doing stuff Task C 6
doing stuff Task A 4
doing stuff Task C 5
doing stuff Task B 2
doing stuff Task C 4
doing stuff Task A 3
doing stuff Task C 3
doing stuff Task C 2
doing stuff Task B 1
doing stuff Task A 2
doing stuff Task C 1
doing stuff Task C 0
Task C finished
doing stuff Task A 1
doing stuff Task B 0
Task B finished
doing stuff Task A 0
Task A finished
```
(Note: Still only one thread is used)

**Example:**
A class which schedules a flow of events according to a given priority.

```java
public class PriorityScheduler extends Actor<PriorityScheduler> {

    public static final int MAXPRIO = 100;
    LinkedList queues[] = new LinkedList[MAXPRIO+1];

    public Future schedule( int priority ) {
        Promise promise = new Promise();
        if ( queues[priority] == null ) {
            queues[priority] = new LinkedList();
        }
        queues[priority].add(promise);
        self().$run();
        return promise;
    }

    public void $run() {
        for (int i = 0; i < queues.length; i++) {
            LinkedList<Promise> queue = queues[i];
            queue.forEach( (promise) -> promise.signal() );
            queue.clear();
        }
    }

}
```

usage is then `prioScheduler.$schedule( prio ).then( (r,e) -> doStuff() )`. This means the scheduler does not actually execute the action, it just triggers futures in the correct order. Ofc this will only have effect if events come in at a high rate.

####using POSMs (Plain Old Synchronous Methods)

Typically the public methods of an actor make up the asynchronous interface of your actor. Inside your actor you can define non-public methods which work like normal synchronous java methods and are not restricted in any way. Ofc you might use ordinary classes to implement your application logic. Use actors to separate logical single threaded units or service interfaces.

> The most common beginners error is to replace classes by actors. Use actors to define a course grained service structure of your application. A typical application might have 2-5 actor classes.



If an actor calls methods on `this` they are executed synchronously. An actor might use `self()` to execute its own method asynchronously.

```java
    public static class Main extends Actor<Main> {
        public void $main() {
            init(); // sync

            HelloKontraktor actor = setupHelloActor(); // sync

            actor.$sayMalHello("me"); // async (foreign actor)
            actor.$callMeBack( "me again", (result, error) ->
                System.out.println("thread '"+Thread.currentThread().getName()+"': "+result)
            );
            System.out.println("I might be faster");

            $asyncMethod();      // synchronous call to own async actor method
            this.$asyncMethod(); // synchronous call to own async actor method
            self().$asyncMethod(); // ASYNC call on my own actor method
        }

        public void $asyncMethod() {
        }

        private HelloKontraktor setupHelloActor() {
            HelloKontraktor actor = AsActor(HelloKontraktor.class);
            actor.$init();
            return actor;
        }

        protected void init() {
            Thread.currentThread().setName("Main");
        }
    }
```

example to illustrate difference
```java
public class MyActor ... {
    private void asyncTest() {
        self().$asyncMethod(1);
        self().$asyncMethod(2);
        $asyncMethod(3);
    }

    public void $asyncMethod(int num) {
        System.out.println("NUM:"+num);
    }
}
```
yields:
```
NUM:3
NUM:1
NUM:2
```

***'Waiting' for several tasks to complete using yield()***

This also shows how the Hoarde class can be used to speed up computation by using concurrent execution. Each YieldEcample Actor is executed in a separate thread.

```java
public class YieldExample extends Actor<YieldExample> {

    public Future<Long> heavyComputing( int sumUp ) {
        long sum = 0;
        for ( int i = 0; i < sumUp; i++) {
            sum += i;
        }
        return new Promise<>(sum);
    }

    public static class YieldMain extends Actor<YieldMain> {

        public void $main() {
            Hoarde<YieldExample> hoarde = new Hoarde<YieldExample>(4, YieldExample.class);

            Future[] futures = hoarde.map((yieldExample, index) -> yieldExample.heavyComputing(10000*(index+1)));

            yield(futures).then( (fulfilledFutures , error ) -> {
                for (int i = 0; i < fulfilledFutures.length; i++) {
                    Future fulfilledFuture = fulfilledFutures[i];
                    System.out.println("result:" + fulfilledFuture.getResult() );
                }
                self().$stop(); // stop main only after haveing receiced the result
            });

            hoarde.each( (example)-> example.$stop() );
        }
    }

    public static void main(String arg[]) { ((YieldMain) Actors.AsActor(YieldMain.class)).$main();}
}
```

see also solution for [Dining Philosophers] (https://github.com/RuedigerMoeller/kontraktor/blob/trunk/src/examples/java/org/nustaq/kontraktor/examples/Dining.java) and  [Computing Pi](https://github.com/RuedigerMoeller/examples/blob/master/executors/src/main/java/KontrActorPi.java)

***$sync()***

Using the `$sync().then( .. )` utility method one can ensure, that a receiving actor has processed all prior messages before executing the closure given in the `then()` method.

#### Ordering

asynchronous calls sent to the mailbox of an actor are executed FIFO. Callbacks received by an actor are put to a separate 'mailbox' ("Callback Queue") which is processed with higher priority than the mailbox.
Reason is reduction of queue sizes when using more complex actor programs. Additionally this reduces the latency observed from a sending actor.

#### Internal representation

When `Actors.AsActor``is called, the following happens
* a subclass .._ActorProxy of the actor class is generated
* the subclass overrides all public methods with code to put a message onto the mailbox, arguments of public methods are scanned for callback's and futures in order to inject thread juggling code (remember if one actor calls back another, the initiator calls inside his thread, the receiver receives the callback in receiver's thread)
* if a method violates Kontraktor's restrictions, a Runtime Exception is thrown along some explanation about the cause of violation.
* non public methods of the actor proxy subclass are overridden with code throwing an exception "only public methods allowed .. "
* An instance of the Actor class is created (using .newInstance(), require empty constructor), an instance of the generated subclass (_ActorProxy) is created and the 'real instance' is written to the proxy's __target field.

The reason for the trickery is to be able to refer to an Actor proxy like the "real" actor class. This keeps  **type safety, possibility to inherit actors, refactorability, searchability**, IDE code completion without the need for boilerplating and handcrafted dispatch.

Using Java's Proxy Class would require to define an interface along each actor class, as message objects are created implicitely from the arguments of a method, no "Message Classes" have to be defined (as e.g. Akka requires). 
There is no need to do dispatching of messages, as each message (=queued method call) is directly is routed to its target method.

***Proxy state vs Actor state***

The ActorProxy also inherits all fields of the Actor class, these fields are unused ofc which can lead to some suprises when looking into the debugger or trying to use actor references (=the generated actor proxy) as a key in a hashmap (as equals will access the unitialized state).

See a debugger screenshot. Note that the value of field 'sampleState' is available only in the 'real' Actor instance pointed by `__target`.
![](https://raw.githubusercontent.com/RuedigerMoeller/images/master/actordebug.png)

There are tweaks to allow synchronous access to inner actor state (e.g. to enable equals, hashing, toString). However this leads to multithreaded access to inner actor state and should be used on immutable fields or at least only read volatile declared fields (see `@CallersideMethod`). Note transparent distributability (TCP, Http, WebSockets) gets lost once those tweaks are used.

####Actors and threads. Scheduling

####Deadlocks and Queue Sizes