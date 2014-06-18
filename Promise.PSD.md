### Syntax

    new Dexie.Promise (function () { // Create a PSD scope

        Dexie.Promise.PSD.promiseSpecificVariable = 3; // Put something in it.
        
        new Dexie.Promise(function (resolve, reject) { // Create sub-promise deriving it
            setTimeout(resolve, 1000);
        }).then (function () { // then() will have same PSD as Promise constructor
            assert (Dexie.Promise.PSD.promiseSpecificVariable == 3);
        });
    });

### Description

Analogous to [Thread-specific data](http://en.wikipedia.org/wiki/Thread-Specific_Data), Promise-specific data contains static data bound to the execution flow of a Promise.

### Purpose

In the threading world, [reentrant mutexes / recursive locking](http://en.wikipedia.org/wiki/Reentrant_mutex) is an important pattern that enables one function to lock a mutex, then call other sub functions that also locks the same mutex without a deadlock arising. PSD makes that pattern possible in the Promise world.

Other usage samples includes anything that [Thread-specific data](http://en.wikipedia.org/wiki/Thread-Specific_Data) is usable for.

In Dexie, PSD is used for:
 * Maintaining transaction scopes
 * Enabling reentrant write-locks on transactions
 * Enabling subscribers to db.on('ready') work on db before db.open() completes

### Difference Between [Thread-specific data](http://en.wikipedia.org/wiki/Thread-Specific_Data) and PSD
Thread-specific Data is one-dimentional. You can set Thread-static property that will be set for the currently running thread. PSD is a tree (or stack on most cases) where each new Promise instance will create its own frame that will derive from its parent. This makes PSD data automatically disappear when a Promise goes out of scope. This is also nescessary since Promise chains (unlike threads) can all root down the the same promise but be forked on certain frames.

### Non-Standard

PSD is Dexie-proprietary invention and is not standardized in any Promise specificatotion.

### How To Use

    new Dexie.Promise(function() {
        // In this function, we have a Dexie.Promise.PSD to work with that will be
        // the prototype base class for any promise created in this scope.
        Dexie.Promise.PSD.myVar = 3;
        
        var subPromise = new Dexie.Promise(function(resolve, reject){
            // In this scope, we have a PSD with a __proto__ pointing to parent scope's PSD.
            alert (Dexie.Promise.PSD.myVar); // Will alert "3"
            Dexie.Promise.PSD.myVar = 4; // Will set an overridden version of myVar to 4.
        }).then (function(){
            // Here, we have the same PSD as in the subPromise constructor.
            alert (Dexie.Promise.PSD.myVar); // Will alert "4"
        });

        alert (Dexie.Promise.PSD.myVar); // Will alert "3"

    });

    alert (Dexie.Promise.PSD); // Will alert "null" (unless the code was called from within another Promise)



