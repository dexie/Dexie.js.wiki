## Safari versions below 8
* No support for indexedDB
* There's a shim that builds indexedDB support on top of WebSQL: [IndexedDBShim](https://github.com/axemclion/IndexedDBShim/tree/master/dist). This shim is not bug free either though but under [constant development](https://github.com/axemclion/IndexedDBShim/)

## Safari version 8.x
* Native support for indexedDB but has lots of [issues](http://www.raymondcamden.com/2014/09/25/IndexedDB-on-iOS-8-Broken-Bad):
  1. Transactions can only target a single object store at a time.
  2. Primary keys must be unique **across** different objects stores.
  3. Compound indexes or primary keys are not supported.
  4. MultiEntry indexes not supported.

