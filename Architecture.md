##Current architecture

In the picture bellow you can see the current architecture of plainvm.
![plainvm current architecture](http://plainvm.mgechev.com/images/plainvm-architecture.png)

Let me introduce you the main elements.

 * End point - the host where the Virtual machines are located
 * Entry host - the host which accepts the clients, collects and provides information for the Virtual machines. This is also the place where the HTTP server is located.
 * Client - a thin client, browser which supports HTML5 and WebSockets.

###Communication

In this sub-section I'm going to introduce the main methods of communication between the different hosts of the diagram. 

When a End point is being started it starts to listen on port 5000 (by default, it could be easy configured from the configuration file). On configurable period of time the End point checks for modifications on the virtual machines which are located on it.

When the Entry host is being started it reads all associated with it End points from a configuration file (`endpoints.conf`) and try to connect to them on the default port (or customized) 5000. When the connection to all End points is established the Entry host starts polling in configurable intervals of time (1 second by default).

When the Client connects to the Entry host the Entry host provides all required resources which are permitted for the client (html, css, javascript files, etc.) and establishes a websocket session with the Entry host. Through this session all updates on any virtual machine on any host are pushed to all clients which have established websocket connection with the Entry host.

As you see from the diagram there's also a direct RDP session between the client and any of the End points. This is optional and only happens when there are all dependencies installed for remote control of the virtual machines and the client requests a connection.
