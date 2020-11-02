## Summary
The Handler recieves, processes and writes out messages based on what is recieved from the client.

## Dependencies
Handler is dependent on Networkservice, Handler is created on connection

## Constructors
`public Handler(int id, Socket socket)`: 
Is the handler constructor that includes the socket endpoint, so it can be called upon with the same identification number. 

## Properties
`private Socket socket`: 
Is an endpoint for a two way communication, usually from a client and a server, which has an identification number of which it can respond to.

`private int id`:
int id which is used for Lobby identification.

`private String clientMsg`: 
Is a client message that the handler responds to when sent from client to server.

`private String serverMsg`: 
Is a server message sent to the client after processing client message.

`private PrintWriter writer`:
here writer is declared as type PrintWriter. this field is used in the Handlers Constructor. 

`private Lobby lobby = null`:
this lobby field is declared null, so the program has a value to start from when the program is first opened up and no lobbies are used. 

`private String formattedName`:
formattedName string

`private static final String handlerWelcomeMsg`:
a string which is used for welcome to the server message

## Methods
`public void run()`: 
Is a method from the runnable interface that creates a thread causing the `run()` method to seperately execute a thread.

`public int getID()`:
a getter for the id

`public void message(String msg)`:
a method used to send messages, it contains the argument String msg

`public void welcome()`:
a method which contains the message "welcome to the server" 

`public Lobby getLobby()`:
a getter for Lobby

`public void setLobby(Lobby lobby)`:
a setter for Lobby 

`public String getFormattedName()`:
a getter for the string formattedName

## Usage
when networkservice is up and running, a handler is created, the handler processes and writes the messages that comes from the client, all the processes that come from the client to the handler are proceeded through the Commandhandler
```java
Handler(int id, Socket socket) throws IOException {
		this.id = id;
		this.socket = socket;
		this.writer = new PrintWriter(socket.getOutputStream(), true);

public void run() {
		try {
			// Instanced inStream, outStream and cmdHandler
			var inStream = new DataInputStream(socket.getInputStream());
			var cmdHandler = new CommandHandler();

			// Loop for when cmdHandler is stopped
			while (!cmdHandler.isStopped()) {

// read client message from instream to clientMsg
				clientMsg = inStream.readUTF();
				// read severMsg from cmDHandler process to serverMsg
				serverMsg = cmdHandler.process(clientMsg, this);
				// Use outStream to write server message to client
				if (serverMsg.length() > 0) {
					message(serverMsg);
```

## UML Class diagram
<a href="https://ibb.co/6nfFTcH"><img src="https://i.ibb.co/cg7QZK6/Handler.png" alt="Handler" border="0"></a>