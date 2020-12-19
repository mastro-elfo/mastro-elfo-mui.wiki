A `Page` has 4 entry points: _header_, _content_, _footer_ and _print_.

_header_, _content_ and _footer_ are inside a [[MediaScreen]] component, that is they're not printed. Also a [Paper](https://material-ui.com/components/paper/) is used to reflect the global theme (light or dark).

_print_ is inside a [[MediaPrint]] component, that is it's only displayed when printed.

# Example

```js
import {Content, Header} from "mastro-elfo-mui";
export default SomePage(){
  return (
    <Page
      header={<Header>Page Title</Header>}
      content={<Content>Content of the page</Content>}
    />
  );
}
```

# Properties

## `content = null`

## `footer = null`

## `header = null`

## `print = null`

## `topFab = true`

If `true` a [[TopFab]] component is displayed.

## `PaperProps = {}`

## `TopFabProps = {}`

Properties for the [[TopFab]] button.

# See also

* [[create-page]]
* [Fab](https://material-ui.com/components/floating-action-button/ "Floating Action Button")
* [Paper](https://material-ui.com/components/paper/)