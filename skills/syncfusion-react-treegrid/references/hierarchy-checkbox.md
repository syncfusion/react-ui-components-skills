---
name: hierarchy-checkbox
description: 'Hierarchy checkbox selection in React TreeGrid - showCheckbox columns, hierarchyCheckboxMode self, hierarchy and filteredHierarchy, tri-state parent checkboxes, selectCheckboxes, getCheckedRecords and checkboxChange.'
---

# Hierarchy Checkbox in React TreeGrid

## Table of Contents
- [When to Use](#when-to-use)
- [Enable the Checkbox Column](#enable-the-checkbox-column)
- [Checkbox Modes](#checkbox-modes)
- [Tri-State Parent Checkboxes](#tri-state-parent-checkboxes)
- [Read and Set Checked Rows](#read-and-set-checked-rows)
- [Events](#events)
- [Key APIs](#key-apis)

## When to Use

Use hierarchy checkboxes when users select a branch of a tree at once. For example, a user checks a project and all its tasks, then deletes them.

This is a different feature from the Grid checkbox column in `selection.md`. The Grid checkbox column uses `type="checkbox"` and selects rows only. The hierarchy checkbox uses `showCheckbox` and can cascade to child rows.

## Enable the Checkbox Column

Set `showCheckbox={true}` on the column that shows the checkboxes.

```tsx
import React from 'react';
import { TreeGridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-treegrid';

export default function App() {
  return (
    <TreeGridComponent
      dataSource={data}
      childMapping="Children"
      hierarchyCheckboxMode="hierarchy"
      treeColumnIndex={1}
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" headerText="Task ID" width={80} isPrimaryKey={true} />
        <ColumnDirective field="TaskName" headerText="Task Name" width={160} showCheckbox={true} />
      </ColumnsDirective>
    </TreeGridComponent>
  );
}
```

The TreeGrid spec renders the checkbox in the column that has `showCheckbox: true`. The example puts it on the tree column, next to the task name.

## Checkbox Modes

Set `hierarchyCheckboxMode` on the TreeGrid.

| Mode | Behaviour |
|---|---|
| `self` (default) | Only the clicked row changes. Child rows stay as they are. |
| `hierarchy` | A change cascades to every descendant. |
| `filteredHierarchy` | A change cascades only to child rows that pass the active filter. |

`autoCheckHierarchy` turns on for `hierarchy` and `filteredHierarchy`, and turns off for `self`.

## Tri-State Parent Checkboxes

Each record has a `checkboxState` of `check`, `uncheck` or `indeterminate`.

- A parent is `check` when all its children are checked.
- A parent is `indeterminate` when some, but not all, of its children are checked.
- The header checkbox shows the same states for all rows.

The `aria-checked` value is `true`, `false` or `mixed`, so screen readers announce the partial state.

## Read and Set Checked Rows

```tsx
const treeRef = useRef(null);

const showChecked = () => {
  const records = treeRef.current.getCheckedRecords();
  console.log(records.length);
};

const checkFirstTwoRows = () => {
  treeRef.current.selectCheckboxes([0, 1]);
};
```

`selectCheckboxes` takes row indexes. In `hierarchy` mode, checking a parent also checks its children, and the returned count includes them.

## Events

`checkboxChange` fires when a user clicks a hierarchy checkbox or the header checkbox.

| Argument | Meaning |
|---|---|
| `checked` | The new checked value |
| `target` | The element that was clicked |
| `rowElement` | The row that was clicked |
| `rowData` | The record for a row. For the header checkbox, the list of checked records. |

```tsx
<TreeGridComponent onCheckboxChange={(args) => console.log(args.checked)} /* other props */ />
```

## Key APIs

| Name | Kind | Purpose |
|---|---|---|
| `showCheckbox` | column property | Shows hierarchy checkboxes in the column |
| `hierarchyCheckboxMode` | property | `self`, `hierarchy` or `filteredHierarchy` |
| `getCheckedRecords()` | method | Returns the checked records |
| `selectCheckboxes(indexes)` | method | Checks or unchecks rows by index |
| `checkboxChange` | event | Fires on a checkbox click |
