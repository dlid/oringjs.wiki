[[Home]] » ServerContext

# ServerContext

The server context is accessible using `this` in server events and methods.

## send

    this.send(conectionIdArray, eventName, eventData); // To a list of connections
    this.send(conectionId, eventName, eventData); // To a specific connection
    this.send(null, eventName, eventData); // To all

Use `send` to send events to specified connections

## Connections

The connections object will let you find and manage the current connections

### getCurrent()

### getById()

### getByProperty()

### getAll()

## Hubs

The hubs will let you find connections connected to specific hubs.

### getConnections()

Get the connections that have access to a named hub

## Method Invocation

Within a method defined using server.[[requestResponse|OringServer#requestresponse]] you will also have access to the resolve and reject methods. The client invoking a method like this will expect a response back, and using `resolve` you can send your data back to that same client.

### resolve

    this.resolve({ id : 55, name : "David"});

### reject


