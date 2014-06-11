### Sample

    db.on('ready', function() {
        return new Dexie.Promise(function (resolve, reject) {
            // At this point we are still VIP:ed, but if we use an asyncronic
            // api without encapsulating it in another Dexie.Promise, we will
            // loose our VIP status. One example is when using setTimeout():
            setTimeout(function(){
                // Here we are no longer auto-VIP:et
                // If we don't VIP ourselves here, database will be blocked for
                // us because it is waiting for ourselves to finish! Deadlock will occur!
                db.vip(function () {
                    // Make db calls here will ignore the blocked state of db:
                    db.friends.put({name: "Urban"}).then(resolve).catch(reject);
                });
            }, 0);
        });

### Description

Method to be used by subscribers to the on('ready') event. This will let caller through to access DB even when it is blocked while the db.ready() subscribers are firing. This would have worked automatically if we were certain that the Provider was using Dexie.Promise for all asyncronic operations. The promise PSD from the provider.connect() call would then be derived all the way to when provider would call localDatabase.applyChanges(). But since the provider more likely is using non-promise async APIs or other thenable implementations, we cannot assume that.

Note that this method is only useful for on('ready') subscribers that is returning a Promise from the event. If not using vip() the database could deadlock since it wont open until the returned Promise is resolved, and any non-VIPed operation started by the caller will not resolve until database is opened.
