Represents an ECMAScript 6 compliant Promise/A+ implementation.

### Syntax

    return new Promise(function (resolve, reject) {
        // Do something and call resolve / reject when done.
    }).then(function (result) {
        // This code is called if resolve() was called in the Promise constructor
    }).catch(function (error) {
        // This code is called if reject() was called in the Promise constructor, or
        // if an exception was thrown in either constructor or previous then() call.
    }).finally(function () {
        // This code will be called no matter if an error occurred or not.
    });

### Description

Implementation of a Promise/A+ documented at <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>

### Methods

#### [then()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

#### [catch()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

#### [finally()](Promise.finally())

### Static Methods

#### [Promise.resolve()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

#### [Promise.reject()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

#### [Promise.race()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

### Events

#### [onuncatched](Promise.onuncatched)

### Implementation details

This implementation is a fork of promise-light (<https://github.com/taylorhakes/promise-light>) by <https://github.com/taylorhakes> - an A+ and ECMASCRIPT 6 compliant Promise implementation.

Modified by David Fahlander to be indexedDB compliant (See discussion: <https://github.com/promises-aplus/promises-spec/issues/45>).

This implementation will not use setTimeout or setImmediate when it's not needed. Even so, the behavior still 100% Promise/A+ compliant since the caller of new Promise() can be certain that the promise wont be triggered the lines after constructing the promise. We fix this by using the member variable constructing to check whether the object is being constructed when reject or resolve is called. If so, the use setTimeout/setImmediate to fulfill the promise, otherwise, we know that it's not needed.

This topic was also discussed in the following thread: <https://github.com/promises-aplus/promises-spec/issues/45> and this implementation solves that issue.

See <https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise>
