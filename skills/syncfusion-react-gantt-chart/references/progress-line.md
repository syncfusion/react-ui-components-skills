# Progress Line in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Configure the Progress Line](#configure-the-progress-line)
- [progressLine Settings](#progressline-settings)
- [Virtualization](#virtualization)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

The progress line is a continuous line across the chart. It marks a project status date. Compare the completed part of each task with that line to see which tasks are ahead of or behind schedule.

The line refreshes when task data, progress values, or timeline settings change.

---

## Configure the Progress Line

1. Inject the `ProgressLine` module.
2. Set `progressLine.statusDate` to the assessment date.

```tsx
import * as React from 'react';
import { GanttComponent, Inject, Edit } from '@syncfusion/ej2-react-gantt';
import { ProgressLine } from '@syncfusion/ej2-react-gantt';
import { data } from './datasource';

function App() {
  const taskFields = {
    id: 'TaskID',
    name: 'TaskName',
    startDate: 'StartDate',
    duration: 'Duration',
    progress: 'Progress',
    parentID: 'ParentID'
  };
  const progressLine = {
    statusDate: new Date('04/07/2026'),
    lineColor: '#e3165b',
    lineWidth: 2
  };

  return (
    <GanttComponent
      dataSource={data}
      taskFields={taskFields}
      editSettings={{ allowAdding: true, allowEditing: true, allowTaskbarEditing: true }}
      progressLine={progressLine}
      projectStartDate={new Date('04/05/2026')}
      projectEndDate={new Date('04/30/2026')}
      height="450px"
    >
      <Inject services={[Edit, ProgressLine]} />
    </GanttComponent>
  );
}
```

---

## progressLine Settings

| Property | Type | Description |
|---|---|---|
| `statusDate` | `Date` | Reference date for the line. |
| `lineColor` | `string` | Line color. |
| `lineWidth` | `number` | Line width in pixels. |

---

## Virtualization

With virtualization enabled, the line is recalculated as the user scrolls. It stays aligned with the visible rows.

---

## Limitations and Pitfalls

- Inject `ProgressLine`. Without it, `progressLine` has no effect.
- The line depends on `taskFields.progress`. Tasks without progress values do not show progress against the status date.
- Set `projectStartDate` and `projectEndDate` so the status date falls inside the visible timeline.
