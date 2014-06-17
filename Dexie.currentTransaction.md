_Since 0.9.8_

### Syntax

    var trans = Dexie.currentTransaction

### Type

[Transaction](Transaction)

### Description

If accessed from within a [transaction scope](Dexie.transaction()), this property will contain the [Transaction](Transaction) object currently executing. If not within a [transaction scope](Dexie.transaction()) scope, this property will be null.

