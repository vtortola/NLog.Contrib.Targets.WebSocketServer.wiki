![AngularJS Log viewer](http://vtortola.github.io/NLog.Contrib.Targets.WebSocketServer/screenshot.png)

`ng-websocket-log-viewer` is a practical example of a websocket log viewer using AngularJS. 
 * [Source code](//github.com/vtortola/NLog.Contrib.Targets.WebSocketServer/tree/master/ng-websocket-log-viewer).
 * [Working example](//github.com/vtortola/NLog.Contrib.Targets.WebSocketServer/tree/master/example). 

The code is encapsulated in a directive, and the communication with it is done through messaging using `$broadcast` and `$on` in the wrapping controller.

For example:

```html
<body ng-app="nglog-websockeet-demo" ng-controller="logController">
     ...
     <websocket-log-viewer id="log-container"></websocket-log-viewer>
</body>
```

`logController` would be responsible of subscribing to events from and sending commands to the directive. There is an object serviced through dependency injection named `websocketLogConstants` that contains the names of the events and commands.

TODO:

## Messaging
### Commands
### Events



