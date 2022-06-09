# Exceptions
**BadSyncDirectory**

**DeviceNotFound**
# Sync
### ActionHandler
### ConnectivityResident

The class responsible for the communication between two devices which is established by sending actions: fetch, sync and delete.

**Class Summary**

**Constructor**

```java
public ConnectivityResident(int port, Path directory) throws BadSyncDirectory, PortUnreachableException, SocketException
```

**Methods**

* **Summary**
```java
public void setDirectory(Path directory) throws BadSyncDirectory
public void setPort(int port) throws PortUnreachableException, SocketException
private void actionFiles(int index, TreeActionsEnum action, Path... subPath) throws DeviceNotFound, IOException
public void fetchFiles(int index, Path... subPath) throws DeviceNotFound, IOException
public void syncFiles(int index, Path... subPath) throws DeviceNotFound, IOException
public void deleteFiles(int index, Path... subPath) throws DeviceNotFound, IOException
public List<Device> findNewDevices() throws BroadcastFailedException
public List<Device> getConnectedDevices()
public void connectTo(int index) throws DeviceNotFound, DeviceAlreadyConnectedException, IOException
```
* **Details**


**1. public void setDirectory(Path directory) throws BadSyncDirectory**

This method is used to set the direcorty that will store and receive the files the user wishes to syncronize between devices.

**_Parameters_**: 

* directory -> The path for the directory used to store the files destined to be syncronized.

**_Throws_**: 

* BadSyncDirectory -> Inaccesible directory.


**2. public void setPort(int port) throws PortUnreachableException, SocketException**

This method is used to set the port for the connection.

**_Parameters_**: 
* port -> The port given for establishing the connection.

**_Throws_**: 

* PortUnreachableException -> The port is not available for connection.
* SocketException -> Standard socket exception.

**3. private void actionFiles(int index, TreeActionsEnum action, Path... subPath) throws DeviceNotFound, IOException**

This method is used to send an action request to a specified device.

**_Parameters_**: 

* index -> The position where the desired device is found in the list of last searched connected devices.
* action -> The type of action to be send.
* subPath -> The path to specific files.

**_Throws_**: 

* DeviceNotFound -> The device at the given index was not found.
* IOException

**4. public void fetchFiles(int index, Path... subPath) throws DeviceNotFound, IOException**

This method is used to invoke the method that will send the fetch action.

**_Parameters_**: 

* index -> The position where the desired device is found in the list of last searched connected devices.
* subPath -> The path to specific files.

**_Throws_**: 

* DeviceNotFound -> The device at the given index was not found.
* IOException

**5. public void syncFiles(int index, Path... subPath) throws DeviceNotFound, IOException**

This method is used to invoke the method that will send the sync action.

**_Parameters_**: 

* index -> The position where the desired device is found in the list of last searched connected devices.
* subPath -> The path to specific files.

**_Throws_**: 

* DeviceNotFound -> The device at the given index was not found.
* IOException

**6. public void deleteFiles(int index, Path... subPath) throws DeviceNotFound, IOException**

This method is used to invoke the method that will send the delete action.

**_Parameters_**: 

* index -> The position where the desired device is found in the list of last searched connected devices.
* subPath -> The path to specific files.

**_Throws_**: 

* DeviceNotFound -> The device at the given index was not found.
* IOException

**7. public List<Device> findNewDevices() throws BroadcastFailedException**

This method is used to obtain a list of recently connected devices.

**_Returns_**: 

* The list of connected devices.

**_Throws_**: 

* BroadcastFailedException -> Could not get information through the connection.

**8. public List<Device> getConnectedDevices()**

This method is used when the list of connected devices is needed.

**_Returns_**: 

* The list of connected devices.

**9. public void connectTo(int index) throws DeviceNotFound, DeviceAlreadyConnectedException, IOException**

The method used when user wants to establish a connection between the current device and another connected device.

**_Parameters_**: 

* index -> The position where the desired device is found in the list of last searched connected devices.

**_Throws_**: 

* DeviceNotFound -> The device at the given index was not found.
* DeviceAlreadyConnectedException -> A connection between the devices already exists.
* IOException

### Device
### PeerManager
### UpcomingFileThread
# Tree
## Actions
### DeleteDeal
### PushDeal
### TreeActionsEnum
### TreeDeal
## FileSystemTree
## TreeDirectory
## WildcardTreeDirectory
# SynchronizedDirectory
# FileListener
# ListenerThread
