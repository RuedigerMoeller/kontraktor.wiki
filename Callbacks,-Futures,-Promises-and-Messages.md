Note: I am aware stuff below is hardly understandable. Working towards a more clear and structured documentation with 2.0, which also adds transparent remoting.

#### If you are already familar with callbacks and futures:

In kontraktor, error and result of a callback are delivered in one single method `resultReceived`. A Future is an interface extending callback. A Promise is the implementation of a Future. A Future can receive only one result once (by calling `resultReceived on the implementing Promise`). In contradiction to other libraries only one listener(=callback or other future) is allowed per future, however its possible to chain futures using `then` to get same effect.
Futures/Promises are designed to be used from within Actors. They should work outside from normal multi threaded code, however in these cases the single thread guarantee cannot be given (callback/then will be executed in a different thread to caller thread). 

>in contradiction to java.concurrency.Future and other implementations, kontraktor's future has no thread-blocking wait-method.


###What is a Future ?

> Disclaimer: Keep your app simple. Frequently one or two Actor's will be sufficient. You rarely will need the (somewhat) mind-boggling future stuff outlined below. Create a second (Actor)thread only if you really  need a second core. 

Callbacks are a 'honest' and easy to understand methodology to pass results from an asynchronous actor-message-call back to the calling actor. 
However there are use cases, where things get messy if solved with callbacks. Therefore Futures/Promises have been introduced with Kontraktor 1.1.

To avoid mystic explanations ("a handle for a computational result avaiable in the future"), I'll try to explain it from a very technical perspective.

> In Kontraktor, `Future` is an interface and `Promise` is the implementation of that interface. 
> So they are kind of synonym.

think of the following actor method (or message):

```java
public void computeSomething( Callback resultReceiver ) {
   Double result = [..compute..];
   resultReceiver.receiveResult( result );
}
```
the caller then does something like:
```java
   actor.computeSomething( (result,error) -> System.out.print("result:"+result) );
```

But what if I want to execute three tasks sequentially before continuing ? I'd get awkward nested code, as the 2cnd call has to be done inside the callback handler of the first one and so on.

> With actor's its easy to write asynchronous calls, but it can be tricky to write sequential, ordered execution sequences.

Another hard-to-achieve task is to send a message to several other actors and continue processing (without blocking or waiting) once all messages have been replied:

```java
   actor1.computeSomething( (result,error) -> System.out.print("result:"+result) );
   actor2.computeSomething( (result,error) -> System.out.print("result:"+result) );
   actor3.computeSomething( (result,error) -> System.out.print("result:"+result) );

   // ? how to continue once all results are there ?
```

We can create a class implementing Callback and a new variable 'myResult' to save the result received when called back:
```java
   CountDownLatch latch = new CountDownLatch(3);
   MyCallback cb1 = (result,error) -> { 
         myResult = result; 
         latch.countDown(); 
   };
   MyCallback cb2 = (result,error) -> { 
         myResult = result; 
         latch.countDown(); 
   };
   MyCallback cb2 = (result,error) -> { 
         myResult = result; 
         latch.countDown(); 
   };
   actor1.computeSomething( cb1 );
   actor2.computeSomething( cb2 );
   actor3.computeSomething( cb3 );

   // TERRIBLY WRONG. NEVER BLOCK OR WAIT !!!!!!!!
   // TERRIBLY WRONG. NEVER BLOCK OR WAIT !!!!!!!!
   // TERRIBLY WRONG. NEVER BLOCK OR WAIT !!!!!!!!
   latch.await();
```
Pretty messy and **terribly wrong** (because: **"Never block"**). 
In order to avoid clutter and ease the caller side's code, we can use a `Promise`.
Using a `Promise`, we can move creation of the `Callback` from sender side to inside the `computeSomething()` method. `Promise` implements `Future` which is a subclass of `Callback`.

```java
// note Future is the interface, Promise the implementation
public Future<Double> computeSomething() {
   Double result = [..compute..];
   return new Promise( result );
}
```
Since `Future` inherits `Callback`, the caller can now write:
```java
   Future result = actor.computeSomething();
   result.then((result,error) -> System.out.print("result:"+result) );
```
or more elegant:
```java
   actor.computeSomething().then(
      (result,error) -> System.out.print("result:"+result) 
   );
```

We just moved the callback code outside the '(..)' of the method call, thereby reducing code nesting by one level.

We can take this a step further. Consider the computation involves calling another asynchronous method on another actor. We can return an 'unfulfilled' `Promise` immediately which is fulfilled later on (by calling `resultReceived` on the `Promise`).

```java
public Future<Double> computeSomething() {
   Promise promise = new Promise<Double>();
   yetAnotherActor.asyncCall().then( (r,e) -> promise.resultReceived(r,e) );
   // shorter: yetAnotherActor.asyncCall().then( promise );
   return promise;
}
```
so the caller will enter his "then" action once the two nested asynchronous calls have completed.

But back to the problem of waiting for several calls to complete. With Futures this is much easier to achieve.
Consider this actor which emulates having some computational work in its 'sleep' message handler.

```java
    // sample actor to simulate some random work
    public static class SleepActor extends Actor<SleepActor> {

        public Future<Long> sleep() {
            long millis = (long) (Math.random() * 1000);
            try {
                Thread.sleep(millis); // emulate some work
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
            return new Promise<>(millis);
        }

    }
```

> Side note: `class SleepActor extends Actor<SleepActor>` is a trick to enable correct typing of the `self()` method.


inside a calling actor:
```java
   // somewhere in init
   act = new SleepActor[4];
   for (int i = 0; i < act.length; i++) {
       act[i] = Actors.SpawnActor(SleepActor.class);
   }
   [...]

   yield( act[0].sleep(), act[1].sleep(), act[2].sleep(), act[3].sleep() ).then( 
       (res, err) -> {
           for (int i = 0; i < result.length; i++) {
               Future future = result[i];
               System.out.println("result "+i+" "+future.getResult());
           }
       });
```
the 'then' closure will be executed once all operations (which run in parallel) are completed.

> Side note: executing in order one after another:
```java
act[0].sleep()
  .then( (r,e) -> act[1].sleep() )
  .then( (r,e) -> act[2].sleep() )
...
```


#### `then` vs `map`

If `then` is chained like `future.then( (r,e) -> .. ).then( (r,e) -> ) )`, the result thrown into the handler of each `then` method is the result of the initial future. However often a pipeline-alike processing is wanted. So with `future.map( (r,e) -> return new Promise(r.toString); ).then(..)` the then clause will receive the result of the map closure.

#### Conclusion

Futures are much more convenient once you get used to them, however its easy to create mind-boggling code using futures. My advise is to start with plain Callback's, you'll find out yourself when you need futures.
By the time you'll probably use messages returning futures everywhere.

#### Performance

Pure Callbacks are preferable when you have very time critical code and there is not much work to do inside an actor's message. Because an actor's message implementation cannot know wether the caller needs a future, it always has to create the resulting Promise, even if it is not used later on.

###Messages

As public methods of an actor are always treated as messages, there is no natural way of obtaining a 'message Object'. However there is a solution:
```java
import static de.ruedigermoeller.kontraktor.Actors.*;
[...]
Message msg = msg($$(SleepActor.class).init("saved message"));
```
Technically $$() creates a proxy class which enqueues incoming method calls into a thread local array, which then is cleared using one of the `msg(), currentMsg(), seq(), currentSeq()` methods. Therefore its pointless to try to build up MessageSequences across a complete call chain.

> Only regular public messages (=methods in kontraktor) can be used this way. Messages or `@Callerside` or built in Actor methods cannot be obtained. There are only a few sanity checks, so take care.

This gets clearer if you want to obtain a message object for a 'void' method (somewhat ugly, but not 'workaroundable' [cannot pass void as parameter type to a method] ).
```java
[...]
$$(SleepActor.class).voidMethod("saved message");
Message msg = currentMsg();
```

> **`$$()`** is a static method of the `Actors` class, its favorable to `import static` the `Actors` class. Messages obtained with `$$()` have a `null`-target, so you have to provide a target actor later on like `message.send(actor)`

While `$$()` creates Message Objects with null target, there is the `$()` at the `Actor` class. With `$()` message object have the target of the actor instance the `$()` is called on.

#### Message Sequence

```java
[...]
MessageSequence sequence = 
  seq( workerA.$().doWork(..),
       workerB.$().doSomething(...),
       workerC.$().doDifferentWork(...),
  );
```
again if 'void' returning messages are involved you need:
```java
workerA.$().doWork(..);
workerB.$().doSomething(...);
workerC.$().doDifferentWork(...);
MessageSequence sequence = currentSequence();
```

`Messages` and `MessageSequence`'s can be sent, yielded, exec'ed (executed one after another) and manipulated.
I admit I have not yet discovered the potential of this feature, however in general having another level of abstraction can help to implement elegant concepts.

Example on how to init a hoarde of sub actors, after they signal completion, fullfil a `finished` `Promise`:
```java
final SleepActor workers[] = new SleepActor[4];
for (int i = 0; i < workers.length; i++) {
    workers[i] = SpawnActor(SleepActor.class);
}

msg( $$(SleepActor.class).init() ).yield( workers ).then( finished ); // yay !
```
