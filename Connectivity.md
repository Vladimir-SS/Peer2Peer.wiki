This is the Connectivity Wiki page for the project. Here you can find a documentation for every used class in the project.

# Peer Class

This class keeps a track of all connections made in my network. Each client and server will use this class in order to make a connection to each other.

**IMPORTANT: THIS CLASS IS SUBJECT TO CHANGE!**

## Class Header

### Imports:

```java
import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.ArrayList;
import java.util.List;
```

### Header:

```java
public class Peer
```

## Class Summary

### Attributes:

**Summary**
```java
protected int port;
protected ServerSocket serverSocket;
List<Connection> connections = new ArrayList<>();
```

**Details for each attribute**

1. port
```java
protected int port;
```
This variable keeps a number which represents the port to which each connection will be made.

2. serverSocket
```java
protected ServerSocket serverSocket;
```
This variable is used by every node in my network which wants to share or receive a file. The variable create a socket on the port describe above.

3. connections
```java
List<Connection> connections = new ArrayList<>();
```
This is a list contains all created connections between different nodes in the network.

### Constructor:

**Summary**
```java
public Peer(int port) throws IOException
```

**Details**   

Ading to the variable *port* a port sent as a parameter. Also, creates a serverSocket on the sent port.

### Methods:

**Summary**
```java
public Connection incomingFile()
public void waitingConnection()
public void connectDevice(int deviceNumber) throws IOException
public Connection get(int index)
```

**Details**

1. **incomingFile()**

This method will search every active connection in the connections list and will wait until a connection is receiving a file. Between every complete iteration of the connections list, there is a waiting time of one second before starting again to look for a connection which is receiving a file. In case if a connection is receiving a valid file, the method returns the connection. If no connection can be found until a error occur, the method returns null.

**_Returns_**
- a connection which is receiving a file from another connection
- null if no connection can be found

2. **waitingConnection**

This method will accept in a variable of Socket type, called clientSocket, a connection from another socket, the serverSocket attribute of the class. After a successfully "hand shake" a new LocalConnection will be added to the connections list. This new connection will have as socket the clientSocket variable

3. **connectDevice(int deviceNumber)**

This method will add in the connections list a new LocalConnection, having a socket on the port given by the port variable of the class and using the address "192.168.1." to which it will be added deviceNumber parameter, creating a new address for each new connected device.

**_Parameters_:**
- deviceNumber -> the current number of the new device added in my network

**_Throws_:**
- IOException -> this is thrown if no connection can be realised at the given address

4. **Connection get(int index)**

The method will get the connection located at the index position in the connections list.

**_Parameters_:**
- index -> the index of a connection in the connections list

**_Returns_**
- a connection


# Connection Interface
This interface ensures file transfer between devices connected to the LAN.

**IMPORTANT: THIS INTERFACE IS SUBJECT TO CHANGE!**

## Interface Header
### Imports
```jave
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