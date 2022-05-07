This is the Connectivity Wiki page for the project. Here you can find a documentation for every used class in the project.

# Peer Class

This class keeps a track of all connections made in my network. Each client and server will use this class in order to make a connection to each other.

**IMPORTANT: THIS CLASS IS SUBJECT TO CHANGE!**

## Class Header

### Imports

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.InetAddress;
import java.net.Socket;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
```

### Header

```java
public class Peer
```

## Class Summary

### Attributes

**Summary**
```java
protected int port;
private ConnectionsManager connectionsManager = null;
```

**Details for each attribute**

#### 1. port
```java
protected int port;
```
This variable keeps a number which represents the port to which each connection will be made.

#### 2. connectionsManager
```java
private ConnectionsManager connectionsManager = null;
```
This variable is used by every node in my network which wants to share or receive a file. The variable is of type *ConnectionsManager* and keeps a track of each connection made by a node.

### Constructor

**Summary**
```java
public Peer(int port) throws IOException
```

**Details**   

Ading to the variable *port* a port sent as a parameter. Also, it's starts his connectionsManager variable to keep a track of all connections made by a node.

### Methods

**Summary**
```java
private void startConnectionsManager()
public List<String> getDevices() throws InterruptedException, IOException
private List<String> getIPsUsingPing() throws InterruptedException
public synchronized void checkActiveConnections()
public Connection incomingFile()
public void connectDevice(String deviceIP, int devicePort) throws IOException
public Connection get(String ip)
```

**Details**

#### 1. **startConnectionsManager()**

This method will create a connectionsManager variable listening to the same port as the node. After that it's creating a new thread for this new connection in order to keep a track of all future connections made by this node.

#### 2. **getDevices()**

This method will simply return the list of strings created by the method **getIPsUsingPing**.

**_Throws_:**
- InterruptedException
- IOException

**_Returns_:**
- a list of strings created by **getIPsUsingPing** method

#### 3. **getIPsUsingPing()**

This method will create a list of all IP addresses that can be reach from a node. The method will check all 255 posible connections and if a connection can be created in under 5 seconds, the IP address of the node at the other end of the connection will be added to the list. For all 255 posible connections is created a thread in order to speed up the process.

**_Throws_:**
- InterruptedException

**_Returns_:**
- a list of strings contained all the IP addresses that are reachable from a node

#### 4. **checkActiveConnections()**

This method will use the connectionsManager variable and will print the name of every node that is connected to the port that is calling the method.

#### 5. **incomingFile()**

This method will search every active connection in the connectionsManager list and will wait until a connection is receiving a file. Between every complete iteration of the connections list, there is a waiting time of one second before starting again to look for a connection which is receiving a file. In case if a connection is receiving a valid file, the method returns the connection. If no connection can be found until a error occur, the method returns null.

**_Returns_:**
- a connection which is receiving a file from another connection
- null if no connection can be found

#### 6. **connectDevice(String deviceIP, int devicePort)**

This method will add in the connections list of the variable connectionsManager a new LocalConnection, having a socket on the port given by the devicePort parameter and using the address given by deviceIP parameter. This new connection name will be her IP address.

**_Parameters_:**
- deviceIP -> the IP address of the device that is trying to connect
- devicePort -> the port on which the device is trying to connect

**_Throws_:**
- IOException

#### 7. **get(String ip)**

The method will get the connection with the IP address *ip* from the connections list of connectionsManager variable.

**_Parameters_:**
- ip -> the IP address of a connection in the connections list of connectionsManager variable

**_Returns_:**
- a connection



# ConnectionsManager Class

This class keeps a track of all connections that are accepted by a node, managing them.

**IMPORTANT: THIS CLASS IS SUBJECT TO CHANGE!**

## Class Header

### Imports

```java
import java.net.ServerSocket;
import java.io.IOException;
import java.net.Socket;
import java.util.HashMap;
import java.util.Map;
```

### Header

```java
public class ConnectionsManager implements Runnable
```

## Class Summary

### Attributes

**Summary**
```java
private static volatile ConnectionsManager instance = null;
protected int serverPort = 8080;
protected ServerSocket serverSocket = null;
protected boolean isStopped = false;
protected Thread runningThread = null;
protected Map<String,Connection> connections = new HashMap<>();
```

**Details for each attribute**

#### 1. instance
```java
private static volatile ConnectionsManager instance = null;
```
This is private variable used as a inner instace of class and ensures the existence of a single instace of the class at any given moment. The default value of this instance is null.

#### 2. serverPort
```java
protected int serverPort = 8080;
```
This variable represents the port on which the connection is made. The default value of port is 8080.

#### 3. serverSocket
```java
protected ServerSocket serverSocket = null;
```
This variable represents the socket used by the connection. The default value of socket is null.

#### 4. isStopped
```java
protected boolean isStopped = false;
```
This variable is used by the thread which is accepting new connections. While this variable has the value of *false* the thread is keep looking for new posible connections.

#### 5. runningThread
```java
protected Thread runningThread = null;
```
This variable is used to store the thread that is used by the class in order to accept new connections.

#### 6. connections
```java
protected Map<String,Connection> connections = new HashMap<>();
```
This variable keeps a track of all connections that are realised for a certain client address.

### Constructor

**Summary**
```java
private ConnectionsManager(int port)
```

**Details**   

This constructor will simply set the variable *serverPort* to the value of parameter *port*.

### Methods

**Summary**
```java
protected static ConnectionsManager getInstance(int port)
public void run()
private synchronized boolean isStopped()
public synchronized void stop()
private void openServerSocket()
```

**Details**

#### 1. **getInstance(int port)**

This method will return an istance of class. If the variable *instance* of class is null both locally and as well as in all the threads that use the class then the *instance* variable is initialized as a new instance of class, calling the constructor with the parameter *port*.

**_Parameters_:**
- port -> the port used to create a new instace of ConnectionsManager class 

**_Returns_:**
- an instance of ConnectionsManager class

#### 2. **run()**

This method override the *run* method of the Runnable interface. Every new thread calling a instace of this class will use the code write in this method.  At the beginning of method the variable *runningThread* is initialized with the value of the thread that is currently running the method and a new socket is open, calling the *openServerSocket* method. After that, in a loop, new connections are expected and when a new connection is made a new *LocalConnection* will be added on the *connections* map variable, having as key the IP address of the node requesting the connection.

#### 3. **isStopped()**

This method will return the value of variable *isStopped*. If the returned value is false the thread is still looking for new posible connections.

**_Returns_:**
- the value of *isStopped* variable

#### 4. **stop()**

This method will stop the thread, changing the value of *isStopped* variable to true and closing the socket for the node who was waiting for connections.

#### 5. **openServerSocket()**

This method will open a new socket, initializing the variable *serverSocket* with a new instance of ServerSocket type, using as port the *serverPort* variable.



# Connection Interface
This interface ensures file transfer between devices connected to the LAN.

**IMPORTANT: THIS INTERFACE IS SUBJECT TO CHANGE!**

## Interface Header
### Imports
```java
import java.io.IOException;
import java.io.InputStream;
import java.io.OutputStream;
```

### Header:
```java
public interface Connection
```

### Methods
**Summary**
```java
String getNameIncomingFile();
void receiveFile(String fileName);
void sendFile(String fileName);
```

**Details**

1. **getNameIncomingFile()**
 
**_Returns_**

> A string with the name of incoming file.

2. **receiveFile(String fileName)**

This method ensures the receiving the file provided by **_fileName_** parameter from the other device of the connection.

3. **sendFile(String fileName)**

This method ensures the sending of the file provided by **_fileName_** parameter to the other device of the connection.

#UML
```mermaid
classDiagram
class Peer:::peer{
	+ConnectionsManager connectionsManager
	+int port
	+Peer(int)
	-startConnectionsManager() void  
	+get(String) Connection  
	-getIPsUsingPing() List~String~  
	+incomingFile() Connection  
	+connectDevice(String, int) void  
	+checkActiveConnections() void  
	+getDevices() List<String>  
	-getIPsUsingCMD() List~String~
}
class Connection{
	<<interface>>
	+setName(String) void
	+receiveFile(FileOutputStream) void
	+getNameIncomingFile() FileOutputStream
	+sendFile(String) void
	+getName() String
}
class LocalConnection{
	+String name  
	#Socket clientSocket  
	+OutputStream write  
	+InputStream reader
	+LocalConnection(Socket)  
	+receiveFile(FileOutputStream) void  
	+getName() String  
	+sendFile(String) void  
	-writeToFile(FileOutputStream, byte[]) void  
	-createFile(String) FileOutputStream  
	+setName(String) void  
	+getNameIncomingFile () FileOutputStream
}
class Runnable{
	<<interface>>
}
class ConnectionsManager {
	#int ServerPort
	#boolean isStopped
	#Map~String, Connection~ connections
	#Thread runningThread
	-ConnectionsManager instance
	-ConnectionsManager(int)
	+run() void
	#getInstance(int) ConnectionsManager
	-isStopped() boolean
	+stop() void
	-openServerSocket() void
}

Runnable <|-- ConnectionsManager : implements
Connection  <|-- LocalConnection : implements

```
