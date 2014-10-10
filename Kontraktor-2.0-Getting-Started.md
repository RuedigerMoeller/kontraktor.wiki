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

####using POSMs (Plain Old Synchronous Methods)

Typically the public methods of an actor make up the asynchronous interface of your actor. Inside your actor you can define non-public methods which work like normal synchronous java methods and are not restricted in any way.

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

#### Ordering

asynchronous calls sent to the mailbox of an actor are executed FIFO. Callbacks received by an actor are put to a separate 'mailbox' ("Callback Queue") which is processed with higher priority than the mailbox.
Reason is reduction of queue sizes when using more complex actor programs. Additionally this reduces the latency observed from a sending actor.
