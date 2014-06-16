NOTE: This is an experimental method that may replace [Dexie.transaction()](Dexie.transaction()) in a future version. The difference from [Dexie.transaction()](Dexie.transaction()) is that with this method, you will alwas do db.[table] to access a [Table](Table) instance. With [Dexie.transaction()](Dexie.transaction()) you have to use [Table](Table) instance provided as arguments to your callback.

### Syntax

    db.transact(mode, table(s), callback);

### Return Value

[Promise](Promise) Will resolve when the transaction completes with the return value of the callback, or undefined if no such return value is provided. Will reject if transaction is aborted.

### Description

Starts a transaction.

### Sample

    var db = new Dexie("TestDB");
    db.version(1).stores({
    db.transact('rw', db.friends, db