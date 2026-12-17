# Multiple Baselines in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Map Baseline Fields](#map-baseline-fields)
- [Data Format](#data-format)
- [Save a Baseline with setBaseline](#save-a-baseline-with-setbaseline)
- [Show and Clear Baselines](#show-and-clear-baselines)
- [Customize Baseline Rendering](#customize-baseline-rendering)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

Each task can keep up to six baselines: the primary baseline and five more. Each baseline stores a planned start date, end date, and duration. Use them to compare the current plan with earlier plans.

| Baseline index | Name used in `showBaseline` and `clearBaseline` | Fields |
|---|---|---|
| 0 (primary) | `baseline0` | `baselineStartDate`, `baselineEndDate`, `baselineDuration` |
| 1 | `baseline1` | `baselineStartDate1`, `baselineEndDate1`, `baselineDuration1` |
| 2 | `baseline2` | `baselineStartDate2`, `baselineEndDate2`, `baselineDuration2` |
| 3 | `baseline3` | `baselineStartDate3`, `baselineEndDate3`, `baselineDuration3` |
| 4 | `baseline4` | `baselineStartDate4`, `baselineEndDate4`, `baselineDuration4` |
| 5 | `baseline5` | `baselineStartDate5`, `baselineEndDate5`, `baselineDuration5` |

Set `renderBaseline={true}` so the baselines are drawn.

---

## Map Baseline Fields

Map each field you use in `taskFields`.

```tsx
const taskFields = {
  id: 'TaskID', name: 'TaskName', startDate: 'StartDate', duration: 'Duration',
  progress: 'Progress', parentID: 'ParentID',
  baselineStartDate: 'BaselineStartDate', baselineEndDate: 'BaselineEndDate', baselineDuration: 'BaselineDuration',
  baselineStartDate1: 'BaselineStartDate1', baselineEndDate1: 'BaselineEndDate1', baselineDuration1: 'BaselineDuration1',
  baselineStartDate2: 'BaselineStartDate2', baselineEndDate2: 'BaselineEndDate2', baselineDuration2: 'BaselineDuration2'
};

<GanttComponent dataSource={multipleBaselineData} taskFields={taskFields} renderBaseline={true}
  projectStartDate={new Date('2026-03-15')} projectEndDate={new Date('2026-04-05')} height="450px" />
```

---

## Data Format

Each task record carries its own baseline values. A milestone baseline sets its duration to `0`. Setting start and end to the same day without `Duration: 0` produces a one-day bar, not a milestone.

```ts
export const multipleBaselineData = [
  { TaskID: 1, TaskName: 'Project initiation', StartDate: new Date('2026-03-15'), Duration: 10, Progress: 70 },
  {
    TaskID: 2, TaskName: 'Requirements', StartDate: new Date('2026-03-15'), Duration: 3, Progress: 100, ParentID: 1,
    BaselineStartDate: new Date('2026-03-16'), BaselineEndDate: new Date('2026-03-19'), BaselineDuration: 3,
    BaselineStartDate1: new Date('2026-03-17'), BaselineEndDate1: new Date('2026-03-21'), BaselineDuration1: 3,
    BaselineStartDate2: new Date('2026-03-18'), BaselineEndDate2: new Date('2026-03-22'), BaselineDuration2: 3
  },
  {
    TaskID: 4, TaskName: 'Design review', StartDate: new Date('2026-03-22'), Duration: 0, Progress: 100, ParentID: 1,
    BaselineStartDate: new Date('2026-03-21'), BaselineEndDate: new Date('2026-03-21'), BaselineDuration: 0,
    BaselineStartDate1: new Date('2026-03-22'), BaselineEndDate1: new Date('2026-03-22'), BaselineDuration1: 0,
    BaselineStartDate2: new Date('2026-03-23'), BaselineEndDate2: new Date('2026-03-23'), BaselineDuration2: 0
  }
];
```

---

## Save a Baseline with setBaseline

`setBaseline(baselineIndex)` copies each task's current start date, end date, and duration into that baseline. Use it before a schedule revision to keep the old plan.

- `baselineIndex` accepts `0` to `5`.
- Index `0` is the primary baseline.

```ts
ganttRef.current.setBaseline(2);   // save the current schedule as baseline 2
```

---

## Show and Clear Baselines

| Method | Arguments | Purpose |
|---|---|---|
| `showBaseline(name, show)` | `name`: `'baseline0'` to `'baseline5'`; `show`: `boolean` | Shows or hides one baseline. |
| `clearBaseline(name)` | `name`: `'baseline0'` to `'baseline5'` | Removes the data of one baseline. Other baselines stay. |

```ts
ganttRef.current.showBaseline('baseline1', true);
ganttRef.current.showBaseline('baseline2', false);
ganttRef.current.clearBaseline('baseline2');
```

---

## Customize Baseline Rendering

- `baselineColor` sets the bar color.
- Target the `.e-baseline-bar` CSS class for custom styling.
- Use `queryTaskbarInfo` to change a baseline bar at runtime.
- Use `baselineTemplate` to draw several baselines per task with custom markup. The template receives the task data, so it can read `BaselineStartDate1`, `BaselineDuration1`, and similar fields.

---

## Limitations and Pitfalls

- Without `renderBaseline={true}`, no baseline draws, even when fields are mapped.
- The `baselineN` field names in `taskFields` must match the data. A missing mapping leaves that baseline empty.
- The six baselines are fixed. There is no option for more than five additional baselines.
- Use `baselineDuration` for milestones. Do not rely on the dates alone.
