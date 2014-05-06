An add-on that enables observing database changes.

### Description

Dexie.Observable is an add-on to Dexie.js that provides a new event: ´db.on('changes')´. In contrary to the Dexie CRUD hooks, this event will reacts not only on changes made on the current db instance but also on changes occurring on other db instances in other browser windows.

Dexie.Observable can be used for observing changes in the database and updating a view accordingly.

Dexie.Observable is also the base of [Dexie.Syncable.js](Dexie.Syncable.js) - an add-on that enables two-way replication with a remote server.

