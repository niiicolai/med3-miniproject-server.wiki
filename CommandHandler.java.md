## Class Summary
The CommandHandler.java class processes all the messages received to the handler from the client and calls the appropriate functions from other classes in order to execute the commands when asked for by the handler.   

## Dependencies
This class requires the `Handler.java` and `Lobby.java` class and cannot be used without them.

## Constructors
`public CommandHandler()`: <br/>
Is the CommandHandler's no-arg constructor which does not accept any parameters. 

## Properties
`private boolean stopped`: <br/>
Is the boolean which states whether the process is done or not.

`private static final String invalidCommandMsg`: <br/>
Invalid command error message.

`private static final String cmdClientNum`: <br/>
Present client number message.

`private static final String cmdUsername`: <br/>
Present username message.

`private static final String cmdNoLobby`: <br/>
Notify of no lobbies message.

`private static final String cmdLobbyCommands`: <br/>
Presentation of lobby commands.

`private static final String cmdLeave`: <br/>
Notify of the client leaving a message.

`private static final String cmdMenuCommands`: <br/>
Presentation of menu commands.

`private static final String cmdCreate`: <br/>
Presents the `create` command.

`private static final String cmdJoin`: <br/>
Presents the `join` command.

`private static final String cmdFind`: <br/>
Presents the `find` command.

`private static exit String cmdExit`: <br/>
Presents the `exit` command.

`private static final String newLine`: <br/>
creates a new line.

`private static final String newLineSpace`: <br/>
Creates a new line and a space of when not possible with a string.

`private static final String newLineSpaceDouble`: <br/>
Creates two new lines and space of when not possible with a string.

## Methods
`public String process(String stringCmd, Handler handler)`:  <br/>
Is the method that processes the client's message written in the terminal and sent to the server.

Specifically, it checks if the client is in a lobby and is with an ID, and responds to the client's message accordingly.

* The command "Join" calls the lobby class function to join and will provide a lobby if available.
* The command "Create" calls the lobby class function create and will create a new lobby with a new label that the client now is connected to.
* The command "Find" calls the lobby class find will show the list of all active lobbies available lobbies.
* The command "Help" calls the help function which will provide a guide on how to use the commands available. 
* The command "Leave" can only be used once in a Lobby. "Leave" calls the lobby class function leave and will attempt to leave the current lobby
* The command "Exit" calls the stop function which will return a parting message and close the client's connection.
* Any other commands will return a message to the client that the command is invalid and suggest the help command.

`private String help(Handler handler)`:  <br/>
Is a function that returns a message to the client which includes all the command instructions available.

`public String stop(Handler handler)`:  <br/>
Is a function that sets stopped to true, and returns "Goodbye" as a message to the client as well as attempting to leave any current lobby.

`public boolean isStopped()`:  <br/>
is a function that returns true if received the Exit method from the client.

## Usage

When using the CommandHandler, it requires to make an instance of the class and get a response by calling the process method by a command and handler. When using the process function, the handler will join, create, or leave a lobby or exit the server depending on what the command string is received to the process function. When run, the process function will return a response that normally would be sent to the client. 

```java
// handler = Handler
var cmdHandler = new CommandHandler();
var command = "create";
var response = cmdHandler.process(command, handler);
System.out.println(reponse); // #=> "Welcome to lobby x"
```

## UML Class diagram
![UML Class Diagram](https://i.ibb.co/0YQcNYw/cmd.jpg)