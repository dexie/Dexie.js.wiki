### Syntax

    trans.table(nameName)

### Return Type

[Table](Table) or [WriteableTable](WriteableTable)

### Description
Get a [Table](Table) or [WriteableTable](WriteableTable) instance representing one of your object stores specified in [Dexie.version](Dexie.version). [Table](Table) is returned if the transaction was opened in "r" (readonly) mode. [WriteableTable](WriteableTable) will be returned if the transaction was opened in "rw" (readwrite) mode. If transaction is a versionchange transaction (happens only in your registered upgraders and callbacks to on("populate"), the returned instance will be [WriteableTable](WriteableTable).

