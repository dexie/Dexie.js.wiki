Get sync status for given URL

## Syntax

```js
db.syncable.getStatus(url)
```

## Return Value

[Promise&lt;number&gt;](Promise)

## Remarks
Returns a promise resolving with the sync status for given URL. If database is not open, the status OFFLINE (0) will be returned.

For a list of statuses, see XXX

## See also

[Dexie.Syncable.js](Dexie.Syncable.js)

statuses

statusText

[db.syncable.list()](db.syncable.list())

