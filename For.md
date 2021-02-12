For `each` item apply `map` and create `Component`.

A `key` property is given by the array index of the element. This can be overwritten by `map`.

If `map` evaluate to a "falsy" value, the item is skipped.

## Example

```js
const arrayOfItems = [
  {value: "abc", id: 1010},
  {value: "def", id: 2020},
  {value: "ghi", id: 3030}
];

<For
  each={arrayOfItems}
  Component={ListItemComponent}
  map={item => item.id === 2020 ? null : ({property: item.value, key: item.id})}
  ComponentProps={{fullWidth: true}}
  Container={ListComponent}
  ContainerProps={{someProperty: true}}
/>

// Evaluates to
<ListComponent someProperty={true}>
  <ListItemComponent fullWidth={true} property={"abc"} key={1010}/>
  // The second item is skipped by the map function
  <ListItemComponent fullWidth={true} property={"ghi"} key={3030}/>
</ListComponent>
```

## Properties

### `each = []`

Array to loop

### `map = x => x`

Apply map to each item

### `Component`

Required. Create a component for each item.

### `ComponentProps = {}`

Common properties for each item.

### `Container = Fragment`

List container.

### `ContainerProps = {}`

Properties for the Container