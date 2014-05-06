### Sample

        window.open = Dexie.override(window.open, function(origFunc) {
            return function (url) {
                console.log("Opening url: " + url);
                return origFunc.apply(this, arguments);
            }
        }
