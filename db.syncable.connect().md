### Syntax

    db.syncable.connect (protocolName, url, options);

### Return Value

[Promise](Promise)

### Description

Connect to given URL using given protocol and options. Returned Promise will resolve when [sync-protocol](Dexie.Syncable.ISyncProtocol) has called its [onSuccess()](Dexie.Syncable.ISyncProtocol#onsuccess--function-continuation) callback.

