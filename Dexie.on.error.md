### Syntax

    db.on("error", function (error) {});

### Parameters
<table>
<tr><td>error: any</td><td>Any uncatched error from a request or transaction will bubble up to the subscriber.</td></tr>
</table>

### Sample

    db.on("error", function(e) { console.error (e.stack || e); });
