# Overview

kontraktor-http ..

* adds more network connectors to kontraktor: HttpConnector (Long Poll, Push) and WebSocketConnector
* embeds Undertow web server
* contains javascript npm modules for use of kontraktor in nodejs and browser 
* java clients talking to remote javascript implemented actors
* javascript clients talking to remote java implemented actors
* fundamentals of session handling/timeout/cleanup for browser clients

In addition, optimizations + packaging for webapps ('Http4k' on top of undertow):
 
* inlining of polymer-style imports (link tag, rel='import')
* inlining of scripts, css
* minification of js
* machinery to integrate transpilers (babel/jsx, coffeescript included)

All preprocessing is done **dynamically**, no build step required, no file clutter. In **development mode** files are served without minification/inlining, when running in **production mode** optimization takes place upon first request and is cached.

Http4K in production mode generates a single huge index.html from your application (however its possible to partition those). As bandwidth is improving every year, but latency stays constant (physics) its usually faster 
to load a single large application file instead of loading hundreds of smallish fragments. The limiting factor is the concurrent connection limit of browsers, not bandwidth.

(Example: http://juptr.io)

# JavaScript interop
## API
## Encoding
## Browser
## Nodejs

# Http4k WebApp / SPA support
## Builder
### Resource path / link rel='import'
### Resource inlining
### Development mode
### Transpilers
### File serving
### Handling raw http requests
## Security
## Long Polling vs WebSockets
## Servlet Adapter

