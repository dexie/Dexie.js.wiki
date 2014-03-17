## [Dexie](Dexie)
#### [version(verNo)](Dexie.version)
Specify the database schema (object stores and indexes) for a certain version.

#### [on()](Dexie.on)
Subscribe to events

#### [ready()](Dexie.ready)
Subscribe to the ready event.

#### [error()](Dexie.error)
Subscribe to the error event.

#### [open()](Dexie.open)
Open database and make it start functioning.

#### [transaction()](Dexie.transaction)
Start a database transaction

#### [close()](Dexie.close)
Close the database

#### [delete()](Dexie.delete)
Delete the database

## [Transaction](Transaction)

#### [on()](Transaction.on)
Subscribe to events

#### [complete()](Transaction.complete)
Subscribe to the complete event

#### [error()](Transaction.error)
Subscribe to the error event

#### [abort()](Transaction.abort)
Abort transaction

#### [table()](Transaction.table)
Get a [Table](Table) instance representing one of your object stores specified in [Dexie.version](Dexie.version)

#### [(table-name)](Transaction.table-shortcut)
Shortcut for accessing your [Table](Table) instance without the need to call [Transaction.table()](Transaction.table)

## [Table](Table)

