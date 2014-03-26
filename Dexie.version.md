### Syntax

    var db = new Dexie(dbName);
    db.version(versionNumber).stores({
        table1: "[++]primKey,[&][*]index1,[&][*]index2,...",
        table2: "[++]primKey,[&][*]index1,[&][*]index2,...",
        ...
    });
    db.open();

### Parameters
<table>
<tr><td>versionNumber : Number</td><td>The version to declare</td></tr>
</table>

### Return Value

[Version](Version)

