Enables two-way synchronization with remote database of any kind.

_NOTE: This addon is still under development and API is not yet implemented fully (as of 2014-05-18)_

### Tutorial

#### 1. Include Required Sources
In your HTML, make sure to include Dexie.js, Dexie.Observable.js, Dexie.Syncable.js and an implementation of ISyncProtocol

    <html><head>
        <script src="Dexie.js"></script>
        <script src="Dexie.Observable.js"></script>
        <script src="Dexie.Syncable.js"></script>
        <script src="WebSocketSyncProtocol.js"></script> <!-- Example implementation of ISyncProtocol -->
        ...
    </head><body>
    </body></html>

#### 2. Use UUID based Primary Keys ($$)
Two way replication requires not to use auto-incremented keys if any sync node should be able to create objects no matter offline or online. Dexie.Syncable comes with a new syntax when defining your store schemas: the double-dollar prefix ($$). Similary to the ++ prefix in Dexie (meaining auto-incremented primary key), the double-dollar prefix means that the key will be given a universally unique identifier (UUID), in string format (For example "9cc6768c-358b-4d21-ac4d-58cc0fddd2d6").

    var db = new Dexie("MySyncedDB");
    db.version(1).stores({
        friends: "$$oid,name,shoeSize",
        pets: "$$oid,name,kind"
    });

#### 3. Connect to Server
You must specify the URL of the server you want to keep in-sync with. This has to be done once in the entire database life-time, but doing it on every startup is ok as well, since it wont affect already connected URLs.

    // This example uses the WebSocketSyncProtocol included in earlier steps.
    db.syncable.connect ("websocket", "https://syncserver.com/sync");
    db.syncable.on('statusChanged', function (url, newStatus) {
        console.log ("Sync Status changed: " + Dexie.Syncable.StatusTexts[newStatus]);
    });

#### 4. Use Your Database
Query and modify your database as if it was a simple Dexie instance. Any changes will be replicated to server and and change on server or other window will replicate back to you.

    db.transaction('rw', db.friends, function (friends) {
        friends.add({name: "Arne", shoeSize: 47});
        friends.where(shoeSize).above(40).each(function (friend) {
            console.log("Friend with shoeSize over 40: " + friend.name);
        });
    });

_NOTE: Transactions only provide the Atomicity part of the [ACID](http://en.wikipedia.org/wiki/ACID) properties when using 2-way syncronization. This is due to that the syncronization phase may result in that another change could override the changes. However, it's still meaningfull to use the transaction() since method for atomicity. Atomicity is guaranteed not only locally but also when synced to the server, meaning that a part of the changes will never commit on the server until all changes from the transaction has been synced. In practice, you cannot increment a counter in the database (for example) and expect it to be consistent, but you can be guaranteed that if you add a sequence of objects, all or none of them will replicate._

### API Reference

#### Static Members

##### [Dexie.Syncable.registerSyncProtocol()](Dexie.Syncable.registerSyncProtocol())
Define how to replicate changes with your type of server.

##### [Dexie.Syncable.Statuses](Dexie.Syncable.Statuses)
Enum of possible sync statuses, such as OFFLINE, CONNECTING, ONLINE and ERROR.

##### [Dexie.Syncable.StatusTexts](Dexie.Syncable.StatusTexts)
Text lookup for status numbers

#### Non-Static Members

##### [db.syncable.connect()](db.syncable.connect())
Create a presistend a two-way sync connection with given URL.

##### [db.syncable.disconnect()](db.syncable.disconnect())
Stop syncing with given URL but keep revision states until next connect.

##### [db.syncable.delete()](db.syncable.delete())
Delete all states and change queue for given URL 

##### [db.syncable.on('statusChanged')](db.syncable.on('statusChanged'))
Event triggered when sync status changes.

##### [db.syncable.setFilter()](db.syncable.setFilter())
Ignore certain objects from being synced defined by given filter.

##### [db.syncable.getStatus()](db.syncable.getStatus())
Get sync status for given URL.


### Source

[Dexie.Syncable.js](https://github.com/dfahlander/Dexie.js/blob/master/addons/Dexie.Syncable/Dexie.Syncable.js)

### Dependency Tree

 * Dexie.Syncable.js
   * [Dexie.Observable.js](Dexie.Observable.js)
     * [Dexie.js](Dexie.js)
   * [ISyncProtocol](https://github.com/dfahlander/Dexie.js/blob/master/addons/Dexie.Syncable/Dexie.Syncable.SyncProtocolAPI.js)
 
### Description

Dexie.Syncable enables syncronization with a remote database (of almost any kind). It has it's own API [ISyncProtocol](https://github.com/dfahlander/Dexie.js/blob/master/addons/Dexie.Syncable/Dexie.Syncable.SyncProtocolAPI.js). The [ISyncProtocol API](https://github.com/dfahlander/Dexie.js/blob/master/addons/Dexie.Syncable/Dexie.Syncable.SyncProtocolAPI.js) is pretty straight-forward to implement. The implementation of that API defines how client- and server- changes are transported between local and remote nodes. The API support both poll-patterns (such as ajax calls) and direct reaction pattern (such as WebSocket or long-polling methods). See samples below for each pattern.

### Sample ISyncProtocol Implementations
 * [WebSocketSyncProtocol.js](https://github.com/dfahlander/Dexie.js/blob/master/samples/remote-sync/websocket/WebSocketSyncProtocol.js)
 * [AjaxSyncProtocol.js](https://github.com/dfahlander/Dexie.js/blob/master/samples/remote-sync/ajax/AjaxSyncProtocol.js)

### Sample Sync Servers
 * [WebSocketSyncServer.js](https://github.com/dfahlander/Dexie.js/blob/master/samples/remote-sync/websocket/WebSocketSyncServer.js)

