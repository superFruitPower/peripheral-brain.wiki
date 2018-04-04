[<< back to table of contents](https://github.com/superFruitPower/peripheral-brain/wiki)

## What is a `Promise`?
* an object representing the eventual completion or failure of an asynchronous operation
* basically, syntactic sugar for async functions with callbacks
* most immediate benefit over traditional async functions is the ability to chain callbacks by chaining `.then()`s

### `.then()` method
* takes up to two arguments, both callbacks/handler functions--one for the success case of the `Promise` and one for the failure
  * `onFulfilled` callback takes one argument: the `fulfillment value`
  * `onRejected` callback takes one argument: the `rejection reason`
* returns a `Promise` in the pending status
* the handler function gets called asynchronously
* once one of the handler functions is done invoking, the promise is either resolved by the returned value (in the case of `onFulfilled`) or rejected by the thrown error (in the case of `onRejected`)

### `.catch()` method
* deals with rejected cases only
* behaves the same as calling `.then(undefined, onRejected)` and is in fact a wrapper for that
* only difference is that using `onRejected` within your `.then()`s will allow the promise chain to keep going even if there is an error, whereas just using `.catch()` at the end will kick you out of the chain if there is an error 
