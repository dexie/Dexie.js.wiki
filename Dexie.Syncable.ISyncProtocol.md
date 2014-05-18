interface **ISyncProtocol** {<br/>
&emsp;sync (<br/>
&emsp;&emsp;**[IPersistedContext](Dexie.Syncable.IPersistedContext)** [context](#context--ipersistedcontext),<br/>
&emsp;&emsp;**String** url,<br/>
&emsp;&emsp;**Object** options,<br/>
&emsp;&emsp;**Array&lt;[IDatabaseChange](Dexie.Syncable.IDatabaseChange)&gt;** changes,<br/>
&emsp;&emsp;**any** baseRevision,<br/>
&emsp;&emsp;**Boolean** partial,<br/>
&emsp;&emsp;**any** syncedRevision,<br/>
&emsp;&emsp;**Function** applyRemoteChanges,<br/>
&emsp;&emsp;**Function** onChangesAccepted,<br/>
&emsp;&emsp;**Function** onSuccess,<br/>
&emsp;&emsp;**Function** onError,<br/>
&emsp;);<br/>
};

### Description

### Parameters

#### context : [IPersistedContext](Dexie.Syncable.IPersistedContext)
A context that the implementation may use for storing persistent state bound to the local database. See IPersistedContext. The same context instance will be given for all calls to sync() as long as the URL is the same. If calling context.save(), all properties stored on the context will be persisted in an internal table contained by the same database that is being synced. Context instance is also cached in memory and will not be reloaded from database during the application session.

#### context

#### context

#### context

#### context

#### context

#### context

#### context
