# Summary Row, Summary Column, and Group Summary

## Table of Contents

- [Summary Row, Summary Column, and Group Summary](#summary-row-summary-column-and-group-summary)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Required Configuration](#required-configuration)
  - [Summary Row](#summary-row)
  - [Summary Column](#summary-column)
  - [Group Summary](#group-summary)
  - [Filling the Cells](#filling-the-cells)
  - [Methods and Click Handling](#methods-and-click-handling)
  - [Minimal Working Sample](#minimal-working-sample)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

The Scheduler draws summary cells along the edges of the content area. The application supplies the values. There are three summary elements:

- The **summary row** is a row at the bottom of the content area. Each cell covers a time range.
- The **summary column** is a column at the trailing edge of the content area. Each cell covers rows of the time axis.
- The **group summary** turns the parent resource row of a resource level into a summary of its children. It applies to the timeline views.

## When to Use

Suggest these features when the user needs to:
- Show totals, counts, or capacity per day, hour, or resource.
- Show a per-resource total on a parent row in a timeline view.
- Show a running total under a timeline or down the side of a day or week view.

The Scheduler calculates the layout and the time range of each cell. It does not calculate the value. The application computes the value, for example a count of events, and sets it in `renderSummaryCell`.

## Required Configuration

Inject the `Summary` module. It is the single injectable module for all three summary elements.

```tsx
import { Summary } from '@syncfusion/ej2-react-schedule';

<Inject services={[Day, Week, WorkWeek, TimelineViews, Summary]} />
```

Enable the elements with these properties on `ScheduleComponent`, or on a view:

```tsx
<ScheduleComponent
  summaryRow={{ enable: true, cellUnit: 'Date' }}
  summaryColumn={{ enable: true, cellUnit: 'Slot' }}
  groupSummary={{ enable: true, resources: ['Rooms'] }}
/>
```

Each property defaults to `enable: false`. When no element is enabled, the Scheduler does not render the summary and does not raise the summary events.

## Summary Row

`summaryRow` has these options:

| Option | Meaning |
|--------|---------|
| `enable` | Shows the row, with its label cell, at the bottom of the content area. |
| `cellUnit` | The time covered by one cell in the timeline views. Values: `Slot`, `Hour`, `Date`, `Week`, `Month`, `Year`. The default covers one bottom header tier of the view. |
| `template` | Customizes each row cell. |
| `labelTemplate` | Customizes the label cell. It is rendered with an empty context. |
| `totalTemplate` | Customizes the grand total cell. It appears only when `summaryColumn` is also enabled. |

A `cellUnit` that the active view does not allow falls back to the default.

## Summary Column

`summaryColumn` has these options:

| Option | Meaning |
|--------|---------|
| `enable` | Shows the column, with its label cell, at the trailing edge of the content area. |
| `cellUnit` | How many time-axis rows one cell covers. Values: `Slot`, `MajorSlot`. It applies to the Day, Week, and Work Week views only. |
| `template` | Customizes each column cell. |
| `labelTemplate` | Customizes the label cell. |

The Month view and the timeline views have a fixed unit, and they ignore `cellUnit` for the column.

## Group Summary

`groupSummary` has these options:

| Option | Meaning |
|--------|---------|
| `enable` | Turns the group summary on. |
| `resources` | The names of the grouped resources whose parent rows show the summary, as in `group.resources`. Each parent row summarizes all of its descendants at every depth. An empty or unset list uses every level that has child levels. Unknown names and the last level are ignored. |
| `cellUnit` | The time covered by one group summary cell, in the timeline views. Same values as `summaryRow.cellUnit`. |
| `template` | Customizes each group summary cell. |

Group summary needs two or more resource levels. It does not apply in group adaptive layout.

## Filling the Cells

The Scheduler raises `renderSummaryCell` for each summary element. The `mode` argument has two values:

| `mode` | When it is raised |
|--------|-------------------|
| `Initial` | After the layout is drawn. The cells are blank. |
| `Refresh` | After the events are rendered or refreshed. Use this mode to compute values. |

The `renderType` argument says which element is being drawn: `SummaryRow`, `SummaryColumn`, `SummaryTotal`, `SummaryRowLabel`, `SummaryColumnLabel`, or `GroupSummary`.

Other args:
- `element` is the cell element.
- `startTime` and `endTime` give the time range of the cell. The end is exclusive.
- `visibleHours` gives the visible hours, so that a cell can count only working time.
- `text` is applied to the cell as plain text after the event, when no template is set.

Set `args.text` to show a value. Use `args.startTime` and `args.endTime` to count the events in the cell.

## Methods and Click Handling

| Member | Purpose |
|--------|---------|
| `summaryCellClick` event | Raised when a summary cell is clicked. Args: `renderType`, `element`, `startTime`, `endTime`, `groupIndex`, `resourceData`, `eventData`. |
| `refreshSummary(cell?)` | Refreshes one cell, or all summary cells when no cell is passed. Pass an element, a `renderSummaryCell` args object, or a `summaryCellClick` args object. |
| `getSummaryCellDetails(element)` | Returns the `renderSummaryCell` args for a summary cell element. |

Call `refreshSummary()` to recalculate the values after the data that the cells depend on changes.

## Minimal Working Sample

```tsx
import * as React from 'react';
import {
  ScheduleComponent,
  ViewsDirective,
  ViewDirective,
  ResourcesDirective,
  ResourceDirective,
  Day,
  Week,
  TimelineViews,
  Summary,
  Inject
} from '@syncfusion/ej2-react-schedule';

const rooms = [
  { Text: 'Room 1', Id: 1, Color: '#1aaa55' },
  { Text: 'Room 2', Id: 2, Color: '#357cd2' }
];

const events = [
  {
    Id: 1,
    Subject: 'Design review',
    StartTime: new Date(2026, 2, 25, 9, 0),
    EndTime: new Date(2026, 2, 25, 11, 0),
    RoomId: 1
  },
  {
    Id: 2,
    Subject: 'Sprint planning',
    StartTime: new Date(2026, 2, 25, 10, 0),
    EndTime: new Date(2026, 2, 25, 12, 0),
    RoomId: 2
  }
];

const renderSummaryCell = (args: any): void => {
  if (args.renderType === 'SummaryColumn' || args.renderType === 'SummaryRow') {
    const count: number = events.filter((event: any) =>
      event.StartTime < args.endTime && event.EndTime > args.startTime
    ).length;
    args.text = String(count);
  }
};

const App = () => (
  <ScheduleComponent
    height="600px"
    selectedDate={new Date(2026, 2, 25)}
    currentView="Week"
    eventSettings={{ dataSource: events }}
    summaryRow={{ enable: true, cellUnit: 'Date' }}
    summaryColumn={{ enable: true, cellUnit: 'Slot' }}
    renderSummaryCell={renderSummaryCell}
  >
    <ViewsDirective>
      <ViewDirective option="Day" />
      <ViewDirective option="Week" />
    </ViewsDirective>
    <Inject services={[Day, Week, TimelineViews, Summary]} />
  </ScheduleComponent>
);

export default App;
```

## Generation Rules

When generating a summary sample:
1. Inject `Summary` whenever any summary element is enabled.
2. Put `summaryRow`, `summaryColumn`, and `groupSummary` on `ScheduleComponent` or on a `ViewDirective`, with only the documented keys.
3. Use only the documented `cellUnit` values for each element. `summaryRow` accepts `Slot`, `Hour`, `Date`, `Week`, `Month`, and `Year`. `summaryColumn` accepts `Slot` and `MajorSlot`.
4. Compute the values in `renderSummaryCell` with `args.startTime` and `args.endTime`, and set `args.text`.
5. Use `groupSummary.resources` only with grouped resources that have at least two levels.
6. Do not invent summary events or methods. The events are `renderSummaryCell` and `summaryCellClick`. The methods are `refreshSummary` and `getSummaryCellDetails`.

## Behavior and Constraints

- Summary cells show values that the application provides. The Scheduler does not add up events by itself.
- Summary text comes from the event data. Treat it as display text only, and escape it when it is built from user input.
- When `summaryRow.cellUnit` or `summaryColumn.cellUnit` is not allowed in the active view, the default is used.
