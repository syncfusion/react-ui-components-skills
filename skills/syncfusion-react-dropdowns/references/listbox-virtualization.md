# ListBox Virtualization

Virtualization lets the ListBox handle large datasets by rendering only the items that fall inside the visible area. As the user scrolls, items are swapped in and out of the DOM. This reduces DOM node count, improves scrolling performance, and lowers memory use.

## Table of Contents

- [How It Works](#how-it-works)
- [Enable Virtualization](#enable-virtualization)
- [Virtualization with Selection and Checkboxes](#virtualization-with-selection-and-checkboxes)
- [Virtualization with Filtering](#virtualization-with-filtering)
- [Programmatic Updates](#programmatic-updates)
- [Troubleshooting](#troubleshooting)

---

## How It Works

- You must inject the `VirtualScroll` service with `<Inject services={[VirtualScroll]} />` inside the `ListBoxComponent`. Without it, virtualization does not run.
- `enableVirtualization={true}` **and** a fixed `height` must both be set. Without `height`, the ListBox renders every item and virtualization is not applied.
- Scrolling is handled by the engine, so do not add your own scroll container around the ListBox.

## Enable Virtualization

```tsx
import { ListBoxComponent, Inject, VirtualScroll } from '@syncfusion/ej2-react-dropdowns';

const largeData = Array.from({ length: 100000 }, (_, i) => ({
  id: i + 1,
  name: `Item ${i + 1}`
}));

function App() {
  return (
    <ListBoxComponent
      dataSource={largeData}
      fields={{ text: 'name', value: 'id' }}
      height="300px"
      enableVirtualization={true}
    >
      <Inject services={[VirtualScroll]} />
    </ListBoxComponent>
  );
}

export default App;
```

## Virtualization with Selection and Checkboxes

Selection works the same way with virtualization on.

```tsx
import { ListBoxComponent, Inject, VirtualScroll, CheckBoxSelection } from '@syncfusion/ej2-react-dropdowns';

function App() {
  return (
    <ListBoxComponent
      dataSource={largeData}
      fields={{ text: 'name', value: 'id' }}
      height="300px"
      enableVirtualization={true}
      value={[1, 2, 3]}
      selectionSettings={{ showCheckbox: true, showSelectAll: true }}
    >
      <Inject services={[VirtualScroll, CheckBoxSelection]} />
    </ListBoxComponent>
  );
}

export default App;
```

`CheckBoxSelection` is needed only for checkboxes. Virtualization needs `VirtualScroll`.

## Virtualization with Filtering

Enable the filter bar as usual. Filtering works with virtualization:

```tsx
<ListBoxComponent
  dataSource={largeData}
  fields={{ text: 'name', value: 'id' }}
  height="300px"
  enableVirtualization={true}
  allowFiltering={true}
>
  <Inject services={[VirtualScroll]} />
</ListBoxComponent>
```

## Programmatic Updates

Use a ref to call the normal ListBox methods. Virtualization updates the view for you.

```tsx
import { useRef } from 'react';
import { ListBoxComponent, Inject, VirtualScroll } from '@syncfusion/ej2-react-dropdowns';

function App() {
  const listRef = useRef<ListBoxComponent>(null);

  return (
    <>
      <button onClick={() => listRef.current?.addItems([{ id: 100001, name: 'New item' }])}>
        Add
      </button>
      <button onClick={() => listRef.current?.removeItems([{ id: 1, name: 'Item 1' }])}>
        Remove
      </button>
      <button onClick={() => listRef.current?.selectAll(true)}>Select all</button>
      <ListBoxComponent
        ref={listRef}
        dataSource={largeData}
        fields={{ text: 'name', value: 'id' }}
        height="300px"
        enableVirtualization={true}
      >
        <Inject services={[VirtualScroll]} />
      </ListBoxComponent>
    </>
  );
}

export default App;
```

Read the full current data with `getDataList()` when you need every item, not only the rendered ones.

## Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| All items render, no virtualization | `VirtualScroll` not injected | Add `<Inject services={[VirtualScroll]} />` inside the `ListBoxComponent` |
| All items render, no virtualization | `height` not set | Set a fixed `height`, for example `"300px"` |
| Virtualization has no effect on a short list | List fits the viewport | Expected. Virtualization matters for large lists |
| Checkboxes missing | `CheckBoxSelection` not injected | Add `CheckBoxSelection` to the `Inject services` list |
| Custom scrolling wrapper breaks scrolling | Extra scroll container around the ListBox | Remove the wrapper and use the ListBox `height` |
