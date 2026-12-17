# Aggregate Columns in Syncfusion React Gantt Chart

## Table of Contents
- [Overview](#overview)
- [Enable Aggregate Columns](#enable-aggregate-columns)
- [Built-in Aggregate Types](#built-in-aggregate-types)
- [Custom Aggregate](#custom-aggregate)
- [showChildSummary](#showchildsummary)
- [Limitations and Pitfalls](#limitations-and-pitfalls)

---

## Overview

Aggregate columns calculate values from child task records. Results appear in a footer row and, by default, in the summary row of each parent. Use them for totals such as cost, work, or duration without manual analysis.

---

## Enable Aggregate Columns

1. Inject the `Aggregate` module.
2. Define one or more entries in the `aggregates` property. Each entry has a `columns` array.
3. For each column, set `field`, `type`, and `footerTemplate`.

```tsx
import * as React from 'react';
import { GanttComponent, Aggregate, Edit, Toolbar, Sort, Filter, Selection, DayMarkers, Inject } from '@syncfusion/ej2-react-gantt';
import { ganttData } from './datasource';

function App() {
  const aggregates = [{
    showChildSummary: true,
    columns: [{
      type: 'Sum',
      field: 'Cost',
      columnName: 'Cost',
      format: 'C0',
      footerTemplate: 'Phase Cost: ${Sum}'
    }]
  }];
  const taskFields = {
    id: 'TaskID',
    name: 'TaskName',
    parentID: 'ParentID',
    startDate: 'StartDate',
    duration: 'Duration',
    progress: 'Progress',
    dependency: 'Predecessor'
  };

  return (
    <GanttComponent
      dataSource={ganttData}
      taskFields={taskFields}
      aggregates={aggregates}
      treeColumnIndex={1}
      toolbar={['Add', 'Edit', 'Update', 'Delete', 'Cancel']}
      editSettings={{ allowAdding: true, allowEditing: true, allowDeleting: true, allowTaskbarEditing: true }}
      allowSorting={true}
      allowFiltering={true}
      allowSelection={true}
      projectStartDate={new Date('12/30/2025')}
      projectEndDate={new Date('05/30/2026')}
      height="640px"
    >
      <Inject services={[Edit, Aggregate, Toolbar, Sort, Selection, Filter, DayMarkers]} />
    </GanttComponent>
  );
}
```

### Aggregate column properties

| Property | Description |
|---|---|
| `field` | Data field to aggregate. |
| `columnName` | Column the result is shown under. |
| `type` | `Sum`, `Average`, `Min`, `Max`, `Count`, or `Custom`. |
| `format` | Number format, such as `C0` or `N2`. |
| `footerTemplate` | Footer text. Put the placeholder that matches the type in it, such as `${Sum}` for `Sum` or `${Custom}` for `Custom`. |
| `customAggregate` | Function used when `type` is `Custom`. |

---

## Built-in Aggregate Types

| Type | Result |
|---|---|
| `Sum` | Total of the child values. |
| `Average` | Mean of the child values. |
| `Min` | Smallest child value. |
| `Max` | Largest child value. |
| `Count` | Number of child records. |
| `Custom` | Value returned by `customAggregate`. |

---

## Custom Aggregate

Set `type: 'Custom'` and provide `customAggregate`. The function receives the child records. Skip summary rows so they are not counted twice.

```ts
function budgetUtilizationAggregate(data: any): string {
  const records = data.result || data;
  let plannedBudget = 0;
  let actualCost = 0;
  for (let i = 0; i < records.length; i++) {
    if (records[i].isSummaryRow) {
      continue;
    }
    plannedBudget += records[i].PlannedBudget || 0;
    actualCost += records[i].ActualCost || 0;
  }
  return plannedBudget > 0 ? ((actualCost / plannedBudget) * 100).toFixed(1) : '0.0';
}

const aggregates = [
  {
    showChildSummary: true,
    columns: [
      { field: 'PlannedBudget', columnName: 'PlannedBudget', type: 'Sum', format: 'C0', footerTemplate: 'Planned: $${Sum}' },
      { field: 'ActualCost', columnName: 'ActualCost', type: 'Sum', format: 'C0', footerTemplate: 'Actual: $${Sum}' }
    ]
  },
  {
    showChildSummary: true,
    columns: [
      { field: 'ActualCost', columnName: 'ActualCost', type: 'Custom', customAggregate: budgetUtilizationAggregate, footerTemplate: 'Utilization: ${Custom}%' }
    ]
  }
];
```

---

## showChildSummary

`showChildSummary` defaults to `true`. Results then show in the footer row and in each parent's summary row. Set it to `false` to show results only in the footer row.

---

## Limitations and Pitfalls

- Inject `Aggregate`. Without it, `aggregates` has no effect.
- `footerTemplate` placeholders must match the `type`. A `${Sum}` placeholder on a `Count` column shows nothing useful.
- Custom functions must skip `isSummaryRow` records, or parent values are counted twice.
