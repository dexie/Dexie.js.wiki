*since v.1.3.3*

```js
class DexieError extends Error {}
```
Acts as the base class for exceptions that can be returned in rejected Dexie promises.

### Inheritance Hierarchy

* [Error](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error)
  * [SyntaxError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SyntaxError)
  * [TypeError](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError)
  * Dexie.DexieError
    * [Dexie.ModifyError](Dexie.ModifyError)
    * [Dexie.OpenFailedError](Dexie.OpenFailedError)
    * [Dexie.VersionChangeError](Dexie.VersionChangeError)
    * [Dexie.SchemaError](Dexie.SchemaError)
    * [Dexie.UpgradeError](Dexie.UpgradeError)
    * [Dexie.InvalidTableError](Dexie.InvalidTableError)
    * [Dexie.MissingAPIError](Dexie.MissingAPIError)
    * [Dexie.NoSuchDatabaseError](Dexie.NoSuchDatabaseError)
    * [Dexie.InvalidArgumentError](Dexie.InvalidArgumentError)
    * [Dexie.SubTransactionError](Dexie.SubTransactionError)
    * [Dexie.UnsupportedError](Dexie.UnsupportedError)
    * [Dexie.InternalError](Dexie.InternalError)
    * [Dexie.DatabaseClosedError](Dexie.DatabaseClosedError)
    * [Dexie.UnknownError](Dexie.UnknownError)
    * [Dexie.ConstraintError](Dexie.ConstraintError)
    * [Dexie.DataError](Dexie.DataError)
    * [Dexie.TransactionInactiveError](Dexie.TransactionInactiveError)
    * [Dexie.ReadOnlyError](Dexie.ReadOnlyError)
    * [Dexie.VersionError](Dexie.VersionError)
    * [Dexie.NotFoundError](Dexie.NotFoundError)
    * [Dexie.InvalidStateError](Dexie.InvalidStateError)
    * [Dexie.InvalidAccessError](Dexie.InvalidAccessError)
    * [Dexie.AbortError](Dexie.AbortError)
    * [Dexie.TimeoutError](Dexie.TimeoutError)
    * [Dexie.QuotaExceededError](Dexie.QuotaExceededError)
    * [Dexie.DataCloneError](Dexie.DataClonError)
