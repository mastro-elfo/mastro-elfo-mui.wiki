Router wrapper that use "react-router-dom" to create routes.

By default uses `MemoryRouter`; this can be changed with `Router` param. `Routes` and optional `Redirect` are inside a `Switch`.

`routes` is an array of `Route` params; No need to specify a unique `key`. It defaults to `[]`

If `redirect` is specified, this is passed to the `to` param of a `Redirect` component.

Anything else is passed to `Router`.

# Properties

## `Router = MemoryRouter`

Router component.

See also [here](https://reactrouter.com/core/api/Router) for different types.

## `routes = []`

The list of properties for each `Route`.

## `redirect = null`

## `...rest`

The rest of properties is passed to the main `Router` compnent.