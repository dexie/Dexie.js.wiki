Enables two-way synchronization with remote database of any kind.

_NOTE: This addon is still under development and API is not yet implemented fully (as of 2014-05-18)_

### Tutorial

#### 1. Include Required Sources
In your HTML, make sure to include Dexie.js, Dexie.Observable.js, Dexie.Syncable.js and an implementation of ISyncProtocol

    <html>
    </html>

### API Reference

#### [Dexie.Syncable.registerSyncProtocol()](Dexie.Syncable.registerSyncProtocol())
Define how to replicate changes with your type of server.

#### [db.syncable.connect()](db.syncable.connect())
Create a presistend a two-way sync connection with given URL.

#### [db.syncable.disconnect](db.syncable.disconnect)
Stop syncing with given URL but keep revision states until next connect.

#### [db.syncable.delete()](db.syncable.delete())
Delete all states and change queue for given URL 

#### [db.syncable.on('statusChanged')](db.syncable.on('statusChanged'))
Event triggered when sync status changes.

#### [db.syncable.setFilter()](db.syncable.setFilter())
Ignore certain objects from being synced defined by given filter.

#### [db.syncable.getStatus()](db.syncable.getStatus())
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

