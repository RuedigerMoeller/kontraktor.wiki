Callbacks are the most honest and easiest to understand method on how to pass results from an asynchronous call back to the calling actor. However there are frequent use cases, where things get messy if solved with callbacks. Therefore Futures/Promises have been introduced with Kontraktor 1.1.

###What is a Future

To avoid metaphysics here ("a handle for a computational result avaiable in the future"), I'll try to explain it from a very technical perspective.
Note that in Kontraktor 'Future' is an interface and 'Promise' is the implementation of that interface. So they are kind of synonym.

think of the followoing actor method:

```java
public void computeSomething( Callback resultReceiver ) {
   Double result = [..compute..];
   resultReceiver.receiveResult( result );
}
```
the caller then does something like:
```java
   actor.computeSomething( (result,error) -> { System.out.print("result:"+result) } );
```

This seems ok, however what if I want to execute three tasks in order, before continuing ? I'd get awkward nested code, as the 2cnd call has to be done inside the callback handler of the first and so on ..

Another hard-to-achieve task is to send a message to several other actors and continue processing (without blocking or waiting) once all messages have been replied:

```java
   actor1.computeSomething( (result,error) -> System.out.print("result:"+result) );
   actor2.computeSomething( (result,error) -> System.out.print("result:"+result) );
   actor3.computeSomething( (result,error) -> System.out.print("result:"+result) );

   // ? how to continue once all results are there ?
```

We can create a class implementing Callback and a new variable 'myResult' to save the result received when called back.
1st try:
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
Pretty messy and terribly wrong (because: "Never block"). 
In order to avoid clutter and ease the caller side's code, we can use a Promise.
Using a Promise we can move creation of the Callback (Promise is a subclass of Callback) from callerside inside the 'computeSomething()' method.

```java
// note Future is the interface, Promise the implementation
public Future<Double> computeSomething() {
   Double result = [..compute..];
   return new Promise( result );
}
```
Since a Future inherits call back, the caller can now write:
the caller then does something like:
```java
   Future result = actor.computeSomething();
   result.then((result,error) -> { System.out.print("result:"+result) } );
```
or more elegant:
```java
   actor.computeSomething().then((result,error) -> { System.out.print("result:"+result) } );
```
Actually we just moved the callback code outside the '()' of the method call, thereby reducing nesting.
We can take this a step further. Consider the computation involves calling another asynchronous method on another actor, we can even return an 'empty' promise which is fulfilled later on.
```java
public Future<Double> computeSomething() {
   Promise promise = new Promise<Double>();
   yetAnotherActor.asyncCall().then( (r,e) -> promise.resultReceived(r,e) );
   // shorter: yetAnotherActor.asyncCall().then( promise );
   return promise;
}
```
so the caller will enter his "then" action once the two nested asynchronous calls have completed.

But back to the problem of waiting for several calls to complete. With Futures this is much easier to achieve:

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
Executing them in order one after another:
```java
act[0].sleep()
  .then( (r,e) -> act[1].sleep() )
  .then( (r,e) -> act[2].sleep() )
...
```




