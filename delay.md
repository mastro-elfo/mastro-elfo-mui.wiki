Returns a `Promise` after a delay.

## Examples

```js
// Resolved as soon as possible
delay().then(() => { /* ... */ })
```

```js
// Resolved after 100ms
delay(100).then(() => { /* ... */ })
```

```js
// Resolves then calls `callbackFn(arg1, arg2)`
delay(0, callbackFn, arg1, arg2)
  .then((callbackRet) => { /* ... */ })
```

## Arguments

### `delay = 0`

Resolves after these milliseconds.

### `callback`

If callable, calls after the delay.

### `...args`

Passed to `callback`.

### Returns

`Promise`