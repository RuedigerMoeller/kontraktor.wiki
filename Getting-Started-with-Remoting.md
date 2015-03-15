### Kontraktor's model of remote messaging

(see also "walk-through" on Remoting)

There are several adaptors to publish an Actor via a network interface (TCP, Http, WebSockets). Publishing an Actor requires all messages (actor methods) to have Serializable arguments and results, the actor itself does not have to implement Serializable, as Actor references are automatically transformed when passed to a remote location. 
Kontraktor uses fast-serialization internally, so you don't need to care for manual optimization (e.g. Externalizable), just make parameter classes 'Serializable' and be aware not to transmit a whole application by accidental non-transient references (attention: anonymous classes!).

Of course some types such as Futures, Spores, Callbacks, refs to Actors are handled in a special way behind the scenes such that the application code does not have to care wether an Actor runs inside the same VM or remotely.

As a general advice: Its favourable to figure out which Actors/Services of your application might get distributed and favour a conservative design for those. Its not a problem to run an Actor locally even if has been planned to be run remotely. It can be vice versa.

The following can be problematic:
* passing very large Objects
* passing Actor References, Futures, Callbacks back and forth. Try to have them do a single hop only. 
* Avoid passing references to internally used Actors to the outer via a remotely published Actor. 
* the "Facade" Actor published on the network should act as like a facade ;).

### Differences amongst local and remote Actors

* Callbacks: A Callback can have multiple results. Therefore the network-marshalling layer cannot know wether a callback will receive further results. To signal there might be more results, `Callback.CONT` e.g. `cback.receive(xy,Callback.CONT);` must be passed as the error object. As soon the error object of a receive call has a `null` object or an Object different to `Callback.CONT`, the network marshalling layer will close the channel, so further callbacks made from remote won't be transmitted. Its best practice to always keep this convention, to have any Actor be remote-able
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

The Webservice interface is rather simple and require simple structured Objects (Pojo's, limited set of collections), if one is willing to dive into the details of fast-serializations KSON/JSON encoding, its possible to transmit reasonable complex Pojos as well without handcrafted en/decoding.
There is also the possibility to use "HTTP POST"-method to invoke messages with more complex data to transmit. 

* Callbacks and Futures are translated to Request/(Streaming)Response.
* Spore's don't work via Http
* Request pipelining is done on top of Http internally to speed things up.

By default an internal WebServer is used. The 4K webserver provides a way using Netty to expose Actors via Http/WebSockets. (work in progress)

```
KVServer servingActor = Actors.AsActor(KVServer.class);
// http://localhost:8088/kvservice/method/arg0/arg1
RestActorServer.Publish("kvservice", 8088, servingActor);
```

see also blog post and example project http://java-is-the-new-c.blogspot.de/2014/12/a-persistent-keyvalue-server-in-40.html .

#### Calling Actors from JavaScript via WebSockets
requires 4K webserver (work in progress)

#### Calling Actors written in JavaScript from Java
requires 4K webserver (work in progress)