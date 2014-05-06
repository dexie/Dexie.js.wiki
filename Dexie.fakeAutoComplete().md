Helps IDE know how you will call your callback.

### Sample

    function callMeBack (callback) {
        Dexie.fakeAutoComplete(function() {
            callback ([new Date()]);
        });
    }

Then, in your IDE, you write:

    callMeBack (function (a) {
        a._  // Here the IDE will know that a is an array of Date objects and autoComplete array methods as you type
    }
