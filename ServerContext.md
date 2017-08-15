[[Home]] » ServerContext

# ServerContext

The server context contain utilities to manage and handle the server and the connections to the server.

The ServerContext is accessible using `this` in server events and methods (see server.[[on|OringServer#on]], server.[[setShared|OringServer#setShared]] and [[hub functions|OringServer#hub-functions]]).

- [send](#send)
- [Connections](#connections)
  - [getCurrent](#getcurrent)
  - [getAll](#getall) (`filterCallback`)
  - [getById](#getbyid) (`connectionId`)
  - [getByProperty](#getbyproperty) (`name`, `value`)
- [Hubs](#hubs)
  - [getConnections](#getconnections) (`hubName`)


## send

    this.send(conectionIdArray, eventName, eventData); // To a list of connections
    this.send(conectionId, eventName, eventData); // To a specific connection
    this.send(null, eventName, eventData); // To all

Use `send` to send events to specified connections

## Connections

The connections object will let you find and manage the current connections. The ConnectionManager is asynchronous to support other ways of storing the current connections.

### getCurrent()

    promise([[ConnectionBase]]) this.Connections.getCurrent()

Get the current connection.

    this.Connections.getCurrent().done(function(conn) {
     console.log("The connection id is " + conn.getConnectionId());
    }).fail(function() {
     console.log("The current connection was not found");
    });

### getById()

   promise([[ConnectionBase]][]) this.Connections.getById(id)

Get an existing connection based on its connection id.

    this.Connections.getById("someid").done(function(conn) {
     console.log("The connection was retreived");
    }).fail(function() {
     console.log("The current connection was not found");
    });

### getByProperty()

    promise([[ConnectionBase]][]) this.Connections.getByProperty(name, value)

Find all connections having a property with the specified name, and/or the specified value.

The name and value can be either strings or regular expressions.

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


