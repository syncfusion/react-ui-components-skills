# Drag Restriction with Resources

## Table of Contents

- [Drag Restriction with Resources](#drag-restriction-with-resources)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Required Configuration](#required-configuration)
  - [Restriction Modes](#restriction-modes)
  - [Minimal Working Sample](#minimal-working-sample)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

Drag restriction limits what a drag can change when the events are grouped by resources. A user can move an event in time only, or across resources only. Without a restriction, a drag can change both.

## When to Use

Suggest drag restriction when the user needs to:
- Stop users from moving an appointment to another room, team, or machine by accident.
- Let users move an appointment in time, but keep it on the same resource.
- Let users reassign an appointment to another resource, but keep its time.

Do not suggest drag restriction as a security control. The restriction changes the drag behavior in the browser only. Check the changes on the server before you save them.

## Required Configuration

Set `eventDragRestriction` on `ScheduleComponent`. Inject `DragAndDrop`, because drag must be available:

```tsx
<ScheduleComponent
  group={{ resources: ['Rooms'] }}
  eventDragRestriction="Time"
>
  <Inject services={[Day, Week, TimelineViews, DragAndDrop]} />
</ScheduleComponent>
```

## Restriction Modes

| Value | Behavior |
|-------|----------|
| `None` | The default. The event can move in time and across resources. |
| `Resource` | The event can move across resources only. Its start and end times stay the same. |
| `Time` | The event can move in time only. It stays in its own resource. |

The restriction applies only when the events are grouped by resources, through `group.resources`. It has no effect when the events are not grouped. It also does not apply in group adaptive layout.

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
  DragAndDrop,
  Inject
} from '@syncfusion/ej2-react-schedule';

const rooms = [
  { Text: 'Room 1', Id: 1, Color: '#1aaa55' },
  { Text: 'Room 2', Id: 2, Color: '#357cd2' }
];

const events = [
  {
    Id: 1,
    Subject: 'Interview',
    StartTime: new Date(2026, 2, 25, 10, 0),
    EndTime: new Date(2026, 2, 25, 11, 0),
    RoomId: 1
  }
];

const App = () => (
  <ScheduleComponent
    height="600px"
    selectedDate={new Date(2026, 2, 25)}
    currentView="Week"
    group={{ resources: ['Rooms'] }}
    eventDragRestriction="Time"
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
      <ViewDirective option="TimelineWeek" />
    </ViewsDirective>
    <Inject services={[Day, Week, TimelineViews, DragAndDrop]} />
  </ScheduleComponent>
);

export default App;
```

## Generation Rules

When generating a drag restriction sample:
1. Set `eventDragRestriction` on `ScheduleComponent` only. Use only `None`, `Resource`, or `Time`.
2. Group the events with `group.resources`. Without grouping, the restriction does nothing.
3. Inject `DragAndDrop`.
4. Do not present the restriction as a security control.

## Behavior and Constraints

- The Scheduler keeps the forbidden axis at its original value during the drag. A drop cannot save a change to the restricted axis.
- In `Resource` mode, the start and end times stay as they were. In `Time` mode, the resource stays as it was.
