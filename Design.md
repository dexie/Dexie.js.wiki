#### The Dexie class
Dexie is the only public class in Dexie.js. You create an instance of Dexie that will represent your application database.

    var db = new Dexie("MyDatabase");
    db.version(1).stores({&lt;store name&gt;: &lt;indexes&gt;, ...});
    db.open().catch(function(e) { console.error(e); });


