### Syntax

    Dexie.Syncable.registerSyncProtocol (name, protocolInstance);

### Parameters

<table>
<tr>name : String<td></td><td>Name of your protocol</td></tr>
<tr>protocolInstance : <a href="Dexie.Syncable.ISyncProtocol">ISyncProtocol</a><td></td><td>Protocol Implementation</td></tr>
</table>

### Remarks

Register a syncronization protocol that adapts Dexie.Syncable to your server and database type.
