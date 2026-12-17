# Event Placement

## Table of Contents

- [Event Placement](#event-placement)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Placement Modes](#placement-modes)
  - [Scheduler and View Settings](#scheduler-and-view-settings)
  - [Default Mode](#default-mode)
  - [Minimal Working Sample](#minimal-working-sample)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

Event placement decides how an event is positioned inside a day cell. The Scheduler reads the start and end time of the event, and the placement mode decides whether the event box follows those exact times or fills the time slots it touches.

## When to Use

Suggest event placement when the user needs to:
- Show an event at its true start and end time inside a timeline cell.
- Make a short event fill whole slots so that it stays easy to click.
- Use one placement mode for one view and another mode for a different view.

Do not suggest event placement to change the time of an event or to add spacing between events. Use `eventSpacing` for spacing, and change the event times in the data for a different schedule.

## Placement Modes

The `EventPlacement` type has two values:

| Value | Behavior |
|-------|----------|
| `Exact` | The event box starts and ends at its true start and end time. |
| `Slot` | The event box fills every slot that it touches. |

Placement applies to the timeline views and to the Month view only. Other views ignore it.

## Scheduler and View Settings

There are two places to set the mode:

- `eventSettings.placement` sets the mode for the Scheduler.
- `views[i].eventPlacement` sets the mode for one view. It takes precedence over `eventSettings.placement`.

```tsx
<ScheduleComponent
  currentView="TimelineWeek"
  eventSettings={{ dataSource: events, placement: 'Exact' }}
>
  <ViewsDirective>
    <ViewDirective option="TimelineWeek" />
    <ViewDirective option="Month" eventPlacement="Slot" />
  </ViewsDirective>
</ScheduleComponent>
```

In this example, the Timeline Week view uses `Exact` from `eventSettings.placement`. The Month view uses `Slot` from its own `eventPlacement`.

Do not confuse these with `eventSettings.spannedEventPlacement`. That property takes `AllDayRow` or `TimeSlot`, and it decides where multi-day events are drawn. It is a different feature.

## Default Mode

When neither setting is set (`null`):
- Timeline Day, Timeline Week, and Timeline Work Week views with the time scale enabled use `Exact`.
- All other applicable views use `Slot`.

Set the mode explicitly when the sample depends on it.

## Minimal Working Sample

```tsx
import * as React from 'react';
import {
  ScheduleComponent,
  ViewsDirective,
  ViewDirective,
  Month,
  TimelineViews,
  TimelineMonth,
  Inject
} from '@syncfusion/ej2-react-schedule';

const events = [
  {
    Id: 1,
    Subject: 'Morning stand-up',
    StartTime: new Date(2026, 9, 14, 9, 0),
    EndTime: new Date(2026, 9, 14, 10, 0)
  },
  {
    Id: 2,
    Subject: 'Workshop',
    StartTime: new Date(2026, 9, 14, 13, 0),
    EndTime: new Date(2026, 9, 14, 17, 30)
  }
];

const App = () => (
  <ScheduleComponent
    height="550px"
    selectedDate={new Date(2026, 9, 14)}
    currentView="TimelineMonth"
    eventSettings={{ dataSource: events, placement: 'Exact' }}
  >
    <ViewsDirective>
      <ViewDirective option="TimelineMonth" />
      <ViewDirective option="Month" eventPlacement="Slot" />
    </ViewsDirective>
    <Inject services={[Month, TimelineViews, TimelineMonth]} />
  </ScheduleComponent>
);

export default App;
```

## Generation Rules

When generating an event placement sample:
1. Set the Scheduler mode with `eventSettings.placement`, and put a per-view override on `ViewDirective` as `eventPlacement`.
2. Use only the values `Exact` and `Slot`. Do not use `spannedEventPlacement` values for this feature.
3. Declare only the views that the sample shows, and inject the services for them. The timeline views need `TimelineViews`, and `TimelineMonth` or `TimelineYear` when those views are used.
4. Do not add placement to Agenda, Day, Week, or Work Week samples as a visible change, because those views do not use it.

## Behavior and Constraints

- With `Exact`, a short event can look narrow. Use `Slot` when narrow boxes are hard to read or click.
- The mode changes how the event box is positioned and sized. It does not change the event data.
- A `null` value on the view falls back to `eventSettings.placement`. A `null` value on both falls back to the default mode.
