## Summary
The Handler receives, processes, and writes out messages based on what is received from the client.

## Dependencies
The handler depends on the `CommandHandler`, and `Lobby` classes.

## Constructors
`public Handler(int id, Socket socket)`:<br/>
Is the handler constructor that includes the socket endpoint, so it can be called upon with the same identification number. 

## Properties
`private static final String serverQuitLogMsg`:<br/>
Used to display a message within the server's console about a client left the server.

`private Socket socket`: <br/>
Is an endpoint for two-way communication, usually from a client and a server, which has an identification number to which it can respond to.

`private int id`:<br/>
int id which is used for Lobby identification.

`private String clientMsg`: <br/>
Is a client message that the handler responds to when sent from client to server.

`private String serverMsg`: <br/>
A reference to a string, which is being sent to the client after processing the client's message.

`private PrintWriter writer`:<br/>
The handler's `PrintWriter` object is used to return messages to the client.

`private Lobby lobby`:<br/>
A reference to the client's current lobby. 

`private String formattedName`:<br/>
The current client's username

`private static final String handlerWelcomeMsg`:<br/>
A string used to display a welcome message to the client

## Methods
`public void run()`: <br/>
A method used to process the client's messages and return the server responses.

`public int getID()`:<br/>
A getter for the id

`public void message(String msg)`:<br/>
A method used to send messages, it contains the argument String msg

`public void welcome()`:<br/>
A method which contains the message "welcome to the server" 

`public Lobby getLobby()`:<br/>
A getter for Lobby

`public void setLobby(Lobby lobby)`:<br/>
A setter for Lobby 

`public String getFormattedName()`:<br/>
A getter for the string formattedName

## Usage
When network service is up and running, a handler is created, the handler processes the messages that it receives from the client through the Commandhandler and returns a response to the client.

```java
// id = int, socket = Socket
var handler = new Handler(id, socket);
var thread = new Thread(handler);
thread.start();
```

## UML Class diagram
![UML Class Diagram](https://i.ibb.co/sb9wvdM/handler.jpg)