```typescript

File{
    "name": String;
    "modified": long;
}

Directory{
    "directories": Directory[];
    "files": File[];
}

Request{
    "root": Directory;
    "path": String;
    "action": Sync|Fetch|Delete;
}
```
***

## Actions
They model the interactions between connected devices.
Every device can receive three different requests from another device; each can target the entire shared folder (root), a subfolder or even a single file:
* ### Fetch
   <p> The receiving device will compare it's own files to the ones of the sender, and then it will send all new(er) files from the specified location back to the device that sent the request.</p>

* ###  Sync
<p>
    The receiving device will initially treat this request as a "Fetch" request. After that, it will then send a similar "Fetch" request back to the initial sender.
</p>

* ### Delete
<p>
    The receiving device will delete all files from a specified location.
</p>

***
## Action modelling
When it is sent to a peer, each request file follows a specific template:
``` json
{
    "root":{
    },
    "action": ,
    "rootPath": 
}
```
* **root**: contains subdirectories and files;
* **action**: the name of the action to be performed by the receiver;
* **rootPath**: the targeted folder/subdirectory. If the entire synchronized folder is targeted, it's value will be "".

### Example (for fetching a single file):
```json
{
    "root":{
        "directories": {},
        "files": {
            "": "dateOfLastModification"
        }
    },
    "action": "Fetch",
    "rootPath": "pathToFile"
}
```