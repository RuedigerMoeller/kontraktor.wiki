#kontraktor documentation

##Introduction

Kontraktor aims to provide a light weight, high performance and non-invasive implementation of the actor pattern. Kontraktor does not take over your application, nor do I advise you to convert all  classes to actors. Kontraktor can be used in mixed threading model applications in a non-dogmatic fashion, allowing for stepwise transition & cleanup of messy or out-of-control multi threaded applications.

For Kontraktor, an actor should be weighted similar to a thread or kind of an application-embedded independent process. So don't go overboard with the number of actors, a well designed application typically has 3-10 independent actors. 
An exception to this are designs (e.g. gaming servers) where one uses actors to simulate a lot of independent interacting entities, in these cases one might schedule many actors on a single thread.

Kontrakor has an explicit model to assign actors to threads, there is no automatic scheduling. The programmer may choose to assign a dedicated thread to an actor or assign multiple actors to a single thread.

Classes+Objects still make up data structures, business entities and processing logic. Actors then model the threading architecture and work flow of your application. By binding data structures to an executing thread we get:

* mostly or completely single threaded logic 
* no or rare need to synchonize on shared structures
* maintainable applications, as its typically clear which thread executes a given piece of code and which thread accesses a given piece of data.
* good scalability and performance are the byproduct of the properties above. Of course there are problem domains where specialized structures such as Disruptor, ForkJoin, ThreadPools may execute a given task better. However from my testing & experience a clean actor design typically will not be behind that much compared to a "tailored" solution. Well, of course its easy to mess up :-)

From an academical point of view kontraktors actor model is not a pure actor model as it provides stronger guarantees regarding message ordering, there are no 'Futures' and overall a kontraktor-actor can be seen as replacement/sepcialization of a thread. Actually it shares many properties with CSP.

##Kontraktor's actor model

An actor in kontraktor defines its set of messages by `public void` methods. Calls done on the actor get enqueued on the 'mailbox' (workqueue) of an actor and are executed in the thread the actor is assigned to (`DispatcherThread`).
 
Kontraktor uses a high performance bounded (currently statically sized) queue implementation from the Jaq-in-A-Box project. 

<div align="center"><img align="middle" src="https://github.com/RuedigerMoeller/kontraktor/raw/master/doc/img/actor.png" alt="kontraktor aktor"/></div>
 
In order to avoid common misbehaviour and reduce queue size requirements, an actor has a second queue for callbacks coming in from different actors/threads ('callback queue'). Messages in the callback queue have priority. Reason is a frequent deadlock / unnecessary queue growth pattern:

```java
public static class MyActor extends Actor {
    int count = 0;
    public void getResult( Callback<Integer> cb ) {
        cb.receiveResult(count++,null); // enqueues message to callback queue of callee
    }
}

public static class MyOtherActor extends Actor {

    MyActor service;
    [...]

    public void doStuff() {
        service.getResult( 
            (result,error) -> {
                // this gets executed in this MyOtherActor's thread, *not*
                // in MyActor's one.
            }
        );
    }
}

...
// from somewhere outside
MyOtherActor act = AsActor(MyOtherActor.class);
for ( many times ) {
   act.doStuff(); // enqueues message to workqueue of act
}
```

Its a simple example where `MyOtherActor` retrieves the result of a message (=method) from `MyActor` using a callback scheme. The callback method `resultReceived()` is not executed directly in the thread of `MyActor` but behind the scenes kontraktor puts the callback as a new message onto the caller's (=`MyOtherActor`) mailbox to keep actors single threaded.

Without a dedicated callback queue, the bottom loop would fill up MyOtherActors queue. The callback messages created when 'sending' `getResult()` to MyActor would enqueue in the queue of `MyOtherActor` *behind* the `doStuff()` messages. With a single queue, the loop at the bottom might fill MyActors bounded queue completely, so it can't accept any callback messages in turn leading to a deadlock. The dual queue approach is an implementation trickery to avoid/reduce cyclic actor communication issues.
By adding the second prioritized queue to an actor, callback responses are processed 'earlier' resulting in a lower max queue size. 

Guarantees/Properties of a 'kontrActor':

* callback code always runs in sender's (=caller's) thread.
* messages are received by the actor in the order they have been sent to the actor
* if a message can't be sent, its an error
* messages should be immutable to avoid hidden sharing of state. For kontraktor this means arguments passed to an actor call must be immutable.
* kontraktor does no hidden copying of message data. Parameters of a message-method are passed by reference same as with ordinary method calls.
* code of an callback runs 'later'.
* there is no concept of 'blocking' or waiting (like `Future.get()`). Blocking inside an actor's implementation is an error. There are special utilities (`Actor.Exec()`) to support calls to traditional synchronous blocking API.


## How actors are scheduled

In contradiction to the image above, 'work queue' and 'callback queue' are not kept per actor instance. Instead a *`DispatcherThread`* owns those 2 queues. A `DispatcherThread` can run an arbitrary number of actors all sharing the thread and the queues. Frequently you might want to use one thread per actor.

<div align="center"><img align="middle" src="https://github.com/RuedigerMoeller/kontraktor/raw/master/doc/img/Reality.png" alt="kontraktor aktor dispatcher thread"/></div>

## Setting up an Actor

I choose the implementation of an asynchronous logger as an example.

```java
public class AsyncLogger extends Actor {

    Logger logger;

    public void init(String filename) {
        logger = Logger.getGlobal();
        logger.setLevel(Level.INFO);
        try {
            logger.addHandler( new FileHandler(filename) );
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    public void infoTim(long time, String s) {
        logCount++;
        logger.info(new Date(time) + " " + s);
    }

    public void warnTim(long time, String s) {
        logCount++;
        logger.warning(new Date(time)+" " + s);
    }

    public void severeTim(long time, String s) {
        logCount++;
        logger.severe(new Date(time) + " " + s);
    }

```

* all actors have to extend `Actor`
* actors cannot have constructors. Instead initialization is done using a init method. Reason is, the init() method gets dispatched as a message to the actor, so run's in the actor's dispatcher thread.
* overloading is *not* supported. This means each method has to have a unique name.

Using `SpawnActor()` one can create an actor. 'Spawn' always implies creating a new `DispatcherThread` scheduling the newly created actor.

```java
        AsyncLogger logger = Actors.SpawnActor(AsyncLogger.class);
        // message executed in the actors thread
        logger.init("./log/log.txt"); 
        // message executed in the actors thread
        logger.infoTim( System.currentTimeMillis(), "Hello" );
        [..]
        logger.stop();
```

Note that the `init()` method already is a message put onto the new actor's queue.

### SpawnActor vs AsActor

Actors can be created:
* from inside another actor
* from 'outside' the actor system (e.g. in `main(String arg[])` thread)

If created from outside the actor system, `AsActor()` and `SpawnActor()` behave identical.
If created from inside an actor, `AsActor()` schedules the newly created actor on the DispatchingThread of the current actor (no thread created) whereas `SpawnActor` always creates a new DispatchingThread for the newly created actor.
Note there are also ways to explicitely pass the DispatchingThread an Actor is run off to theses methods. The DispatchingThread of an actor can be obtained from an actor using `getDispatcher()`.

Example:
```java
public class HttpActorServer extends Actor {

    AsyncLogger logger;
    RequestProcessor processor;
    ServerSocketChannel socket;
    Selector selector;
    SelectionKey serverkey;
    ByteBuffer buffer = ByteBuffer.allocate(1024*1024);

    public void init(int port) {
        // use my thread:
        logger = Actors.AsActor(AsyncLogger.class);
        logger.init();

        // use a separate thread
        processor = Actors.SpawnActor(RequestProcessor.class);
```
Note that Actors need explicit termination if you they should get stopped. If An Actor spawns sub-actors, it should also terminate those e.g.:

```java
    public void stop() {
        super.stop();
        processor.stop();
        logger.stop();
    }
```

### this and self()

While the standard java 'this' references directly to the actor implementation, the `self()` call
refers to the queue backed proxy object of an actor. 
In order to avoid casts, just add a correctly typed getter to your actor:

```java
public class HttpActorServer extends Actor {
    [...]
    @Override protected HttpActorServer self() {
        return super.self();
    }
    [...]
}
```

example for `self()` vs this
```java
    public void someActorMethod(int x) {
        if ( x == 0 )
            return;
        else if ( x < 100 ) {
            computeSomething(x); // normal direct method call
        } else {
            self().someActorMethod(100);   // enqueue message to this instance
            self().someActorMethod(x-100); // enqueue message to this instance
        }
    }
```

usage of `self()` to have kind of a main loop():
```java
    public void mainLoop() {
        [..stuff, e.g. poll network adaptor..]
        // free CPU in case nothing to do
        // note you'd probably use some kind of exponential backoff 
        // using an idleCounter
        if ( noStuffHappened ) {
            LockSupport.parkNanos(1000*500); 
        }
        if ( ! terminated ) {
            self().mainLoop();
            //calling without self() would brake system as the queue gets not polled anymore
        }
    }
```




### Callerside Methods

When logging asynchronously one actually wants to use the timestamp at caller side, therefore it needs to
be provided with each call to our synchronous logger.
To ease this, there is the possibility to execute methods in the callers threads using the @CallerSideMethod annotation. **Callerside methods have no access to the state of the actor, they only may call other methods of an actor**. This is enforced by the runtime as a callerside method is invoked on the wrapping 'proxy' object of an actor, holding no state.

```java
    @CallerSideMethod public void info(String s) {
        // logCount variable will be 0 always here as this method is executed in the proxy,
        // not the actual actor
        infoTim(System.currentTimeMillis(), s);
    }

    @CallerSideMethod public void warn(String s) {
        warnTim(System.currentTimeMillis(), s);
    }

    @CallerSideMethod public void severe(String s) {
        severeTim(System.currentTimeMillis(), s);
    }
```

Invoking ´logger.info("Hello");` will do the following:

* invoke the `info()` method on the actor proxy in the current thread.
* inside the `info()` method a call to 'infoTim()' is done. This is a regular actor method, so a message is enqueued to the actor's mailbox and processed in the actor's dispatcherthread later on.

CallerSideMethods are rarely used, however they come in handy if you need them (e.g. do sanity checks int the sender's thread).


## Callbacks

Kontraktor requires a non-blocking style of operation. However it must be possible to retrieve 
results or value from an actor. Kontraktor uses callbacks for that.
There are two kinds of callbacks:

* built in high performance `Callback` class
* wrap arbitrary callback interfaces using `Actor.InThread()` or `@InThread` annotation (slightly more expensive than the hardwired variant).

### Callback

```java
public static class Sample extends Actor {
    int count = 13;
    public void getResult( Callback<Integer> cb ) {
        cb.receiveResult(count,null);
    }
}
```

on the caller (sender) side:

```java
Sample bs = SpawnActor(Sample.class);
bs.getResult( new Callback<Integer>() {
        @Override
        public void receiveResult(Integer result, Object error) {
            int res = result.intValue();
            [...]
        }
    });
```

The callback is executed in the thread of the caller/sender. Behind the scenes a wrapper is created. Once the receiver calls `receiveResult()` on the callback, a new message is created and put onto the (callback) queue of the sender.

If the sending code is **not part** of an actor (non-actor world), the callback is done in the thread of the receiver, so you get the usual implicit callback-induced multithreading many java applications suffer from in this case. 

Unfortunately Callback has to be an abstract class (performance issues with interfaces). Therefore
one can't use JDK8 Lambda's directly. I added a LambdaCB wrapper class, so you can use:

```java
Sample bs = SpawnActor(Sample.class);
bs.getResult( new LambdaCB<Integer>( (result,error) -> {
        int res = result.intValue();
        [...]
    }));
```

if this still completely annoys you, create a @CallersideMethod, and wrap the LambdaCB.CB before actually enqueuing the call.

```java
public static class Sample extends Actor {
    [...]
    @CallersideMethod public void getLdaResult( LambdaCB.CB<Integer> cb ) {
        getResult( new LambdaCB(lambda) );
    }
}
...
sample.getLdaResult( (result) -> { .. } );
```

### Using arbitrary callback interfaces

Using the @InThread parameter annotation one can tell kontraktor to manage transfer of a
call back call to the senders thread.

```java
public static interface SomeCallbackHandler {
    public void callbackReceived( Object result );
}

public static class Sample extends Actor {
    int count = 13;
    public void getResult( @InThread SomeCallbackHandler cb ) {
        cb.callbackReceived(count);
    }
}

```java
[code in a sending actor]
Sample bs = SpawnActor(Sample.class);
bs.getResult( (result) -> {
        int res = result.intValue(); // runs in my thread
        [...]
    });
```

**Warning:** if @InThread is ommited, the callback will be run unqeued directly in SampleActor's thread, so your actor code becomes multithreaded.

Alternatively you may also use `Actor.InThread()` on caller side to achieve the same without using the
annotation.
```java
public static class Sample extends Actor {
    int count = 13;
    public void getResult( SomeCallbackHandler cb ) { // no annotation !
        cb.callbackReceived(count);
    }
}

```java
[code in a sending actor]
Sample bs = SpawnActor(Sample.class);
bs.getResult( Actors.InThread( (result) -> {
        int res = result.intValue(); // runs in my thread
        [...]
    }));
```

*Note:* if you both annotate and use Actors.InThread(), the result will be enqeued twice to the sender's queue.

*Note:* Using Actors.InThread() one can keep actors single threaded even when calling non-actor asynchronous APIs.

```java
[code inside actor]
SomeAsyncNonActorService badService ...;
badService.query( Actors.InThread( (result) -> {
        // runs in my thread
        [processing]
    }));
```
Note that this does not work with synchronous services (e.g. a blocking WebService call). Actor code is not allowed to block as this quickly will mess up your application (see mext chaper on that).

## Invoking blocking operations

```java   
public static class TestBlockingAPI extends Actor {
    public void get( final String url, final Callback<String> content ) {
        final Thread myThread = getDispatcher();
        Actors.Execute(
                new Callable<String>() {
                    @Override
                    public String call() throws Exception {
                        // here goes the synchronous blocking code
                        // get string of an url from the web
                        return new Scanner( 
                            new URL(url).openStream(), "UTF-8" )
                                .useDelimiter("\\A")
                                .next();
                    }
                },
                new Callback<String>() {
                    @Override
                    public void receiveResult(String result, Object error) {
                        // processing this is in actor thread
                        System.out.println("content:"+result);
                    }
            });
    }
}
```

same using lambdas (I really like them)
```java   
public static class TestBlockingAPI extends Actor {
    public void get( final String url, final Callback<String> content ) {
        final Thread myThread = getDispatcher();
        Actors.Execute( 
                () -> {
                    // here goes the synchronous blocking code inside a threadpools thread
                    // get string of an url from the web
                    return new Scanner( 
                        new URL(url).openStream(), "UTF-8" )
                            .useDelimiter("\\A")
                            .next();
                },
                new LambdaCB<String>( (result, error) -> {
                    // processing this is in actor thread
                    System.out.println("content:"+result);
                })
            );
    }
}
```

## Queue size + Lock Backoff

By default the mailbox is limited to the size of DispatcherThread.DEFAULT_QUEUE_SIZE. The default size can
be modified using Actors.setDefaultQueueSize(). Additionally one may specify different queue sizes when creating an actor.

Kontraktor uses spinlocks for efficiency reasons. The backdraw of spin locks is Idle CPU consumption. By default a strategy is employed which degrades stepwise from busyspin => yield => park => sleep in order to free CPU consumption. The backdraw of this is increased latency in sudden burst scenarios.

The Backoffstrategy can be set on the DispatcherThread object obtained by actor.getDispatcher();. In order to lower idle CPU consumption decrease the number of busy spins and yield cycles.

## Golden rules

* Never ever block inside an actor method. This includes calls to blocking systems as well as long running loops. Try to give back control as fast as possible, so the next message or callback can be processed. Consider splitting large jobs/iterations into several smaller invocations on self(). Use Actors.Execute in order to isolate blocking code.
* Don't mess up with callbacks and get a second thread into an actor's code. Stay single threaded inside an actor
* Don't modify data objects passed to an actor method (not in sender not in receiver). This way you silently introduce shared data. Copy if you cannot avoid it.
* If you cannot avoid shared global data, use lock free structures for them. Treat any external data accessed from within an actor as 'shared'. Apply concurrency control for those data structures.
* Avoid cyclic direct actor calls e.g. actor A messages actor B, inside B's message handler message actor A. Use callbacks instead
* If passing an actor references, pass "self()" not "this"