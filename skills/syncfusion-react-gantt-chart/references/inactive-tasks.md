# Inactive Tasks in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Enable Inactive Tasks](#enable-inactive-tasks)
- [Update Inactive State at Runtime](#update-inactive-state-at-runtime)
- [Parent Task Behavior](#parent-task-behavior)
- [Dependency Behavior](#dependency-behavior)
- [Editing an Inactive Task](#editing-an-inactive-task)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

Inactive tasks stay visible in the Gantt chart but do not take part in scheduling. Use them for paused, postponed, or not-yet-ready work that should remain in the plan.

An inactive task:
- Keeps its row, its own start and end dates, and its stored duration.
- Is excluded from predecessor scheduling, parent date and work roll-up, and critical path calculation.
- Keeps its links in the data source. Links are not deleted when the task becomes inactive.

---

## Enable Inactive Tasks

1. Inject the `InactiveTask` module.
2. Map a boolean data source field to `taskFields.inactiveState`. The value `true` marks the task inactive.

When `inactiveState` is mapped, the component shows a checkbox column that changes each task's state. The state can also be changed in the **Advanced** tab of the edit dialog.

```tsx
import * as React from 'react';
import { GanttComponent, Inject, Edit, InactiveTask, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-gantt';
import { ganttData } from './datasource';

function App() {
  const taskFields = {
    id: 'TaskID',
    name: 'TaskName',
    parentID: 'ParentId',
    startDate: 'StartDate',
    endDate: 'EndDate',
    duration: 'Duration',
    progress: 'Progress',
    dependency: 'Predecessor',
    inactiveState: 'inActive'      // boolean field: true = inactive
  };

  return (
    <GanttComponent
      dataSource={ganttData}
      taskFields={taskFields}
      editSettings={{ allowAdding: true, allowEditing: true }}
      treeColumnIndex={1}
      height="650px"
      projectStartDate={new Date('03/30/2025')}
      projectEndDate={new Date('05/04/2025')}
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" width="90" />
        <ColumnDirective field="TaskName" headerText="Task Name" width="200" />
        <ColumnDirective field="inActive" headerText="Active Task" width="110" />
        <ColumnDirective field="StartDate" headerText="Start Date" width="150" />
        <ColumnDirective field="Duration" headerText="Duration" width="150" />
      </ColumnsDirective>
      <Inject services={[Edit, InactiveTask]} />
    </GanttComponent>
  );
}
```

Use the same field name in the `columns` definition as the one mapped to `inactiveState` when you want the checkbox column to show the value.

---

## Update Inactive State at Runtime

### Single task

Call `updateRecordByID` with the task ID and the field mapped to `inactiveState`.

```ts
ganttRef.current.updateRecordByID({
  TaskID: 2,
  inActive: true               // field name must match taskFields.inactiveState
});
```

### Several tasks

Call `updateInActiveTaskStateByID` with an array. Each entry takes an `id` and an `isInActive` value.

```ts
ganttRef.current.updateInActiveTaskStateByID([
  { id: 2, isInActive: true },
  { id: 4, isInActive: false }
]);
```

After the update, the Gantt recalculates the affected schedule and redraws the changed tasks. The change is recorded as one action. Undo returns the checkbox to its previous value when undo/redo is enabled.

---

## Parent Task Behavior

Inactive state follows the task hierarchy:

- Marking a parent inactive marks all of its descendants inactive.
- A parent renders as inactive when all of its child tasks are inactive.
- Re-activating a child also re-activates its parent. Other inactive siblings stay inactive.
- A parent taskbar uses the inactive style whenever the parent is inactive.

---

## Dependency Behavior

Links stay in the data and are validated against the active or inactive state of both tasks.

| Predecessor | Successor | Result |
|---|---|---|
| Inactive | Active | The inactive predecessor does not affect the active successor. |
| Active | Inactive | The active predecessor still drives the inactive successor. |
| Inactive | Inactive | The link is still validated. The inactive successor follows its inactive predecessor. |
| Active | Active | No change from normal dependency behavior. |

---

## Editing an Inactive Task

While a task is inactive, its own dates are the only dates that count. Dragging, resizing, cell editing, and dialog editing change only that task. Other tasks do not move.

Inactive tasks are excluded from critical path calculation. An inactive task never appears on the critical path, and its end date does not set the project's critical reference date.

---

## Limitations and Pitfalls

- Inject `InactiveTask`. Without it, `inactiveState` has no effect.
- The field name in `updateRecordByID` must match the `taskFields.inactiveState` mapping. A different name leaves the state unchanged.
- Use `updateInActiveTaskStateByID` for batch changes so that each change uses the method's own format.
- Inactive tasks still appear in the timeline. Use filtering or a column if users need to hide them.
