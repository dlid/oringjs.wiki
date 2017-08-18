
    var server = require('oring').createServer();

# Server
- [[OringServer|OringServer]] [createServer](createServer-method)(options)


# Client
[OringClient](OringClient) - Learn how to use the client library to connect to an Oring server

# Lifecycle

[[Lifecycle|lifecycle]] - How are the connections established? What happends when they get disconnected? Read all about it in the

# Protocols

These are the protocols supported by oringjs. When you start the [[oring client|OringClient]] connections will be attemped in the following order. If one fails, the next one will be attempted. If all fail it will wait a while and then try again until you stop the oring client.

- [[Websocket|protocol_websocket]]
- [[Server Send Events|protocol_sse]]
- [[Long Polling|protocol_longPolling]]

# Quick start

Make sure to check out the [[Examples]] for guide to common operations.

## Simple server

Create a nodejs script and create a server by importing the oring script.

    var server = require('oring').createServer({ port : 1234 });

Setup a basic method that the user should be able to call. When the method is invoked, we'd like to send it to everyone.

    server.setShared('sendMyMessage', function(message) {
    
     // Send to all connected clients
     this.send(null, 'myMessageEvent', { text : message });

    });

## Connect the client

Require the client script and use it to connect. Invoke the start function to establish a connection.

    var oringClient = oring.create("http://localhost:1234");

    oringClient.start(function(ctx) {

     // Listen for messages
     ctx.on('myMessageEvent', function(eventData) {
      console.log("MyMessage from server:", eventData.text);
     });
  
     // Send a hello message
     ctx.sendMyMessage("Hello everyone!");

    });

