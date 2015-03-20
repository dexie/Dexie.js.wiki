### Description
Global exception handler for non-catched promises. 

_Since Dexie 1.0.4_

### Syntax

    Dexie.Promise.on("error", function (error) {});

### Parameters
<table>
<tr><td>error: Any</td><td>Any uncatched error no matter if it was a DB operation or any other non-db operation.</td></tr>
</table>

### Remarks
This event will fire whenever a Dexie.Promise instance was rejected and not directly catched.

### Sample

```js
Dexie.Promise.on("error", function (e) { console.error (e.stack || e); });

new Dexie.Promise(function () {
    throw "Oops!";
});

// promise not catched, so the error will bubble to Dexie.Promise.on('error').

```

