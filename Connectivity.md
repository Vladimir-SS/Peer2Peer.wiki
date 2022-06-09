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

####e 6. **int getServerPort()**

This method will return the serverPort variable

**_Throws_:**
PortException -> A custom exception thrown if the given port is already in use

The serverPort variable of class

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