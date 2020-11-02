## Class summary
The lobby class handles communication to the clients that are connected to the server that wish to join a lobby, create a lobby, leave a lobby or find lobbies.

## Dependencies
This class requires the `Handler.java` class, it does not function without it.

## Constructors
`public Lobby()`: 
Is the constructor for the Lobby class. Contains the id for the individual lobbies.

## Properties
`private Int id`:
Is an integer that is used to declare the individual id to the different lobbies

`public static int nextID`:
Is a unique integer assigned for the lobby when it is created.

`public static ArrayList<Handler> handlers`:
Is an array containing the Handler class.

`public static ArrayList<lobby> Lobbies`:
Is an array containing the Lobby class.

## Methods
`public getID()`:
Getter for the id. Is used by other classes.

`public ArrayList<Handler> getHandlers()`:
returns the handler. Is used in other methods.

`public void broadcast(Handler sender, String msg)`:
Is a method used to send received messages from one client out to other clients.

`public static String join(String str, Handler handler)`:
Is a method that allows the clients to join specific lobbies.

`public static String join(int id, Handler handler)`:
Is a method that creates the new lobby if it doesn’t exist and sends a message to the user joining the lobby.

`public static String find()`:
Is a method that allows the client to search for available lobbies. If none is found a message is returned.

`public static String create(Handler handler)`:
Is the method that adds the new lobby to the server. The client joins the lobby following the creation.

`public static String leave(Handler handler)`:
 Is a method used to remove clients from lobbies, returns messages depending on, if the client is in a lobby or not.

`public String Date()`:
returns date in String to be used in the broadcast method.

## Usage
Missing Description
```java
//Example code goes here
```

## UML Lobby Class diagram
<a href="https://imgbb.com/"><img src="https://i.ibb.co/5nXWYgm/Lobby-class-diagram.png" alt="Lobby-class-diagram" border="0"></a>
