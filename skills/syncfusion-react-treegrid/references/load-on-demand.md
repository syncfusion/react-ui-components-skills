---
name: load-on-demand
description: 'Load-on-demand (remote child loading) in React TreeGrid - loadChildOnDemand, hasChildMapping as an expand flag, and custom binding with childDataBind. Basic DataManager binding is in data-binding.md.'
---

# Load-on-Demand in React TreeGrid

## Table of Contents
- [When to Use](#when-to-use)
- [Basic Remote Binding](#basic-remote-binding)
- [Parent Flag with hasChildMapping](#parent-flag-with-haschildmapping)
- [Loading the Whole Hierarchy](#loading-the-whole-hierarchy)
- [Custom Binding with childDataBind](#custom-binding-with-childdatabind)
- [Key APIs](#key-apis)

## When to Use

Use load-on-demand when the hierarchy is too large to send in one response. The grid requests the root rows first, then requests the children of a row when the user expands it.

## Basic Remote Binding

Bind a `DataManager` with `idMapping` and `parentIdMapping` as shown in [data-binding.md](data-binding.md#remote-data-binding). This reference covers only what changes when children load on demand.

With `DataManager` binding, the first request includes the filter `parentIdMapping eq null` and the `IdMapping` query parameter. The server must return only root rows for that filter. When a user expands a parent, the grid sends `parentIdMapping eq <parent id>`.

## Parent Flag with hasChildMapping

Set `hasChildMapping` to the name of a boolean field, such as `isParent`. A row with that field set to `true` shows an expand icon, and its children load on expand.

```tsx
<TreeGridComponent
  dataSource={dataManager}
  idMapping="TaskID"
  parentIdMapping="parentID"
  hasChildMapping="isParent"
  loadChildOnDemand={true}
  treeColumnIndex={1}
>
  {/* columns */}
</TreeGridComponent>
```

Without `hasChildMapping`, the grid sends one more request for the parent IDs before it shows the root rows.

## Loading the Whole Hierarchy

`loadChildOnDemand` is `true` by default. Set it to `false` to load the full hierarchy in one response. Parent rows then start expanded, and `expandAll()` and `collapseAll()` work on the client.

## Custom Binding with childDataBind

Use custom binding when your own code loads the data. Pass an object with `result` and `count`, and handle `dataStateChange`. When a parent with no loaded children is expanded, the handler receives `requestType` set to `'expand'`. Set `args.childData` to the children, then call `args.childDataBind()`. The children appear one level below the parent.

```tsx
import React from 'react';
import { TreeGridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-treegrid';

export default function App() {
  const handleStateChange = async (args) => {
    if (args.requestType !== 'expand') return;
    // Read the parent's ID from the args in your version. The TreeGrid spec does not name this field.
    args.childData = await fetchChildren(parentIdFromArgs(args));
    args.childDataBind();
  };

  return (
    <TreeGridComponent
      dataSource={{ result: rootRecords, count: rootRecords.length }}
      idMapping="TaskID"
      parentIdMapping="parentID"
      hasChildMapping="isParent"
      loadChildOnDemand={true}
      dataStateChange={handleStateChange}
      treeColumnIndex={1}
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" headerText="ID" width={90} isPrimaryKey={true} />
        <ColumnDirective field="TaskName" headerText="Task Name" width={220} />
      </ColumnsDirective>
    </TreeGridComponent>
  );
}
```

Replace `rootRecords`, `fetchChildren` and `parentIdFromArgs` with your own code.

## Key APIs

| Name | Kind | Purpose |
|---|---|---|
| `loadChildOnDemand` | property | `true` (default) loads children on expand. `false` loads everything up front. |
| `hasChildMapping` | property | Boolean field that marks a row as a parent |
| `dataStateChange` | event | Requests data for custom binding. Check `args.requestType`. |
| `childDataBind()` | callback in args | Adds the children set in `args.childData` |
| `actionFailure` | event | Fires when a remote child request fails |

## Limits

- The TreeGrid spec says most remote-loading tests are disabled. Test remote expand against your own server.
- The TreeGrid spec notes that remote rows get a random index. Two parents could get the same index, and their child rows could then be mixed up. The spec does not test this case.
