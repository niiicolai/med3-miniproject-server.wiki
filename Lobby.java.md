### Class summary

The lobby class handles communication to the clients that are connected to the server that wish to join a lobby, create a lobby, leave a lobby or find lobbies.

`private Int id`:
 Is an integer that is used to declare the individual id to the different lobbies

`public static int nextID`:
Is an integer assigned for the lobby when it is created.

`public static ArrayList<handler>`:
Is an array containing the Handler class.

`public static ArrayList<Lobby>`:
Is an array containing the Lobby class.



`public Lobby()`: 
Is the constructor for the Lobby class. Contains the id for the individual lobbies.

`public getID()`:
returns the id so that it can be used on the clientside of the application.

`public ArrayList<handler>`:
returns the handler to be used in the broadcast method.

`public void broadcast()`:
Is a method used to send received messages from one client out to other clients.

`public static String join()`:
Is a method that allows the clients to join specific lobbies.

`public static String join()`:
Is a method that creates the new lobby if it doesn’t exist and sends  a message to the user joining the lobby.

`public static String find()`:
Is a method that allows the client to search for available lobbies.

`public static String create()`:
Is the method that adds the new lobby to the server.

`public static String leave()`:
 Is a method used to remove clients from lobbies, returns messages depending if the client is in a lobby or not.

`public String Date()`:
returns date in String to be used in the broadcast method.

### UML Lobby Class diagram
<a href="https://imgbb.com/"><img src="https://i.ibb.co/zXfLfDM/Lobby-class-diagram.png" alt="Lobby-class-diagram" border="0"></a>
