[[Home]] » OringServer

# OringServer

- [setShared](#setshared) - setup a function that clients can call
- [on](#on) - Subscribe to server related events
  - connecting - as a connection is requested
  - connected - when a connection is established
  - disconnected - when a connection is closed and removed
  - suspended - when a connection is lost and put to hold in case of it reconnecting
  - resumed - when a suspended connection is resumed
- [createHub](#createhub) - create a hub of functions that the client can join
- [requestResponse](#requestresponse) - used to create request/response functions

## on

    server.on(eventName, function(eventArgs) {
     var serverContext = this;
    });

Subscribe to a server event. All events have access to the [[ServerContext]] methods and properties using "this".

### connecting

A connection request has been made. This event gives you a chance to cancel the connectin.

### connected

A client connection has been established and added to the connection manager.

## requestResponse

    server.requestResponse(callbackFunction, isLongRunning)

Create a method that returns a response to the client. A requestResponse method must be resolved or rejected. Resolve will send the response back to the calling client.

### Returning a response

When creating a requestResponse method it will wait to resolve before returning the response back to the client. For LongPolling and EventSource this means that the POST request will be pending until the function is resolved.

    server.setShared('myMethod', server.requestResponse(function(parameters) {
      var resolve = this.resolve,
          reject = this.reject;
          
          resolve({ message : 'Method was invoked successfully.' });
    });

### Executing a long running operation

For long running operations it is recommended that you use a long running operation instead. Just set the `isLongRunning` parameter to true.

The method will execute as usual and the POST operation from longPolling and EventSource will receive an answer back at once. But the method will keep running and push the response message to the server after it has been completed.

    server.setShared('myMethod', server.requestResponse(function(parameters) {
      var resolve = this.resolve,
          reject = this.reject;
          setTimeout(function() {
             resolve({ message : 'This took some time' });
          }, 5000);
    });

## setShared

Create a shared method that can be invoked from the client.

## createHub

Create a hub of methods that can be invoked from the client if the client explicitly joined the hub.

    server.createHub("hubName", {
      myMethod : function() {}
    });

### Hub functions

## start

Start the server