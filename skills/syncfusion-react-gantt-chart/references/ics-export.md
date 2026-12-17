# ICS Export in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Enable ICS Export](#enable-ics-export)
- [icsExport Options](#icsexport-options)
- [Include Summary Tasks, Milestones, and Unscheduled Tasks](#include-summary-tasks-milestones-and-unscheduled-tasks)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

The `icsExport` method writes task schedules to an iCalendar (`.ics`) file. Outlook, Google Calendar, and Apple Calendar can import the file.

Export runs when the user clicks a toolbar item. The click handler calls `icsExport`.

---

## Enable ICS Export

1. Inject `IcsExport` and `Toolbar`.
2. Set `allowIcsExport={true}`.
3. Add `'IcsExport'` to `toolbar`.
4. In `toolbarClick`, call `icsExport()` when `args.item.id` is `<ganttId>_icsexport`.

```tsx
import * as React from 'react';
import { GanttComponent, Inject, Toolbar, IcsExport, TaskFieldsModel } from '@syncfusion/ej2-react-gantt';
import { ClickEventArgs } from '@syncfusion/ej2-navigations';
import { GanttData } from './datasource';

function App() {
  let gantt: GanttComponent | null = null;
  const taskFields: TaskFieldsModel = {
    id: 'TaskID',
    name: 'TaskName',
    startDate: 'StartDate',
    duration: 'Duration',
    parentID: 'ParentID'
  };
  const toolbarClick = (args: ClickEventArgs): void => {
    if (gantt && args.item.id === 'Gantt_icsexport') {
      gantt.icsExport();
    }
  };

  return (
    <GanttComponent
      id="Gantt"
      ref={(instance: GanttComponent | null) => { gantt = instance; }}
      dataSource={GanttData}
      taskFields={taskFields}
      projectStartDate={new Date('2026-04-05')}
      projectEndDate={new Date('2026-04-30')}
      height="450px"
      allowIcsExport={true}
      toolbar={['IcsExport']}
      toolbarClick={toolbarClick}
    >
      <Inject services={[Toolbar, IcsExport]} />
    </GanttComponent>
  );
}
```

---

## icsExport Options

Pass an options object to `icsExport(options)`.

| Property | Type | Default | Description |
|---|---|---|---|
| `fileName` | `string` | Not stated in the source | Name of the exported file. |
| `includeSummaryTasks` | `boolean` | `false` | Adds parent (summary) tasks to the file. |
| `includeMilestones` | `boolean` | `false` | Adds milestone tasks to the file. |
| `includeUnscheduledTasks` | `boolean` | `false` | Adds tasks without a complete schedule. |
| `timezone` | `string` | Not stated in the source | Source time zone used when writing task dates. |

```ts
gantt.icsExport({
  fileName: 'project-schedule.ics',
  includeSummaryTasks: true,
  includeMilestones: true,
  includeUnscheduledTasks: false,
  timezone: 'America/New_York'
});
```

---

## Include Summary Tasks, Milestones, and Unscheduled Tasks

Each option is off by default. Turn one on to add that task type.

- **Summary tasks**: parent tasks that roll up their children. Set `includeSummaryTasks: true`.
- **Milestones**: zero-duration tasks. Map `taskFields.milestone` to the milestone flag, then set `includeMilestones: true`.
- **Unscheduled tasks**: tasks missing a start date, end date, or duration. Set `includeUnscheduledTasks: true`.

```ts
const taskFields = {
  id: 'TaskID',
  name: 'TaskName',
  startDate: 'StartDate',
  duration: 'Duration',
  milestone: 'IsMilestone',
  parentID: 'ParentID'
};

gantt.icsExport({ includeMilestones: true });
```

---

## Limitations and Pitfalls

- Inject `IcsExport`. Without it, the method and the toolbar item do not work.
- Set `allowIcsExport={true}` before using the toolbar item.
- The toolbar click handler must check `args.item.id`. The id follows the pattern `<ganttId>_icsexport`, so the `id` prop must match the id used in the check.
- Summary tasks, milestones, and unscheduled tasks are excluded unless their option is `true`.
