### Syntax

    db.syncable.connect (protocolName, url, options);

### Parameters

<table>
<tr><td width=200>protocolName : String</td><td>Name of protocol. An Implementation of [ISyncProtocol](Dexie.Syncable.ISyncProtocol) must have been registered using [Dexie.Syncable.registerProtocol()](Dexie.Syncable.registerProtocol())</td></tr>
<tr><td>url : String</td><td>URL to connect to</td></tr>
<tr><td>options : Object</td><td>Options that the registered protocol can handle. Options are specific to each ISyncProtocol implementation</td></tr>
</table>

### Return Value

[Promise](Promise)

### Description

Connect to given URL using given protocol and options. Returned Promise will resolve when [sync-protocol](Dexie.Syncable.ISyncProtocol) has called its [onSuccess()](Dexie.Syncable.ISyncProtocol#onsuccess--function-continuation) callback.

