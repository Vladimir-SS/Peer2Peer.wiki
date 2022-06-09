This is the Connectivity Wiki page for the project. Here you can find a documentation for every used class in the project.

# Peer Class

This class is used to simulate a client and is the main class of Connectivity Module

## Class Summary

### Constructor

**Summary**
```java
public Peer(int port) throws IOException
```

**Details**   

The constructor starts a new broadcast through local network, at the given port, with a period of sending data of 5 seconds. In the same time, a new instance of connection manager is created and a new thread is created in order to keep a track of all connections of that client.

**_Parameters_:**
- port-> The port value of a client through which every connection will be made.

**_Throws_:**
- IOException

### Methods

**Summary**
```java
public Set<InetAddress> findDevices(boolean async) throws IOException
public List<Connection> getConnectedDevices()
public synchronized Map.Entry<Connection, Path> incomingFile(Path to)
 private synchronized boolean isConnected(Connection connection)
public void connectDevice(InetAddress device) throws IOException, PeerAlreadyConnected
public void disconnectDevice(Connection device)
public int getPort()
 public static boolean isAvailable(int port)
public void close() throws IOException
```

**Details**

#### 1. **Set<InetAddress> findDevices(boolean async)**

This method get a set of addresses that can be reached from the client who is calling this method

**_Parameters_:**
- async -> If this variable is set to "true", the function returns an empty container which will be later filled.

**_Returns_:**
- Available devices after listening to broadcasts.

**_Throws_:**
- IOException -> Broadcasting is not working.


#### 2. **List<Connection> getConnectedDevices()**

The method is used to get an array list of active connections.

**_Returns_:**
- A list of active connections.

#### 3. **Map.Entry<Connection, Path> incomingFile(Path to)**

This method search through all available connections and when a connection is sending a file, a new map entry in returned, having as key that connection, and as value the path to that file.

**_Parameters_:**
- to -> A path to the new received file.

**_Returns_:**
- A map entry having as key a connection, and as value the path to a new received file

#### 4. **boolean isConnected(Connection connection)**

This method returns a true value if the connection given as parameter is in the list of current active connections

**_Parameters_:**
- connection -> The connection who is searched through the list of active connections

**_Returns_:**
- A boolean value saying if either a connection is in the list of active connections or not

#### 5. **void connectDevice(InetAddress device)**

This method is adding a new connection to the list of current active connections

**_Parameters_:**
- device -> The address of the new device which is wanted to be added in the list of active connections

**_Throws_:**
- IOException
- PeerAlreadyConnected -> This is thrown if that specific device is already in the list of connections


#### 6. **void disconnectDevice(Connection device)**

This method closed a connection of a device, removing the connection from the list of connections and closing the connection

**_Parameters_:**
- device -> The connection which is wanted to be closed

#### 7. **int getPort()**

This method returns the port value of the connections

**_Returns_:**
- The port value of the server client

#### 8. **boolean isAvailable(int port)**

This method check if a given port value is available or not, returning a boolean value.

**_Parameters_:**
- port -> The port value to be checked if is available

**_Returns_:**
- A boolean value checking if a given port is available or not

#### 9. **void close()**

This method is used to auto close the broadcast variable and the connectionManager variable

**_Throws_:**
- IOException

# ConnectionsManager Class

This class keeps a track of all connections that are accepted by a node, managing them.

## Class Summary

### Constructor

**Summary**
```java
private ConnectionsManager(int port)
```

**Details**   

This constructor will simply set the variable serverPort to the value of parameter port.

**_Parameters_:**
- port -> The value which is assigned to serverPort variable

### Methods

**Summary**
```java
public Set<Connection> getConnections()
private ConnectionsManager(int port)
public static ConnectionsManager getInstance(int port)
public void run()
public synchronized void stop()
private void openServerSocket()
public int getServerPort()
```

**Details**

#### 1. **Set<Connection> getConnections()**

The method returns the connections variable which keeps a track of all connections that are realised

**_Returns_:**
- The current list of connections that are realized

#### 2. **ConnectionsManager getInstance(int port)**

This method will return an istance of class. If the variable instance of class is null both locally and as well as in all the threads that use the class then the instance variable is initialized as a new instance of class, calling the constructor with the parameter port.

**_Parameters_:**
- port -> The port used to create a new instance of ConnectionsManager class

**_Returns_:**
- An instance of ConnectionsManager class

#### 3. **void run()**

This method override the run method of the Runnable interface. Every new thread calling a instance of this class will use the code write in this method. At the beginning of method the variable runningThread is initialized with the value of the thread that is currently running the method and a new socket is open, calling the openServerSocket method. After that, in a loop, new connections are expected and when a new connection is made a new LocalConnection will be added on the connections map variable, having as key the IP address of the node requesting the connection.

#### 4. **void stop()**

This method will close the socket for the node who was waiting for connections.

#### 5. **void openServerSocket()**

This method will open a new socket, initializing the variable serverSocket with a new instance of ServerSocket type, using as port the serverPort variable.

**_Throws_:**
PortException -> A custom exception thrown if the given port is already in use

#### 6. **int getServerPort()**

This method will return the serverPort variable

**_Returns_:**
- The serverPort variable of class


# LocalConnection Class

This class simulates a local connection created by an end-point of our application, and manages all tasks that a normal user may encounter

## Class Summary

### Constructor

##Constructor 1

**Summary**
```java
default LocalConnection(Socket clientSocket)
```

**Details**   

The constructor initializes the socket and the receiver and sender of class. 

**_Parameters_:**
-clientSocket -> The socket through which the connection will be made

**_Throws_:**
- IOException

##Constructor 2

**Summary**
```java
public LocalConnection(InetAddress address, int port)
```

**Details**   

The constructor in used only to set the socket through which the connection will be made, receiving as parameter an IP address and a port

**_Parameters_:**
- address -> The IP address used to create a new socket
- port -> The port used to create a new socket

**_Throws_:**
- IOException

### Methods

**Summary**
```java
public Path receiveFile(Path to) throws IOException
public void sendFile(Path root, Path relativePath) throws IOException
public String getName()
public String getAddress()
public void close() throws IOException 
public boolean equals(Object o)
public int hashCode()
public String toString()
```

**Details**

#### 1. **Path receiveFile(Path to)**

The method use the receiver to receive a new file and calls the receiveFile() method of the receiver

**_Parameters_:**
- to -> Path of a file

**_Returns_:**
- A path to the new received file

**_Throws_:**
- IOException

#### 2. **void sendFile(Path root, Path relativePath)**

The method use the sender to send a file through socket and calls the sendFile() method of the sender

**_Parameters_:**
- root -> The path to the root of a file
- relativePath -> The relative path to a file (the full path)

**_Throws_:**
- IOException

#### 3. **String getName()**

This is a getter just for returning the host name of the clientSocket

**_Returns_:**
- A string representing the name of the host of clientSocket

#### 4. **String getAddress()**

This is a getter just for returning the address of the clientSocket

**_Returns_:**
- A string representing the address of clientSocket's host

#### 5. **void close()**

The method is used to access and close the clientSocket

**_Throws_:**
- IOException

#### 6. **boolean equals(Object o)**

The method overrides the equals() method of class Object in order to compare two object of type LocalConnection

**_Parameters_:**
- o -> An object of generic type

**_Returns_:**
- A boolean value which is true only if the object o and the current instance of class are equal

#### 7. **int hashCode()**

The method overrides the hashCode() method of class Object in order to get a correct value of a hash code of an object of type LocalConnection. The hash is based of clientSocket local address

**_Returns_:**
- A hash code

#### 8. **String toString()**

The method overrides the toString() method of class Object in order to get a representation of an instance of type LocalConnection

**_Returns_:**
- A string representing a text representation of an instance of type LocalConnection


# ConnectionSender Class

This class is used to send a file through a socket

## Class Summary

### Constructor

**Summary**
```java
public ConnectionSender(Socket socket)
```

**Details**   

The constructor initializes the writer, receiving a socket and set the writer to write in that socket's output stream

**_Parameters_:**
- socket -> The socket through which a file was sent and received

**_Throws_:**
- IOException

### Methods

**Summary**
```java
public synchronized void sendFile(Path root, Path relative) throws IOException
```

**Details**

#### 1. **void sendFile(Path root, Path relative)**

This is the only method of class which use is to send a file as a stream of bytes through a socket

**_Parameters_:**
- root -> The path to the root of a file
- relative -> The relative path to a file (the full path)


# ConnectionReceiver Class

This class is used to receive a file which was sent through a socket

## Class Summary

### Constructor

**Summary**
```java
public ConnectionReceiver(Socket socket) 
```

**Details**   

The constructor initializes the reader, receiving a socket and set the reader to read from that socket's input stream

**_Parameters_:**
- socket -> The socket through which a file was sent and received

**_Throws_:**
- IOException

### Methods

**Summary**
```java
public synchronized Path receiveFile(Path to) throws IOException 
```

**Details**

#### 1. **Path receiveFile(Path to)**

This is the only method of class which use is to receive a file from socket and returning the new path of that file

**_Parameters_:**
- to -> The path of new received file

**_Returns_:**
- The path of a file that was read from socket

**_Throws_:**
- IOException


# Connection Interface

This interface ensures file transfer between devices connected to the LAN.

## Methods
**Summary**
```java
Path receiveFile(Path to) throws IOException;
void sendFile(Path root, Path relativePath) throws IOException;
String getName();
String getAddress();
```

**Details**

1. **Path receiveFile(Path to)**

This method is used to received a path of a file and return the new path of file after completely receiving the content of file

 **_Parameters_:**
- to -> Path of a file

**_Returns_**
- A path to the new received file

**_Throws_:**
- IOException

2. **void sendFile(Path root, Path relativePath)**

3. **String getName()**

This method is used to return the current host file of connection

**_Returns_**
- The host name

4. **String getAddress()**

This method is used to return the address of host

**_Returns_**
- Address of the host

# Broadcast Class

This is the class that performs a broadcast in our local network

## Class Summary

### Constructor

**Summary**
```java
public Broadcast(int port, int period) throws SocketException
```

**Details**   

The constructor initializes the port with a given number and set the period of time for which the messages will be sent. It is also getting al the at fixed period of time

**_Parameters_:**
- port -> A port number
- period -> A period of time in seconds

**_Throws_:**
- SocketException

### Methods

**Summary**
```java
InterfaceAddress getAvailableAddress(NetworkInterface networkInterface)
Set<InterfaceAddress> getAvailableInterfaces()
Set<InetAddress> getAddresses(int timeout, boolean async)
void close()
```

**Details**

#### 1. **InterfaceAddress getAvailableAddress(NetworkInterface networkInterface)**

This method receive a networkInterface and returns either an address interface of that network interface of which the broadcast address is not null, or null

**_Parameters_:**
- networkInterface -> A given network interface

**_Returns_:**
- An address interface that has a broadcast address, or null

#### 2. **Set<InterfaceAddress> getAvailableInterfaces()**

This method search through all active network interfaces and creates a set list of all interface addresses of that network interfaces that have an available broadcast address

**_Returns_:**
- A set of all interface addresses of a user that have an available broadcast address

#### 3. **Set<InetAddress> getAddresses(int timeout, boolean async)**

This method returns a set of addresses that can be reached from the client who is calling this method

**_Parameters_:**
- timeout -> A fixed amount of time in which a client can receive broadcast messages
- async -> This variable set if the receiving of data is done asynchronous or not

**_Returns_:**
- A set of addresses that are reachable from a client

**_Throws_:**
- SocketException
- UnknownHostException

#### 4. **void close()**

This method is used to auto close the sender variable and the executor variable

# BroadcastReceiver Class

This class implements a UDP protocol transfer in order to receive and find what addresses are reachable from the current socket

## Class Summary

### Constructor

**Summary**
```java
BroadcastReceiver(int port, int timeout, Set<InetAddress> toIgnore) throws UnknownHostException, SocketException
```

**Details**   

The constructor initializes the timeout, set a port on which the connection with the socket to be made and set a list of addresses that need to be ignored

**_Parameters_:**
- port -> The port on which the connection is made
- timeout -> The time limit for receiving new connections
- toIgnore -> A set of addresses to be ignored

**_Throws_:**
- UnknownHostException
- SocketException

### Methods

**Summary**
```java
void run();
Set<InetAddress> getAddresses();
```

**Details**

#### 1. **void run()**

This method describes what will happen when the BroadcastReceiver's start() method is called. The socket will wait for new possible connections, within a certain time limit called timeout, and adding those addresses to a set of addresses that are reachable

#### 2. **Set<InetAddress> getAddresses()**

The method is used to return all the addresses that are reachable from a socket

**_Returns_:**
- A set of addresses






# BroadcastSender Class

This class implements a UDP protocol transfer in order to send to a list of addresses a message

## Class Summary

### Constructor

**Summary**
```java
BroadcastSender(int port, List<InetAddress> sendTo) throws SocketException
```

**Details**   

The constructor initializes the sender and the list of packages, setting for each package the address and the port together with the message that will be sent

**_Parameters_:**
- port -> The port on which the connections are made
- sendTo -> A list of addresses that are being used to send a message

**_Throws_:**
- SocketException

### Methods

**Summary**
```java
void run();
void close();
```

**Details**

#### 1. **void run()**

This method describes what will happen when the BroadcastSender's start() method is called. Every package of the list of packages is sent to a certain socket destination

#### 2. **void close()**

This method is used to auto close the datagram socket variable, sender

# HandshakeException Exception

Custom exception implementing SSLHandshakeException

## Class Summary

### Constructor

**Summary**
```java
public HandshakeException(int peerID)
```

**Details**   

The method returns an exception with the text 'Handshake failed'

**_Parameters_:**
- peerID -> The ID of a client which fails to connect

# HandshakeException Exception

Custom exception implementing SSLHandshakeException

## Class Summary

### Constructor

**Summary**
```java
public HandshakeException(int peerID)
```

**Details**   

The method returns an exception with the text 'Handshake failed'

**_Parameters_:**
- peerID -> The ID of a client which fails to connect

# PeerAlreadyConnected Exception

Custom named exception implementing AlreadyConnectedException

## Class Summary

### Constructor

# PeerDisconnectedException Exception

Custom named exception defining an Exception

## Class Summary

### Constructor

**Summary**
```java
PeerDisconnectedException(int peerId)
PeerDisconnectedException(String peerIP)
```

**Details**   

These methods throws an exception with the text 'Peer with id/ip: 'peerID'/'peepIP' disconnected'

**_Parameters_:**
- peerID -> The ID of a client
- peerIP -> The IP address of a client

# PortException Exception

Custom named exception implementing BindException

## Class Summary

### Constructor

**Summary**
```java
PortException(int port)
```

**Details**   

This method throws an exception with the text 'Connection failed, port 'port' already in use'

**_Parameters_:**
- port - A port value
