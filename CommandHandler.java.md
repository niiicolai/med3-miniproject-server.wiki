## Class Summary
The CommandHandler.java class processes all the messages recieved to the handler from the client and calls the appropiate functions from other classes in order to execute the commands when asked for by the handler.   

## Dependencies
This class requires the `Handler.java` and `Lobby.java` class and cannot be used without them.

## Constructors
`public CommandHandler()`: 
Is the CommandHandler's no-arg constructor which does not accept any parameters. 

## Properties
`private boolean stopped`:
is the boolean which states whether the process is done or not.

`private static final String invalidCommandMsg`:
Invalid command error message.

`private static final String cmdClientNum`:
Present client number message.

`private static final String cmdUsername`:
Present username message.

`private static final String cmdNoLobby`:
Notify of no lobbies message.

`private static final String cmdLobbyCommands`:
Presentation of lobby commands.

`private static final String cmdLeave`:
Notify of client leaving message.

`private static final String cmdMenuCommands`:
Prestation of menu commands.

`private static final String cmdCreate`:
Presents the `create` command.

`private static final String cmdJoin`:
Presents the `join` command.

`private static final String cmdFind`:
Presents the `find` command.

`private static exit String cmdExit`:
Presents the `exit` command.

`private static final String newLine`:
creates a new line.

`private static final String newLineSpace`:
creates a new line and a space of when not possible with a string.

`private static final String newLineSpaceDouble`:
creates a two new lines and a space of when not possible with a string.

## Methods
`public String process(String stringCmd, Handler handler)`: 
Is the method that processes the client message written in the terminal and sent to the server.

Specifically it checks if the client is in a lobby and is with an ID, and responds to the client message accordingly.

* The command "Join" calls the lobby class function join and will provide a lobby if available.
* The command "Create" calls the lobby class function create and will create a new lobby with a new label which the client now is connected to.
* The command "Find" calls the lobby class find will show the list of all active lobbies available lobbies.
* The command "Help" calls the help function which will provide a guide on how to use the commands available. 
* The command "Leave" can only be used once in a Lobby. "Leave" calls the lobby class function leave and will attempt to leave the current lobby
* The command "Exit" calls the stop function which will return a parting message and close the client's connection.
* Any other commands will return a message to the client that the command is invalid and suggest the help command.

`private String help(Handler handler)`: 
Is a function that returns a message to client which includes all the command instructions available.

`private String stop(Handler handler)`: 
Is a function that sets stopped to true, and returns "Goodbye" as a message to the client as well as attempting to leave any current lobby.

`public boolean isStopped()`: 
is a function that returns true if recieved the Exit method from the client.

## Usage

When using the CommandHandler, it requires to make an instance of the class and get a response by calling the process method by a command and handler. When using the process function, the handler will join, create or leave a lobby or exit the server depending on what the command string is recieved to the process function. When run, the process function will return a response which normally would be sent to the client. 

```java
// handler = Handler
var cmdHandler = new CommandHandler();
var command = "create";
var response = cmdHandler.process(command, handler);
System.out.println(reponse); // #=> "Welcome to lobby x"
```

## UML Class diagram
<a href="https://ibb.co/kcwYZyz"><img src="https://i.ibb.co/3hjtKsV/Commandhandler.png" alt="Commandhandler" border="0"></a>