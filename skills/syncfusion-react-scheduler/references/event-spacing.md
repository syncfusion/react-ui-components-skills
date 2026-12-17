# Event Spacing

## Table of Contents

- [Event Spacing](#event-spacing)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Properties](#properties)
  - [Scheduler and View Settings](#scheduler-and-view-settings)
  - [Views That Apply Spacing](#views-that-apply-spacing)
  - [Minimal Working Sample](#minimal-working-sample)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

Event spacing sets the space between events, and the space kept free at the start and end of each track. A track is a day column in the Day, Week and Work Week views. It is a level of the all-day row, Month, or Timeline views. Use it to give events room to breathe, or to keep a margin at the edges of a track.

## When to Use

Suggest event spacing when the user needs to:
- Add a gap between stacked or side-by-side events.
- Keep free space before the first column or level, or after the last one.
- Use different spacing for different views.

Do not suggest event spacing to reserve preparation or cleanup time for an appointment. Use EventBuffer for that, because EventBuffer takes part in conflict detection. Spacing never moves an event on the time axis.

## Properties

`eventSpacing` is a property of `ScheduleComponent`. It has three fields, and each one accepts a number or `null`:

| Field | Meaning |
|-------|---------|
| `gap` | Space between two adjacent events on the stacking axis. It is never added before the first or after the last event. |
| `leadingSpace` | Space reserved before the first column or level of a track. |
| `trailingSpace` | Space reserved after the last column or level. It stays free when the track is full. |

Rules that apply to every field:
- `null` (the default) uses the built-in space of the view.
- Values must be finite numbers greater than or equal to `0`. A non-negative numeric string is converted to a number.
- Any other value (negative, `NaN`, infinite, or another type) is silently treated as `0`.

The default is `{ gap: null, leadingSpace: null, trailingSpace: null }`.

## Scheduler and View Settings

Set the values for all views on the Scheduler. Set them on one view with `views[i].eventSpacing` to override the Scheduler value for that view only:

```tsx
<ScheduleComponent
  eventSpacing={{ gap: 4, leadingSpace: 8, trailingSpace: 8 }}
>
  <ViewsDirective>
    <ViewDirective option="Week" eventSpacing={{ gap: 2 }} />
    <ViewDirective option="TimelineWeek" />
  </ViewsDirective>
</ScheduleComponent>
```

The Week view uses `gap: 2`. Its `leadingSpace` and `trailingSpace` are not set, so they use the Scheduler values (`8` each). The rule works field by field: a view field that is set wins, and a view field that is `null` or missing falls back to the Scheduler field. When both are `null`, the built-in space of the view is used.

## Views That Apply Spacing

| View | Applies spacing |
|------|-----------------|
| Day, Week, Work Week | Yes. The stacking axis is the day column. |
| Month | Yes. |
| Timeline Day, Timeline Week, Timeline Work Week, Timeline Month, Timeline Year | Yes. |
| All-day row | Yes. The track is the all-day row. |
| Agenda, Year, Month Agenda | No. These views ignore the values, so they look the same with or without spacing. |

## Minimal Working Sample

```tsx
import * as React from 'react';
import {
  ScheduleComponent,
  ViewsDirective,
  ViewDirective,
  Day,
  Week,
  Month,
  TimelineViews,
  ResourcesDirective,
  ResourceDirective,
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
    StartTime: new Date(2026, 2, 25, 9, 0),
    EndTime: new Date(2026, 2, 25, 10, 0),
    RoomId: 2
  }
];

const App = () => (
  <ScheduleComponent
    height="600px"
    selectedDate={new Date(2026, 2, 25)}
    currentView="Week"
    eventSpacing={{ gap: 4, leadingSpace: 8, trailingSpace: 8 }}
    group={{ resources: ['Rooms'] }}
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
      />
    </ResourcesDirective>
    <ViewsDirective>
      <ViewDirective option="Day" />
      <ViewDirective option="Week" />
      <ViewDirective option="Month" />
      <ViewDirective option="TimelineWeek" />
    </ViewsDirective>
    <Inject services={[Day, Week, Month, TimelineViews]} />
  </ScheduleComponent>
);

export default App;
```

## Generation Rules

When generating an event spacing sample:
1. Put `eventSpacing` directly on `ScheduleComponent`, with only the keys `gap`, `leadingSpace`, and `trailingSpace`. Do not invent other keys.
2. Put a per-view override on `ViewDirective` as `eventSpacing`, not on `ScheduleComponent`.
3. Use numbers in pixels, or `null` to keep the built-in space.
4. Inject the view services the sample declares. Spacing needs no separate module.
5. Do not add spacing to an Agenda, Year, or Month Agenda sample as a visual change, because those views ignore it.

## Behavior and Constraints

- Spacing changes only the space between and around events. The event start and end times do not change.
- A click, tap, or drop in a spacing area acts on the cell beneath it.
- The value `null` on the Scheduler or on a view means the built-in space, which can differ from `0`.
