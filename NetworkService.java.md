## Summary
The NetworkService class is where the server side of the socket is programmed, here a socket is instantiated and bound to a port to communicate with the client. 

## Dependencies
NetworkService needs a port from the client to connect

## Constructors
`public NetworkService(int port, int poolSize)`: 
is the NetworkService constructor with the arguments port and poolSize, it binds the serversocket to a port with poolsize to create a thread pool.

## Properties
`private ServerSocket serverSocket`: 
Server socket which is used to bind to a specific port from the client.

`private ExecutorService executorService`: 
The executor service creates and maintains a reusable pool of threads for executing submitted tasks.

## Methods
`public void run`: 
Is a method from the runnable interface that creates a thread causing the run() method to seperately execute a thread.

## Usage
Missing description
```java
// Example code goes here
	for(;;) {
				var nextSocket = serverSocket.accept();
				var handler = new Handler(nextID, nextSocket);				
				executorService.execute(handler);
				handler.message("Welcome to the server, Client no."+nextID+" - Current number of lobbies: " + Lobby.lobbies.size());
				nextID = nextID+1;	
			}
```
### UML Class diagram
<a href="https://ibb.co/YkNB2mr"><img src="https://i.ibb.co/QNJv9L5/networkservice-uml.png" alt="networkservice-uml" border="0"></a>