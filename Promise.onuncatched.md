Called if the promise wasnt catched.

#### Sample
    
    var p = new Promise(function (resolve, reject) {
        reject("Failed!");
    });
    p.onuncatched = function (e) {
        alert ("No-one catched this error: " + e);
    }

Result:

Since p.catch() wasn't called, the alert would be fired.
