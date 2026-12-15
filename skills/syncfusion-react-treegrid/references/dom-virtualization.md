---
name: dom-virtualization
description: 'DOM virtualization in React TreeGrid - enableDomVirtualization to render only rows near the viewport in large trees, domVirtualizationSettings, the DomVirtualization module, and how collapse and expand work in this mode.'
---

# DOM Virtualization in React TreeGrid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable DOM Virtualization](#enable-dom-virtualization)
- [Settings](#settings)
- [Expand and Collapse in This Mode](#expand-and-collapse-in-this-mode)
- [Conflict with Virtual Scrolling](#conflict-with-virtual-scrolling)
- [Key APIs](#key-apis)

## When to Use

Use DOM virtualization when a large tree with local data scrolls slowly. The grid renders only the rows near the viewport. Hierarchy still works: a collapsed branch is removed from the rendered list.

For the older virtual scrolling option, see `virtual-scrolling-infinite-scrolling.md`. The two options are different features.

## Enable DOM Virtualization

Set `enableDomVirtualization={true}` and a fixed `height`. Inject the `DomVirtualization` module.

```tsx
import React from 'react';
import { TreeGridComponent, ColumnsDirective, ColumnDirective, Inject, DomVirtualization } from '@syncfusion/ej2-react-treegrid';

export default function App() {
  return (
    <TreeGridComponent
      dataSource={data}
      idMapping="TaskID"
      parentIdMapping="ParentID"
      enableDomVirtualization={true}
      height={400}
      treeColumnIndex={1}
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" headerText="Task ID" width={80} isPrimaryKey={true} />
        <ColumnDirective field="TaskName" headerText="Task Name" width={220} />
      </ColumnsDirective>
      <Inject services={[DomVirtualization]} />
    </TreeGridComponent>
  );
}
```

Check the module name against the React TreeGrid package before you ship. The TreeGrid source names the module `DomVirtualization`.

## Settings

Set `domVirtualizationSettings` to change the rendering behaviour.

| Setting | Default | Notes |
|---|---|---|
| `virtualDomType` | `'Row'` | The TreeGrid spec sets the default. Rows are the virtualized unit. |
| `rowBuffer` | `5` | Buffer size. The spec passes the value to the Grid unchanged. |
| `scrollThrottle` | `0` | Passed to the Grid unchanged |
| `autoRowHeight` | `false` | Passed to the Grid unchanged |

The TreeGrid spec gives these defaults and passes the values to the Grid. Check the Grid documentation for what each value does.

```tsx
<TreeGridComponent domVirtualizationSettings={{ rowBuffer: 10, autoRowHeight: false }} /* other props */ />
```

## Expand and Collapse in This Mode

- A collapsed row removes its descendants from the rendered list.
- An expanded row brings the removed descendants back. The grid keeps them in memory while the row is collapsed.
- `collapseAll()` keeps only the root rows.
- `expandAll()` shows every row.
- The `collapsed` and `expanded` events still fire.
- Filtering and searching reset the view to page 1.

## Conflict with Virtual Scrolling

Do not set `enableVirtualization={true}` and `enableDomVirtualization={true}` together. When both are on, the grid skips the classic virtual scroll module. Use one option.

## Key APIs

| Name | Kind | Purpose |
|---|---|---|
| `enableDomVirtualization` | property | Turns on DOM virtualization |
| `domVirtualizationSettings` | property | `virtualDomType`, `rowBuffer`, `scrollThrottle`, `autoRowHeight` |
| `DomVirtualization` | module | Must be injected with `Inject` |
