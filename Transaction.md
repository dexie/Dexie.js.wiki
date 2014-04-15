Represents a database transaction (IDBTransaction)

### Construction

A Transaction instance is sent as a callback parameter in the following methods:

* [Dexie.transaction()](Dexie.transaction())
* [Dexie.on.populate](Dexie.on.populate)
* [Version.upgrade()](Version.upgrade())

### Properties

#### mode : String
"readonly" or "readwrite"

#### storeNames : Array<String>
Array of object store names that the Transaction can access. The list depends on which tables where given to [Dexie.transaction()](Dexie.transaction()) when starting the transaction. For upgrade transactions, all object stores will be present in this list.

#### idbtrans : IDBTransaction
Backend IDB transaction object.

### Events

#### [complete()](Transaction.on("complete"))
Shortcut to [on("complete")](Transaction.on("complete"))

#### [error()](Transaction.on("error"))
Shortcut to [on("error")](Transaction.on("error"))

#### [on("abort")](Transaction.on("abort"))
Triggered when transaction is aborted.

#### [on("complete")](Transaction.on("complete"))
Triggered when transaction has been committed.

#### [on("error")](Transaction.on("error"))
Triggered when transaction has failed.

### Methods

#### [abort()](Transaction.abort)
Abort the transaction.

#### [table()](Transaction.table)
Get a [Table](Table) or [WriteableTable](WriteableTable) instance representing one of your object stores specified in [Dexie.version](Dexie.version). [Table](Table) is returned if the transaction was opened in "r" (readonly) mode. [WriteableTable](WriteableTable) will be returned if the transaction was opened in "rw" (readwrite) mode. If transaction is a versionchange transaction (happens only in your registered upgraders and callbacks to on("populate"), the returned instance will be [WriteableTable](WriteableTable).

### See Also

#### [Dexie.transaction()](Dexie.transaction())

#### [Dexie.on.populate](Dexie.on.populate)

#### [Version.upgrade()](Version.upgrade())

