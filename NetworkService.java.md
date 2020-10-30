Missing class summary

`private ServerSocket serverSocket`: 
Server socket which is used to bind to a specific port from the client.

`private ExecutorService executorService`: 
The executor service creates and maintains a reusable pool of threads for executing submitted tasks.

`public NetworkService(int port, int poolSize)`: 
is the NetworkService constructor with the arguments port and poolSize, it binds the serversocket to a port with poolsize to create a thread pool

`public void run`: 
Is a method from the runnable interface that creates a thread causing the run() method to seperately execute a thread.

### UML Class diagram
<a href="https://ibb.co/YkNB2mr"><img src="https://i.ibb.co/QNJv9L5/networkservice-uml.png" alt="networkservice-uml" border="0"></a>