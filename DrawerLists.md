## DrawerLists Properties

### `lists = []`

## lists properties

### `avatar = false`

### `header = ""`

Applies `subheader` property to `List` component. Renders `header` inside `ListSubheader`.

### `items = []`

List of items inside this list. Falsy items are filtered out.

### `leftFill = false`

### `rightFill = false`

## items properties

### `Component`

If not given uses the internal component. The following properties are passed to `Component`.

### `action = null`

Renders `action` inside `ListItemSecondaryAction`.

### `avatar = false`

If `true` property `icon` is rendered inside a `ListItemAvatar`

### `disabled = false`

Applies `disabled` to `ListItem`

### `external = false`

Specify if `href` is an external resource, in this case `onClick` calls `window.open(href)`.

### `href = null`

Specify the resource to open. If internal, calls `push` from `react-router-dom`; If external calls `window.open`.

### `icon = null`

### `leftFill = false`

### `onClick = false`

If `href` is falsy, calls this callback.

### `primary = ""`

Applies `primary` property to `ListItemText`.

### `rightFill = false`

### `secondary = ""`

Applies `secondary` property to `ListItemText`.

### `title = ""`

Applies `title` property to `ListItem`.
