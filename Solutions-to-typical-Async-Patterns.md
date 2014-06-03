This page collects solutions to typical asynchronous patterns. Its work in progress

### TicketMachine

..kontraktor.util.TicketMachine is a utility class solving a common problem:

Example:
You actor needs to process a stream of stock pricing events covering different stocks (e.g. market data stream). For each data item an asynchronous call (sync would be too slow) to a remote service must be done (e.g. a remote key value store or in memory data grid). 
While price events covering different stocks can be executed out-of-order concurrently, price events on the same stock have to be processed in the order they come in. However the duration of an async query of a remote system can vary, so it might happen you process the event in invalid order.

e.g. 
```
2 Events: [BMW,100,12.14], [FDAX,500,1.14] 
=> make async calls 
=> "BMW" query response is received first, so reordering happens.
```
This case is not problematic, but now this one should not happen:
```
2 Events: [BMW,100,12.14], [BMW,500,12.16] 
=> make async calls 
=> "BMW,500,12.16" query response is received first, 
so reordering happens. But we would have need to 
process [BMW,100,12.14] first !!
```
So you have a stream of events containing an 'item'-bound requirement for ordered execution.

The ticket machine now helps in ordering. 
1. you ask for a ticket for processing a "BMW" event.
2. you receive a future and register your processing routine as callback on this future.
3. the ticket machine calls you processing closure giving in a new future you have to call once processing of your item is finished.

The ticket machine schedules processing such that all processing to a single item are processed in order, events to unrelated items are processed concurrently.

```java
public void $process( StockEvent stock, final long sequence ) {
  machine.getTicket(stock.getName()).then( (Future finSignal, Object error) -> {
    // async query
    grid.$query("some query where x=$stock.quantity").then( 
      (queryresult, error) -> {
        // query result received
        [compute, compute, compute];
        [update something]

        // now tell ticket machine you are done and it 
        // might trigger the next event for
        // this stock if present
        // "done" is just a dummy, only signal needed
        [other async stuff might be here]
           .then( (r,e) -> finSignal.receiveResult("done", null) ); 
    });
  });
}
```

Note the ticket machine only holds queues in case a second price event for e.g. "BMW" comes in while the previous one is still being processed. So even if there are 100k different stocks, you won't get into memory trouble. This way processing can be single threaded and asynchronous, only in rare cases (e.g. you receive a sequence for a single stock) your actor thread will be idle.

Note this problem could also be solved by having a dedicated actor for each Stock, however this will be problematic once you face streams with a huge amount of different items (=stocks).

A full (unfortunately jdk7-no-lambdas-style) example can be found [here](https://github.com/RuedigerMoeller/kontraktor/blob/master/src/test/java/kontraktor/TicketMachineTest.java)