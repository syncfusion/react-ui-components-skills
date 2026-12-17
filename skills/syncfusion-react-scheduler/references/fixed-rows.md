# Fixed Rows

## Table of Contents

- [Fixed Rows](#fixed-rows)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Required Configuration](#required-configuration)
  - [Marking Rows as Fixed in Data](#marking-rows-as-fixed-in-data)
  - [Separator Settings](#separator-settings)
  - [User Pin and Unpin](#user-pin-and-unpin)
  - [Action Events](#action-events)
  - [Minimal Working Sample](#minimal-working-sample)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

Fixed rows keep chosen resource rows at the top of the timeline content area. The fixed region stays in view while the rest of the rows scroll vertically. Use it to keep important rooms, teams, or machines visible while the user scrolls through the others.

## When to Use

Suggest fixed rows when the user needs to:
- Keep one or more resource rows visible at the top of a timeline view.
- Let users pin and unpin rows at run time.
- Set the initial fixed rows from the resource data.

Fixed rows apply only to the timeline views. Do not suggest them for Day, Week, Month, or Agenda views.

## Required Configuration

Three things must be set:

1. Enable the feature with `group.fixedRows.enable` on the Scheduler or on a view.
2. Inject the `FixedRows` module. Inject it only when `enable` is `true`.
3. Use timeline views with resource grouping. The `group.resources` list must name the grouped resources.

```tsx
const group = {
  resources: ['Rooms'],
  fixedRows: { enable: true, showSeparator: true }
};
```

The default is `{ enable: false, showSeparator: true }`. When `enable` is `true` and `FixedRows` is not injected, the Scheduler logs a development warning and the fixed region stays empty.

## Marking Rows as Fixed in Data

The resource data can mark rows as fixed. Map the field with `fixedField` on the resource directive. The default field name is `Fixed`.

```tsx
const rooms = [
  { Text: 'Room 1', Id: 1, Fixed: true },
  { Text: 'Room 2', Id: 2, Fixed: false }
];

<ResourcesDirective>
  <ResourceDirective
    field="RoomId"
    title="Room"
    name="Rooms"
    dataSource={rooms}
    textField="Text"
    idField="Id"
    fixedField="Fixed"
  />
</ResourcesDirective>
```

The Scheduler reads this field and never writes the fixed state back to the data.

When a parent resource row is fixed, its whole subtree is fixed with it. A fixed row inside a fixed parent belongs to that block and does not form a separate block.

## Separator Settings

The separator is a strip between the fixed region and the scrolling region. It appears only while at least one fixed row is visible.

| Option | Purpose |
|--------|---------|
| `showSeparator` | Shows or hides the plain separator. The default is `true`. |
| `separatorTemplate` | Replaces the whole strip with one full-width row. |
| `separatorPanelTemplate` | Customizes the part under the resource column. It does not scroll horizontally. |
| `separatorTimeTemplate` | Customizes the part under the time slots. It scrolls horizontally with the time axis. |

Use `separatorTemplate` for one custom strip, or the two part templates for a split strip.

## User Pin and Unpin

Add a pin control to the resource header with `resourceHeaderTemplate`. The template context gives the state and the actions:

| Context field | Meaning |
|---------------|---------|
| `isFixed` | `true` when the row is fixed. |
| `fixedIndex` | Position of the row in the fixed region. |
| `canPin` | `true` when the row can be pinned now. |
| `canUnpin` | `true` when the row can be unpinned now. |
| `path` | Names of the parent rows. |
| `pin()` | Pins the row and its subtree. |
| `unpin()` | Returns the fixed block to the scrolling region. |

A user pin or unpin stays in effect until the `fixedField` value of that row changes in the data. A data change then replaces the user choice.

## Action Events

Pin and unpin raise action events through `actionBegin` and `actionComplete`. Check `args.requestType`:

| `requestType` | When it is raised |
|---------------|-------------------|
| `resourceFix` | Before a row is pinned. Cancellable in `actionBegin`. |
| `resourceFixed` | After a row is pinned. |
| `resourceUnfix` | Before a row is unpinned. Cancellable in `actionBegin`. |
| `resourceUnfixed` | After a row is unpinned. |

The args include `cause`, `isUserInitiated`, `fixedResources`, and `fixedIndex`.

## Minimal Working Sample

```tsx
import * as React from 'react';
import {
  ScheduleComponent,
  ViewsDirective,
  ViewDirective,
  ResourcesDirective,
  ResourceDirective,
  TimelineViews,
  TimelineMonth,
  FixedRows,
  Inject
} from '@syncfusion/ej2-react-schedule';

const rooms = [
  { Text: 'Room 1', Id: 1, Color: '#1aaa55', Fixed: true },
  { Text: 'Room 2', Id: 2, Color: '#357cd2', Fixed: false },
  { Text: 'Room 3', Id: 3, Color: '#e8115b', Fixed: false }
];

const events = [
  {
    Id: 1,
    Subject: 'Board meeting',
    StartTime: new Date(2026, 2, 25, 9, 0),
    EndTime: new Date(2026, 2, 25, 11, 0),
    RoomId: 1
  }
];

const App = () => (
  <ScheduleComponent
    height="600px"
    selectedDate={new Date(2026, 2, 25)}
    currentView="TimelineWeek"
    group={{ resources: ['Rooms'], fixedRows: { enable: true, showSeparator: true } }}
    eventSettings={{ dataSource: events }}
  >
    <ResourcesDirective>
      <ResourceDirective
        field="RoomId"
        title="Room"
        name="Rooms"
        dataSource={rooms}
        textField="Text"
        idField="Id"
        colorField="Color"
        fixedField="Fixed"
      />
    </ResourcesDirective>
    <ViewsDirective>
      <ViewDirective option="TimelineWeek" />
      <ViewDirective option="TimelineMonth" />
    </ViewsDirective>
    <Inject services={[TimelineViews, TimelineMonth, FixedRows]} />
  </ScheduleComponent>
);

export default App;
```

## Generation Rules

When generating a fixed rows sample:
1. Put `fixedRows` inside `group`, next to `resources`. Use only the documented keys: `enable`, `showSeparator`, `separatorTemplate`, `separatorPanelTemplate`, and `separatorTimeTemplate`.
2. Inject `FixedRows` only when `fixedRows.enable` is `true`.
3. Use only timeline views. Do not add `fixedRows` to Day, Week, Month, or Agenda views.
4. Map the fixed state with `fixedField` on the resource directive when the rows start fixed.
5. For a pin button, use `resourceHeaderTemplate` and the context fields in the table above. Do not invent other context fields.
6. Use `getFixedResources()` on the Scheduler reference to read the fixed rows.

## Behavior and Constraints

- `getFixedResources()` returns an empty list in non-timeline views, when `fixedRows.enable` is `false` for the active view, or when `FixedRows` is not injected.
- The fixed state is kept per view. Each view reads its own `group.fixedRows` setting.
- Drag, resize, and cell selection work in both the fixed region and the scrolling region.
