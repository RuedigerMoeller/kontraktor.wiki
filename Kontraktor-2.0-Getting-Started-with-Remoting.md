### Kontraktor's model of remote messaging

(see also "walk-through" on Remoting)

There are several adaptors which enable to publish an Actor via a netework interface (TCP, Http, WebSockets). Publishing an Actor requires all messages (actor methods) to have Serializable arguments. The basic types of the JDK are Serializable, however if application-level classes are passed as message parameter, they must be tagged with "implements Serializable". Kontraktor uses fast-serialization internally, so you don't need to care for manual optimization (e.g. Externalizable).

Of course some types such as Futures, Spores, Callbacks and references to Actors are handled in a special way behind the scenes such that the application code does not have to care wether an Actor runs inside the same VM or remotely.

As a general advice: Its favourable to figure out which Actors/Services of your application might get distributed and favour a conservative design for those. Its not a problem to run an Actor locally even if has been planned to be run remotely. It can be problematic vice versa.

The following van be problematic (especially performance wise):
* passing large+complex Objects
* passing Actor References, Futures, Callbacks back and forth. Try to have them do a single hop only. 
* Avoid passing references to internally used Actors to the outer via a remotely published Actor. 
* the "Facade" Actor published on the network should act as like a facade ;).

### Differences amongst local and remote Actors

* Callbacks: A Callback can have multiple results. Therefore the network-marshalling layer cannot know wether a callback will receive further results. To signal there might be more results, `Callback.CONT` e.g. `cback.receive( xy, Callback.CONT );` must be passed as the error object. As soon the error object of a receive call has a `ǹull` object or an Object different to `Callback.CONT`, the network marshalling layer will close the channel, so further callbacks made from remote won't be transmitted.
* connection close: Once the connection is closed all remote references (actors, callbacks, futures) are invalid.

#### Plain TCP Remoting

Publishing an Actor via TCP:
```java
KVServer servingActor = Actors.AsActor(KVServer.class);
servingActor.$init().onResult(result -> {
    try {
        TCPActorServer.Publish(servingActor, 7777);
    } catch (IOException e) {
        e.printStackTrace();
    }
}).onError( error -> ((Exception) error).printStackTrace() );
```
exposes the Actor class "KVServer" via TCP


#### Exposing an Actor as a JSon Webservice

#### Calling Actors from JavaScript via WebSockets

#### Calling Actors written in JavaScript from Java
