List remote URLs

## Syntax

```js
db.syncable.list()
```

## Return Value

```ts
Promise<string[]>
```

## Remarks
List remote URLs that we are connected or have been connected to. An URL will be listed even after disconnected. To remove an URL completely from this list, [db.syncable.delete(url)](db.syncable.delete()) should be used.

To see the state of the URL, use [db.syncable.getStatus()](db.syncable.getStatus())

## Example

```js
function listUrlsAndStatuses () {
    return db.syncable.list().then(urls => {
        return Promise.all(urls.map(
            url => db.syncable.getStatus(url)
                .then(status => ({url: url, status: status}));
    });
}

listUrlsAndStatuses().then(results) {
    results.forEach(x => {
        console.log(`URL: ${x.url}, status: ${Dexie.Syncable.StatusTexts[x.status]}`);
    }).catch (err => {
        console.error (`Error: ${err.stack || err}`);
    });
}
```