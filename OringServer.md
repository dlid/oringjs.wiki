[[Home|wiki]] » OringServer

# OringServer

## on

    server.on(eventName, function(eventArgs) {
     var serverContext = this;
    });

Subscribe to a server event. All events have access to the [[ServerContext]] methods and properties using "this".

### connecting

A connection request has been made. This event gives you a chance to cancel the connectin.

### connected

A client connection has been established and added to the connection manager.

## setShared

Create a shared method that can be invoked from the client.

## createHub

Create a hub of methods that can be invoked from the client if the client explicitly joined the hub.

## start

Start the server