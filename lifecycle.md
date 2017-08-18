Let's do this with examples from the start.

- Connecting
  - Established connection
  - Unable to connect (stop)
- Disconnected
  - Reconnection attempts (X)
- Closed connection

# Connect

A client creates an instance of the OringClient and invokes the start-function with its callback. When the client starts it will do the following: 

1. Connect using each of the specified protocols
    - Success?
      - When successful a handshake will be sent from the server with a connection identifier and details of the functions and hubs available
      - The start-callback is invoked together with the context from which the server methods can be invoked
    - Fail?
      - If none of the protocols could connect the fail callback will be called. You will then have to try to reconnect again if you want to

# Connection established

So the client is connected. The client has an object on the server as well, represented with the ConnectionID. When using longPolling, the client will regularly ask the server for new events.

Using SSE or WebSockets, the events will be pushed to the client.

When invoking a method from the client it will become a POST request when using SSE or longPolling, while it will be sent via the open websocket connection if that's the established protocol.

But then someting goes wrong....

# Connection lost!

When a connection is lost the client will attempt to reconnect using the same ConnectionID. A disconnected connection on the server will be suspended for some time and during that time the connection can be re-established. 

When the connection is cut the '[[oring.disconnected|clientevent_oring_disconnected]]' event will trigger.

If the connection is re-established a new handshake will be sent from the server, and a new ConnectionID will be given to the client.

If the suspended connection was successfully resumed on the server, this will still result in a new connectionID when the connection is re-established. The properties and details of the previously suspended connection will be restored into the new connection.

If the connection could not be re-established then the '[[oring.closed|clientevent_oring_closed]' event will trigger.


