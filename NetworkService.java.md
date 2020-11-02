## Summary
The NetworkService class is where the server side of the socket is programmed, here a socket is instantiated and bound to a port to communicate with the client. 

## Dependencies
NetworkService needs a port from the client to connect

## Constructors
`public NetworkService(int port, int poolSize)`: 
is the NetworkService constructor with the arguments port and poolSize, it binds the serversocket to a port with poolsize to create a thread pool.

## Properties
`private static final String serverStartLogMsg`:<br/>
Used to display a message within the server's console about the server has started.

`private static final String serverConnectionLogMsg`:<br/>
Used to display a message within the server's console about a new client joined the server.

`private ServerSocket serverSocket`: 
Server socket which is used to bind to a specific port from the client.

`private ExecutorService executorService`: 
The executor service creates and maintains a reusable pool of threads for executing submitted tasks.

`private static final String serverWelcomeMsg`:
Is used when a client connects to the server and greets one with a welcome message and client no.

`private static final String serverNumLobbiesMsg`:
a string which informs how many lobbies there are currently. 

## Methods
`public void run`: 
Is a method from the runnable interface that creates a thread causing the run() method to seperately execute a thread.

## Usage
The NetworkService class job is to instantiate a serversocket which can be used to connect with the client, the client gives a port number which is used to connect with the server. NetworkService instantiates a serverSocket and a threadpool. 
```java
try {
  var port = 6666;
  var threadPoolSize = 10;
  var networkService = new NetworkService (port, threadPoolSize);
  var serverThread = new Thread(networkService);
  serverThread.start();
} catch (IOException e) {
  e.printStackTrace();
}
```
### UML Class diagram
<a href="https://ibb.co/B3Dz9W4"><img src="https://i.ibb.co/xLvCN9m/networkservice.png" alt="networkservice" border="0"></a>