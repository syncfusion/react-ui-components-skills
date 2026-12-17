# Scroll Tracker and Partner Schedulers

## Table of Contents

- [Scroll Tracker and Partner Schedulers](#scroll-tracker-and-partner-schedulers)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Required Configuration](#required-configuration)
  - [Reading and Setting the Scroll Position](#reading-and-setting-the-scroll-position)
  - [Scrolling to a Target](#scrolling-to-a-target)
  - [The scrollChange Event](#the-scrollchange-event)
  - [Minimal Working Sample: Two Synchronized Schedulers](#minimal-working-sample-two-synchronized-schedulers)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

The Scroll Tracker reports the scroll position of the Scheduler and lets the application set it. Use it to keep two Schedulers in step, for example a partner view that shows the same resources and dates. It can also jump the view to a date, a resource, or an event.

## When to Use

Suggest the Scroll Tracker when the user needs to:
- Keep two or more timeline views scrolled to the same position.
- Scroll a Scheduler to a given date, resource, or event from a button or a list.
- Save and restore the scroll position of a Scheduler.

## Required Configuration

Inject the `ScrollTracker` module with the view services:

```tsx
import { ScrollTracker } from '@syncfusion/ej2-react-schedule';

<Inject services={[TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, ScrollTracker]} />
```

## Reading and Setting the Scroll Position

| Method | Purpose |
|--------|---------|
| `getScrollPosition(region?)` | Returns `{ top, left }` in CSS pixels. The default region is `Content`. |
| `setScrollPosition({ top, left, region })` | Sets the offset of a region. Omit `top` or `left` to keep the current value. |

Offsets are measured from the start edge, so `left` also works in RTL.

Regions:

| Region | Meaning |
|--------|---------|
| `Content` | The main scrollable content area. |
| `Fixed` | The fixed-rows region of the timeline views. See [fixed-rows.md](fixed-rows.md). |
| `AgendaList` | The event list under the grid in Month Agenda. |

## Scrolling to a Target

`scrollToTarget(options)` scrolls to the first match of these options:

| Option | Meaning |
|--------|---------|
| `date` | Scrolls to the column or row that contains the date. |
| `resourceId` | Scrolls to the resource with this ID. |
| `groupName` | The group name of the resource, used with `resourceId`. |
| `eventId` | Scrolls to the event with this ID. |
| `eventStart` | Helps locate an event that is not loaded yet. |
| `navigate` | When `true` (the default), navigates to the date if it is outside the current range. |

## The scrollChange Event

`scrollChange` is raised at most once per frame while the content scrolls. It is raised once more with `isSettled: true` when scrolling stops.

| Arg | Meaning |
|-----|---------|
| `position` | The current `{ top, left }`. |
| `previousPosition` | The previous `{ top, left }`. |
| `region` | The region that changed: `Content`, `Fixed`, or `AgendaList`. |
| `isSettled` | `true` when the position has stopped changing. |
| `cause` | Why it changed: `User`, `Programmatic`, `Navigation`, or `Layout`. |

## Minimal Working Sample: Two Synchronized Schedulers

Each Scheduler forwards its scroll position to the other one. A flag stops the forwarded change from being sent back. The handlers read the refs when the event fires, so the refs are set by then:

```tsx
import * as React from 'react';
import {
  ScheduleComponent,
  ViewsDirective,
  ViewDirective,
  TimelineViews,
  TimelineMonth,
  TimelineYear,
  Resize,
  DragAndDrop,
  ScrollTracker,
  Inject
} from '@syncfusion/ej2-react-schedule';

const events = [
  {
    Id: 1,
    Subject: 'Shift',
    StartTime: new Date(2026, 2, 25, 9, 0),
    EndTime: new Date(2026, 2, 25, 17, 0),
    RoomId: 1
  }
];

const App = () => {
  const first = React.useRef<ScheduleComponent>(null);
  const second = React.useRef<ScheduleComponent>(null);
  const syncing = React.useRef<boolean>(false);

  const forward = (target: React.RefObject<ScheduleComponent>, args: any): void => {
    if (syncing.current) {
      return;
    }
    syncing.current = true;
    target.current.setScrollPosition({ top: args.position.top, left: args.position.left });
    requestAnimationFrame(() => { syncing.current = false; });
  };

  return (
    <div style={{ display: 'grid', gap: 16 }}>
      <button type="button" onClick={() => first.current.scrollToTarget({ date: new Date(2026, 2, 25, 9, 0) })}>
        Scroll both to 9 AM
      </button>
      <ScheduleComponent
        ref={first}
        height="350px"
        selectedDate={new Date(2026, 2, 25)}
        currentView="TimelineDay"
        eventSettings={{ dataSource: events }}
        scrollChange={(args: any) => forward(second, args)}
      >
        <ViewsDirective>
          <ViewDirective option="TimelineDay" />
          <ViewDirective option="TimelineWeek" />
        </ViewsDirective>
        <Inject services={[TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, ScrollTracker]} />
      </ScheduleComponent>
      <ScheduleComponent
        ref={second}
        height="350px"
        selectedDate={new Date(2026, 2, 25)}
        currentView="TimelineDay"
        eventSettings={{ dataSource: events }}
        scrollChange={(args: any) => forward(first, args)}
      >
        <ViewsDirective>
          <ViewDirective option="TimelineDay" />
          <ViewDirective option="TimelineWeek" />
        </ViewsDirective>
        <Inject services={[TimelineViews, TimelineMonth, TimelineYear, Resize, DragAndDrop, ScrollTracker]} />
      </ScheduleComponent>
    </div>
  );
};

export default App;
```

The partner-scheduler demo in the source uses the same pattern: each handler calls `setScrollPosition` on the other Scheduler, and a flag blocks the reply.

## Generation Rules

When generating a scroll tracker sample:
1. Inject `ScrollTracker` with the view services.
2. Use only the documented methods (`getScrollPosition`, `setScrollPosition`, `scrollToTarget`) and the `scrollChange` event.
3. Use only the documented regions: `Content`, `Fixed`, and `AgendaList`.
4. Guard the forwarding handler with a flag, so that two Schedulers do not call each other forever.
5. Do not add scroll arguments that are not in the documented interfaces.

## Behavior and Constraints

- `scrollChange` is raised during scrolling. Keep its handler short, because it runs often.
- The `setScrollPosition` call on the other Scheduler can raise its own `scrollChange`. The flag stops that echo.
