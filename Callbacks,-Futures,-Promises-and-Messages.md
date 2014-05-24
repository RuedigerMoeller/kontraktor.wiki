Callbacks are the most honest and easiest to understand method on how to pass results from an asynchronous call back to the calling actor. However there are frequent use cases, where things get messy if solved with callbacks. Therefore Futures/Promises have been introduced with Kontraktor 1.1.

###What is a Future

To avoid philosophy here, I#ll try to explain it from a very technical perspective.

think of the followoing actor method:

```java
public void computeSomething( Callback resultReceiver ) {
   Double result = [..compute..];
   resultReceiver.receiveResult( result );
}
```


