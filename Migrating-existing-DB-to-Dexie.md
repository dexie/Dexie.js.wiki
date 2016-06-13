Dexie can open any indexedDB database, no matter if you've created it via raw indexedDB or another indexedDB wrapper. It's very simple:

1. Publish [this](https://github.com/dfahlander/Dexie.js/blob/master/samples/open-existing-db/dump-databases.html) HTML page somewhere in the same origin as your app resides (such as http://locahost:8080/dexie-migrate-temp/dump-databases.html).
2. Navigate to the page.

A log window will display the Dexie-code required to open it.

That's all. Happy migration!

#### [Back to tutorial](Tutorial)
