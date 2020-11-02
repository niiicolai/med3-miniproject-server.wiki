This repository contains the code for the server for the mini-project.
The goal of this specific mini-project is to build a real-time server supporting 3+ clients that can communicate with each other. The client should be able to create, join, find, and close a lobby. A lobby represents a broadcast room for a specific group of clients, and a client may therefore only be able to communicate with other clients in the same lobby.

### [Install & usage](https://github.com/niiicolai/med3-miniproject-server/wiki/Install-&-usage)
1. Download the Server.jar file. (Write where it should be downloaded from)
2. The Server.jar file should be placed in a folder on your desktop together with the Client.
3. Make sure that java is installed since not having it installed could cause some problems.
4. Open the start menu. type in "cmd" and press enter.
5. In the cmd type in "java -jar C:\Users\your_Username_here\Desktop\Name_of_folder_here\Server.jar".
6. The Server is now running. Note that the server needs to be started before the client.

When the server is running there is no need for further action. The next step is to run the client.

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
<a href="https://ibb.co/JrnsVpQ"><img src="https://i.ibb.co/TPcg60L/server-class-diagram1.png" alt="server-class-diagram1" border="0"></a>

## UML Use case diagram
<a href="https://ibb.co/KD6k6SV"><img src="https://i.ibb.co/qCBfBVm/Use-case-diagram.png" alt="Use-case-diagram" border="0"></a>

## UML sequence diagram
Missing diagram