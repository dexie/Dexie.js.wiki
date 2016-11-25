### Syntax

```js
table.get(primaryKey, callback);

// Dexie 2.0.0 only:
table.get({keyPath1: value1, keyPath2: value2, ...}, callback);
```

### Parameters
<table>
  <tr>
    <td>primaryKey</td>
    <td>Primary key of object to get</td>
  </tr>
  <tr>
    <td>callback: Function</td>
    <td><code>function (item) { }</code></td>
    <td><i>optional</i></td>
  </tr>
  <tr>
    <td>keyPath</td>
    <td>String identifying keyPath to filter on</td>
  </tr>
  <tr>
    <td>value</td>
    <td>Value to match</td>
  </tr>
</table>

### Callback Parameters
<table>
  <tr>
    <td>item: Object</td>
    <td>Found item if any, otherwise undefined.</td>
  </tr>
</table>

### Return Value

[Promise](Promise)

### Remarks

Fetches object of given primaryKey or criteras ({keyPath1: value1, keyPath2: value2}) and returns the first matching result.

If callback is omitted and operation succeeds, returned Promise will resolve with the result of the operation, calling any [Promise.then()](Promise.then()) callback.

If callback is specified and operation succeeds, given callback will be called and the returned Promise will resolve with the return value of given callback.

If operation fails, returned promise will reject, calling any [Promise.catch()](Promise.catch()) callback.


### Sample
```js
let firstFriend = await db.friends.get(1);
let austinPowers = await db.friends.get({firstName: "Austin", lastName: "Powers"});
```
