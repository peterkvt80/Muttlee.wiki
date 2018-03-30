# Server
The server part of Muttlee is Javascript running in Node. The main code is teletextserver.js with supporting javascript for pages and services.

teletextserver.js uses socket.io for networking, express for web services, stream and readline for file handling.

The initialising creates all of the objects that we need. The most important set creates a web port to listen on.
We create an express server and assign it port 8080. We then create a network socket to wrap around our server. Finally we set up an event handler that calls newConnection when a connection event happens.

newConnection() happens when the page is loaded. It reads URL parameters Service and Page if provided. The socket id is a unique number for the connection. It is sent to the client so that it can identify itself in future messages. We register event handlers for keystrokes and page loads.

doInitialLoad saves the initial page number and then calls doLoad.

doLoad loads a page and caches it if possible. It contains its own event handlers for reading files.

The data object is used to package

package.json is the manifest used by node.
app.yaml is also required by node.
config.json is only for running on Google App Engine. 
