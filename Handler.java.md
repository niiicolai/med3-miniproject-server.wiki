Summary: The Handler recieves, processes and writes out messages based on what is recieved from the client.

`private Socket socket`: 
Is an endpoint for a two way communication, usually from a client and a server, which has an identification number of which it can respond to.

`private int id`:
int id which is used for Lobby identification.

`private String clientMsg`: 
Is a client message that the handler responds to when sent from client to server.

`private String serverMsg`: 
Is a server message sent to the client after processing client message.

`private PrintWriter writer`:

`private Lobby lobby = null`:

`public Handler(int id, Socket socket)`: 
Is the handler constructor that includes the socket endpoint, so it can be called upon with the same identification number. 

`public void run()`: 
Is a method from the runnable interface that creates a thread causing the `run()` method to seperately execute a thread.

`public int getID()`:

`public void message(String msg)`:

`public void welcome()`:

`public Lobby getLobby()`:

`public void setLobby(Lobby lobby)`:
https://i.ibb.co/r7bDCjQ/Handler-class-diagram.png

### UML Class diagram
<a href="https://ibb.co/LkQVLF0"><img src="https://i.ibb.co/r7bDCjQ/Handler-class-diagram.png" alt="Handler-class-diagram" border="0" /></a>