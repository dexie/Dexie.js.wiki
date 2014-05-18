### Interface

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

Interface to implement for enabling syncronization with a remote database server. The remote database server may be SQL- or NOSQL based as long as it is capable of storing JSON compliant objects into some kind of object stores and reference them by a primary key.

The server must also be revision- and changes aware. This is something that for many databases needs to be implemented by a REST- or WebSocket gateway between the client and the backend database. The gateway can act as a controller and make sure any changes are registered in the 'changes' table and that the API provides a sync() method to interchange changes between client and server.

An example of an ISyncProtocol instance is found in https://github.com/dfahlander/Dexie.js/tree/master/samples/remote-sync/Dexie.Syncable.js

Implementors of ISyncProtocol may be independant on any framework. There are no dependencies to Dexie.js or Dexie.Syncable.js. Likewise, consumers of ISyncProtocol instance must not be just Dexie.Syncable, but could be used in other frameworks as well.

Some assumptions are made upon how the database is structured though. We assume that:
 * Databases has 1..N tables. (For NOSQL databases without tables, this also works since it could be considered a db with a single table.)
 * Each table has a primary key.
 * The primary key is a UUID of some kind since auto-incremented primary keys are not suitable for syncronization (auto-incremented key would work but changes of conflicts would increase on create).
 * A database record is a JSON compatible object.
 * Always assume that the client may send the same set of changes twice. For example if client sent changes that server stored, but network went down before client got the ack from server, the client may try resending same set of changes again. This means that the same Object Create change may be sent twice etc.
 * The implementation must not fail if trying to create an object with the same key twice, or delete an object with a key that does not exist.
 * Client and server must resolve conflicts in such way that the result on both sides are equal.
 * Since a server is the point of the most up-to-date database, conflicts should be resolved by prefering server changes over client changes. This makes it predestinable for client that the more often the client syncs, the more chance to prohibit conflicts.

### Parameters

#### context : [IPersistedContext](Dexie.Syncable.IPersistedContext)
A context that the implementation may use for storing persistent state bound to the local database. See IPersistedContext. The same context instance will be given for all calls to sync() as long as the URL is the same. If calling context.save(), all properties stored on the context will be persisted in an internal table contained by the same database that is being synced. Context instance is also cached in memory and will not be reloaded from database during the application session.

#### url : String
URL of the remote node to establish a continous sync with.

#### options : Object
Information needed in order to interact with server. Example of options are timeout settings, poll intervals, authentication credentials, etc. The options are implementation specific.

#### changes : Array&lt;[IDatabaseChange](Dexie.Syncable.IDatabaseChange)&gt;
Local changes to sync to remote node. This array will contain changes that has occured locally since last sync. If this is the initial sync, framework will want to upload the entire local database to the server. If initial sync or if having been offline for a while, local database might contain much changes to send. Of those reasons, it is not guaranteed that ALL client changes are delivered in this first call to sync(). If number of changes are 'enormous', the framework may choose to only apply a first chunk of changes and when onSuccess() is called by your implementation, framework will send the remaining changes by calling sync() again, or continuation.react depending on the continuation method given in the call to onSuccess().

The argument 'partial' will tell whether all changes are sent or if it is only a partial change set. See parameter 'partial'. Note that if partial = true, your server should queue the changes and not commit them yet but wait until all changes have been sent (partial = false).

#### context

#### context

#### context

#### context
