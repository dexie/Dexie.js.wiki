Enables two-way synchronization with remote database of any kind.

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

