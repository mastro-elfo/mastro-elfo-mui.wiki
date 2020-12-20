This component attach an `onClick` event to its `child` and calls `push` (or `replace`) from react-router-dom history with `href` as param.

# Example

```js
<Push href="/dest/path">
  <Button>Go to path</Button>
</Push>
```

# Properties

## `href`

## `replace = false`

If `true` uses `replace` instead of `push`.

## `...rest`

The rest of properties are passed to the child component

