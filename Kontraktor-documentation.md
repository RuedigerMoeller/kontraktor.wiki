#kontraktor documentation

##Introduction

Kontraktor aims to provide a light weight, transparent, high performance and non-invasive implementation of the actor pattern. Kontraktor does not aim to take over your application, nor do I advise you to convert all  classes to actors. Kontraktor can be used in a mixed threading model applications allowing for stepwise transition & cleanup of messy or out-of-control application threading models.
Imo an actor should be weighted similar to a Thread or kind of an application-embedded independent process. So don't go overboard, a well thought actor design should not exceed 5-10 independent actors. 
An exception to this are designs (e.g. gaming servers) where one uses actors to simulate a lots of independent interacting entities.
Kontrakor has an explicit model to assign actors to threads, there is no magic Threadpool or implicit dispatch logic. The programmer may choose to assign a dedicated Thread to an actor or assign multiple actors to a single thread.
