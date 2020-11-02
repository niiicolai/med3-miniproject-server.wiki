## Summary
The NetworkService class is where the server-side of the socket is programmed, here a socket is instantiated and bound to a port to communicate with the client. 

## Dependencies
This class depends on the `Handler` and `Lobby` class to be implemented in the program.

## Constructors
`public NetworkService(int port, int poolSize)`:<br/>
is the NetworkService constructor with the arguments port and poolSize, it binds the serversocket to a port with poolsize to create a thread pool.

## Properties
`private static final String serverStartLogMsg`:<br/>
Used to display a message within the server's console about the server has started.

`private static final String serverConnectionLogMsg`:<br/>
Used to display a message within the server's console about a new client joined the server.

`private ServerSocket serverSocket`:<br/>
The server socket is used to bind to a specific port from the client.

`private ExecutorService executorService`:<br/>
The executor service creates and maintains a reusable pool of threads for executing submitted tasks.

`private static final String serverWelcomeMsg`:<br/>
Is used when a client connects to the server and greets one with a welcome message and client no.

`private static final String serverNumLobbiesMsg`:<br/>
a string which informs how many lobbies there are currently. 

## Methods
`public void run`: <br/>
The overridden class from the runnable interface, which can be executed by calling `start()` on an instance of a `Thread`, instantiated with an instance of a `NetworkService`. Used to listen for client connections and adding them to new instances of handlers.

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