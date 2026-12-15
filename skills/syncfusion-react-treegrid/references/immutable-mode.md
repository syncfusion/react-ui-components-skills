---
name: immutable-mode
description: 'Immutable mode in React TreeGrid - enableImmutableMode to keep row elements across data changes, primary key rules, and the cases where rows are reused.'
---

# Immutable Mode in React TreeGrid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable Immutable Mode](#enable-immutable-mode)
- [How Rows Are Reused](#how-rows-are-reused)
- [Primary Key Requirement](#primary-key-requirement)
- [Limits](#limits)
- [Key APIs](#key-apis)

## When to Use

Use immutable mode when the grid updates often and the user must keep row state between updates. Examples are a row with custom styles, a row with focus, or a large tree that is reloaded on a timer.

## Enable Immutable Mode

Set `enableImmutableMode={true}`. The grid then keeps the row element for each record that is still in the data after a change. Rows that are removed are rebuilt as usual.

```tsx
import React from 'react';
import { TreeGridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-treegrid';

export default function App() {
  return (
    <TreeGridComponent
      dataSource={data}
      childMapping="Children"
      enableImmutableMode={true}
      treeColumnIndex={1}
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" headerText="Task ID" width={80} isPrimaryKey={true} />
        <ColumnDirective field="TaskName" headerText="Task Name" width={160} />
      </ColumnsDirective>
    </TreeGridComponent>
  );
}
```

## How Rows Are Reused

- Expanding and collapsing a row keeps the row element. Custom styles on the row stay.
- Adding, editing and deleting records keep the rows that did not change.
- Assigning the same data again does not redraw the rows.
- After an indent or an outdent, the moved row and its new parent update in place.

## Primary Key Requirement

Mark one column with `isPrimaryKey={true}`. Immutable mode finds rows by primary key. Without a primary key column, child rows may not be found during expand and collapse.

## Limits

- The TreeGrid spec does not test immutable mode with virtual scrolling or infinite scrolling. Test those combinations before you ship them.
- The row-diffing logic is in the Grid package, not in the TreeGrid source. Check the Grid documentation for the details of which rows are reused.

## Key APIs

| Name | Kind | Purpose |
|---|---|---|
| `enableImmutableMode` | property | Keeps row elements that are still in the data |
| `isPrimaryKey` | column property | Required so rows can be matched |
