# Task Copy and Paste in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Enable Copy and Paste](#enable-copy-and-paste)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

Copy and paste duplicates selected tasks, including their child tasks. The copies are inserted below the selected row. Users can reuse task structures without retyping them.

---

## Enable Copy and Paste

1. Set `allowTaskCopyPaste={true}`.
2. Set `allowSelection={true}`.
3. Set `selectionSettings.mode` to `Row` or `Both`.
4. Set `selectionSettings.type` to `Multiple` to copy several tasks at once.
5. Inject `Edit` and set `editSettings.allowAdding={true}`. Pasted tasks are added as new records.

```tsx
import * as React from 'react';
import { GanttComponent, Inject, Edit, Selection, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-gantt';
import { GanttData } from './datasource';

function App() {
  const taskFields = {
    id: 'TaskID',
    name: 'TaskName',
    startDate: 'StartDate',
    duration: 'Duration',
    progress: 'Progress'
  };

  return (
    <GanttComponent
      dataSource={GanttData}
      taskFields={taskFields}
      height="450px"
      allowTaskCopyPaste={true}
      allowSelection={true}
      selectionSettings={{ mode: 'Row', type: 'Multiple' }}
      editSettings={{ allowAdding: true }}
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" headerText="Task ID" width="90" />
        <ColumnDirective field="TaskName" headerText="Task Name" width="200" />
        <ColumnDirective field="StartDate" headerText="Start Date" width="130" />
        <ColumnDirective field="Duration" headerText="Duration" width="110" />
        <ColumnDirective field="Progress" headerText="Progress" width="120" />
      </ColumnsDirective>
      <Inject services={[Edit, Selection]} />
    </GanttComponent>
  );
}
```

---

## Keyboard Shortcuts

| Action | Windows / Linux | macOS |
|---|---|---|
| Copy the selected task or tasks | Ctrl + C | Command + C |
| Paste below the selected row | Ctrl + V | Command + V |

---

## Limitations and Pitfalls

- Copy and paste work only through the keyboard shortcuts. There is no toolbar button or touch gesture.
- Copy and paste do not work with `selectionSettings.mode: 'Cell'`.
- Without `type: 'Multiple'`, only one task can be copied at a time.
- Without `allowAdding`, pasted tasks are not created.
