Represents a database transaction (IDBTransaction)

### Methods

#### [on()](Transaction.on)
Subscribe to events

#### [abort()](Transaction.abort)
Abort transaction

#### [table()](Transaction.table)
Get a [Table](Table) or [WriteableTable](WriteableTable) instance representing one of your object stores specified in [Dexie.version](Dexie.version). [Table](Table) is returned if the transaction was opened in "r" (readonly) mode. [WriteableTable](WriteableTable) will be returned if the transaction was opened in "rw" (readwrite) mode. If transaction is a versionchange transaction (happens only in your registered upgraders and callbacks to on("populate"), the returned instance will be [WriteableTable](WriteableTable).

#### [transaction.&lt;table-name&gt;](Transaction.table-shortcut)
Shortcut for accessing your [Table](Table) or [WriteableTable](WriteableTable) instance with current transaction.

### See Also

#### 