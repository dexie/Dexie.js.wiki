### Syntax

    var Class = Dexie.defineClass(structure);

### Sample

    var Friend = Dexie.defineClass({
        name: String,
        shoeSize: Number
    });

    Friend.prototype.sayHi = function () {
        alert ("Hi, my name is " + this.name);
    }

### See Also

[Table.defineClass()](Table.defineClass())

