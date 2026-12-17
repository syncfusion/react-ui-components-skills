# Rollup Tasks in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Enable Rollups](#enable-rollups)
- [Rendering Behavior](#rendering-behavior)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

Rollup tasks show selected child tasks on the parent taskbar. Users see the key child schedules without expanding the hierarchy. Child tasks that are not marked as rollups keep their normal rows.

---

## Enable Rollups

1. Map a boolean field to `taskFields.isRollup`. The value `true` marks a child as a rollup.
2. Set `showRollups={true}` on the component.
3. Inject `Edit` and enable `allowTaskbarEditing` if users change child schedules. Changes to a rollup child appear in its rollup.

```tsx
import * as React from 'react';
import { GanttComponent, Inject, Edit, EditSettingsModel } from '@syncfusion/ej2-react-gantt';
import { data } from './datasource';

function App() {
  const taskFields = {
    id: 'TaskID',
    name: 'TaskName',
    startDate: 'StartDate',
    endDate: 'EndDate',
    duration: 'Duration',
    progress: 'Progress',
    parentID: 'ParentID',
    isRollup: 'IsRollup'
  };
  const editSettings: EditSettingsModel = { allowEditing: true, allowTaskbarEditing: true };

  return (
    <GanttComponent
      dataSource={data}
      taskFields={taskFields}
      showRollups={true}
      editSettings={editSettings}
      height="450px"
    >
      <Inject services={[Edit]} />
    </GanttComponent>
  );
}
```

```ts
export let data: Object[] = [
  { TaskID: 1, TaskName: 'Design', StartDate: new Date('04/01/2024'), EndDate: new Date('04/18/2024') },
  { TaskID: 2, TaskName: 'Create wireframes', ParentID: 1, StartDate: new Date('04/02/2024'), Duration: 4, Progress: 50, IsRollup: true },
  { TaskID: 3, TaskName: 'Review requirements', ParentID: 1, StartDate: new Date('04/08/2024'), Duration: 3, Progress: 25, IsRollup: false },
  { TaskID: 4, TaskName: 'Prepare design assets', ParentID: 1, StartDate: new Date('04/11/2024'), Duration: 5, Progress: 10, IsRollup: true }
];
```

---

## Rendering Behavior

- With `showRollups` enabled, children with `IsRollup: true` appear on the parent taskbar.
- Children with `IsRollup: false` appear only in their own rows.
- Rollups stay on the parent taskbar whether the parent is expanded or collapsed.
- Drag and resize changes to a rollup child update its rollup.

---

## Limitations and Pitfalls

- When the parent is a multi-taskbar parent and is collapsed, rollups are not shown. Expand the parent to see them.
- Without `showRollups={true}`, `isRollup` has no visual effect.
- Map `isRollup` in `taskFields`. A column named `IsRollup` alone does not create a rollup.
