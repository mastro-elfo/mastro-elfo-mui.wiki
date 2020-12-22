# Example

```js
const handleSearch = (query, deburred) => new Promise(/* ... */);

<SearchField
  onSearch={handleSearch}
 />
```

# Properties

## `defautlValue = ""`

Default value for non controlled component.

## `delay = 250`

Debounce delay.

## `hideClearButton = false`

## `onClear`

Fired when clear button is clicked.

## `onKeyPress`

Fired when any key is pressed.

## `onSearch`

Fired when input changes or search button is clicked.

## `value = null`

Value for controlled component.

## ClearButtonProps = {}`

Properties for the clear button.

## `InputProps = {}`

Properties for the `InputProps` attribute of [TextField](https://material-ui.com/api/text-field/#textfield-api).

## `SearchButtonProps = {}`

Properties for the search button.

## `...rest`

The rest of properties are passed to the TextField component.

# See also

* [deburr](https://lodash.com/docs/4.17.15#deburr)