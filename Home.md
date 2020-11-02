This repository contains the code for the server for the mini-project.
The goal of this specific mini-project is to build a real-time server supporting 3+ clients that can communicate with each other. The client should be able to create, join, find, and close a lobby. A lobby represents a broadcast room for a specific group of clients, and a client may therefore only be able to communicate with other clients in the same lobby.

### [Client](https://github.com/niiicolai/med3-miniproject-client)
A link to the client's repository.

### [Install & usage](https://github.com/niiicolai/med3-miniproject-server/wiki/Install-&-usage)
A description of how to download, install, and use the server.

### [NetworkService.java](https://github.com/niiicolai/med3-miniproject-server/wiki/NetworkService.java)
The NetworkService class is where the server-side of the socket is programmed, here a socket is instantiated and bound to a port to communicate with the client.

### [Handler.java](https://github.com/niiicolai/med3-miniproject-server/wiki/Handler.java)
The Handler receives, processes, and writes out messages based on what is received from the client.

### [CommandHandler.java](https://github.com/niiicolai/med3-miniproject-server/wiki/CommandHandler.java)
The CommandHandler.java class processes all the messages received to the handler from the client and calls the appropriate functions from other classes in order to execute the commands when asked for by the handler.

### [Lobby.java](https://github.com/niiicolai/med3-miniproject-server/wiki/Lobby.java)
The lobby class handles communication to the clients that are connected to the server that wishes to join a lobby, create a lobby, leave a lobby or find lobbies.

## [SCRUM](https://github.com/niiicolai/med3-miniproject-server/wiki/SCRUM)
SCRUM is used to manage this project, a more specified description of the process can be seen on the SCRUM page.

## [Communication Protocol](https://github.com/niiicolai/med3-miniproject-server/wiki/Communication-Protocol)
Missing description

## UML class diagram
<a href="https://ibb.co/Tv12qNJ"><img src="https://i.ibb.co/HFC4p9R/Server-Class-diagram.png" alt="Server-Class-diagram" border="0"></a>

## UML Use case diagram
<a href="https://ibb.co/KD6k6SV"><img src="https://i.ibb.co/qCBfBVm/Use-case-diagram.png" alt="Use-case-diagram" border="0"></a>

## UML sequence diagram
<a href="https://ibb.co/qxVZYf8"><img src="https://i.ibb.co/QXt5vRV/Server-Sequence-Diagram.png" alt="Server-Sequence-Diagram" border="0"></a>