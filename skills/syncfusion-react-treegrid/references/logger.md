---
name: logger
description: 'Console diagnostics in React TreeGrid - the MAPPING FIELDS MISSING error, the primary key warning for row drag and drop, and how to fix the hierarchy and mapping settings the messages point to.'
---

# Logger and Diagnostics in React TreeGrid

## Table of Contents
- [When to Use](#when-to-use)
- [Messages](#messages)
- [Mapping Fields Missing](#mapping-fields-missing)
- [Primary Key Missing for Row Drag and Drop](#primary-key-missing-for-row-drag-and-drop)
- [Key APIs](#key-apis)

## When to Use

Use this reference when a TreeGrid does not build its hierarchy, or when drag and drop does not work and the console shows a TreeGrid message.

The TreeGrid writes these messages to the browser console. They do not stop rendering. They name the TreeGrid, and they link to the TreeGrid documentation.

## Messages

| Message | Cause | Fix |
|---|---|---|
| `MAPPING FIELDS MISSING` | The hierarchy mapping is incomplete | Set `childMapping`, or set both `idMapping` and `parentIdMapping` |
| `primary_column_missing` (Row DragAndDrop) | `allowRowDragAndDrop` is on and no column has `isPrimaryKey` | Add `isPrimaryKey={true}` to one column |
| `datasource_syntax_mismatch` | Custom binding data does not match the expected form. The message appears only when a `dataStateChange` handler is set. | Pass `{ result, count }` as the data source, as described in `load-on-demand.md` |

Each message is written only when its check condition is met. The Grid package owns the check text.

## Mapping Fields Missing

The TreeGrid needs one of these two setups:

- Nested data: set `childMapping` to the name of the child array, such as `Children`.
- Flat data: set `idMapping` and `parentIdMapping`.

If you set neither, or set only one of `idMapping` and `parentIdMapping`, the grid logs `MAPPING FIELDS MISSING` and cannot build the tree.

```tsx
<TreeGridComponent dataSource={flatData} idMapping="TaskID" parentIdMapping="ParentID" />
```

## Primary Key Missing for Row Drag and Drop

When `allowRowDragAndDrop` is on, the grid needs a primary key to find rows during a drop. Without one, the grid logs the message above and raises `actionFailure`. See the Row Drag and Drop section of `row.md`.

```tsx
<ColumnDirective field="TaskID" headerText="Task ID" isPrimaryKey={true} />
```

## Key APIs

| Name | Kind | Purpose |
|---|---|---|
| `childMapping` | property | Name of the nested child array |
| `idMapping` | property | Primary key field for flat data |
| `parentIdMapping` | property | Parent key field for flat data |
| `isPrimaryKey` | column property | Primary key column for drag, drop, indent and immutable mode |
| `actionFailure` | event | Fires when the grid cannot run an action, including a missing primary key |
