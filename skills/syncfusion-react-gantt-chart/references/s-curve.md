# S-Curve in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Enable S-Curve](#enable-s-curve)
- [sCurveSettings Reference](#scurvesettings-reference)
- [Customize the S-Curve Tooltip](#customize-the-s-curve-tooltip)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

The S-Curve shows cumulative project performance over the timeline. It draws an overlay on the chart with one or both of these datasets:

- **Progress** — cumulative earned progress over time.
- **Duration** — cumulative scheduled duration over time.

The curve uses child tasks that have a valid start date and duration.

---

## Enable S-Curve

1. Inject the `SCurve` module.
2. Set `sCurveSettings.visible` to `true`.
3. Add one entry to `sCurveSettings.dataSet` for each curve.

```tsx
import * as React from 'react';
import { GanttComponent, Inject, Edit, Toolbar, SCurve, Selection, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-gantt';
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
  const sCurveSettings = {
    visible: true,
    dataSet: [
      { field: 'Progress', color: '#4CAF50' },
      { field: 'Duration', color: '#2196F3' }
    ]
  };

  return (
    <GanttComponent
      dataSource={data}
      taskFields={taskFields}
      sCurveSettings={sCurveSettings}
      treeColumnIndex={1}
      timelineSettings={{ topTier: { unit: 'Week' }, bottomTier: { unit: 'Day' } }}
      splitterSettings={{ columnIndex: 2 }}
      projectStartDate={new Date(2025, 11, 28)}
      projectEndDate={new Date(2026, 1, 15)}
      height="450px"
    >
      <ColumnsDirective>
        <ColumnDirective field="TaskID" headerText="ID" width="70" />
        <ColumnDirective field="TaskName" headerText="Task Name" width="220" />
        <ColumnDirective field="StartDate" headerText="Start Date" width="130" format="yMd" />
        <ColumnDirective field="Duration" headerText="Duration" width="100" />
        <ColumnDirective field="Progress" headerText="Progress (%)" width="120" />
      </ColumnsDirective>
      <Inject services={[Edit, SCurve, Toolbar, Selection]} />
    </GanttComponent>
  );
}
```

---

## sCurveSettings Reference

| Property | Type | Description |
|---|---|---|
| `visible` | `boolean` | Shows or hides the S-Curve. |
| `dataSet` | `object[]` | One entry per curve. |
| `dataSet[].field` | `'Progress'` \| `'Duration'` | The dataset type. |
| `dataSet[].color` | `string` | Line and marker color for that dataset. |

---

## Customize the S-Curve Tooltip

Set `tooltipSettings.sCurve` to a template string. The template receives these fields:

| Field | Description |
|---|---|
| `field` | `Progress` or `Duration`. |
| `name` | Display name of the dataset. |
| `date` | Timeline date of the data point. Format it with `this.getFormatedDate(date)`. |
| `percentage` | Cumulative percentage at that date. |
| `value` | Cumulative duration value. Available only for the `Duration` dataset. |

```tsx
const tooltipSettings = {
  sCurve: '<div>${field}<br/>Date: ${this.getFormatedDate(date)}<br/>Percentage: ${percentage}%</div>'
};

<GanttComponent dataSource={data} taskFields={taskFields} sCurveSettings={sCurveSettings} tooltipSettings={tooltipSettings}>
  <Inject services={[SCurve]} />
</GanttComponent>
```

---

## Limitations and Pitfalls

- With `loadChildOnDemand` enabled, the S-Curve does not render. Not all records are loaded when the curve is calculated.
- Inject `SCurve`. Without it, `sCurveSettings` has no effect.
- Tasks without a valid start date or duration do not contribute to the curve.
