
    var server = require('oring').createServer();

# Server
- [[OringServer|OringServer]] [createServer](createServer-method)(options)


# Client
[OringClient](OringClient) - Learn how to use the client library to connect to an Oring server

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

