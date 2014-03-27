### Syntax

    db.on("blocked", function () {});

### Description

The "blocked" event occurs if database upgrade is blocked by another tab or browser window keeping a connection open towards the database. Note that before this event is triggered, the other window is triggered with the "versionchange" event. Only if the other window doesnt respond by closing it's DB connection, this "blocked" event will occur.

By default, Dexie will close any connection and reload the page when a "versionchange" event occurs, so if you do not override the default behaviour of the ["versionchange"](Dexie.on.versionchange) event, you do not need to implement the "blocked" event since it should not happen.

### Sample

    var db = new Dexie("MyDB");
    db.on("blocked", function(trans) {
        alert ("Database upgrading was blocked by another window. " +
               "Please close down any other tabs or windows that has this page open");
    };

NOTE: The code above would only be needed if overriding the default ["versionchange"](Dexie.on.versionchange) event.

