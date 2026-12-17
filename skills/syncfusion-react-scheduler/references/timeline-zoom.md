# Timeline Zoom

## Table of Contents

- [Timeline Zoom](#timeline-zoom)
  - [Table of Contents](#table-of-contents)
  - [When to Use](#when-to-use)
  - [Required Configuration](#required-configuration)
  - [Zoom Presets](#zoom-presets)
  - [Selecting a Preset](#selecting-a-preset)
  - [User Zoom Gestures](#user-zoom-gestures)
  - [Minimal Working Sample](#minimal-working-sample)
  - [Generation Rules](#generation-rules)
  - [Behavior and Constraints](#behavior-and-constraints)

Timeline zoom lets users move between several levels of detail in a timeline view. Each level is a preset. A preset is a set of view options, such as the timeline view, the cell width, and the time scale. Users change the preset with Ctrl + mouse wheel or with a pinch gesture, and the application can change it with a property.

## When to Use

Suggest timeline zoom when the user needs to:
- Switch between a year, month, week, and day overview of the same resources.
- Let users zoom in on a time range with the mouse wheel or a pinch gesture.
- Provide a fixed set of zoom steps that the application controls.

Do not suggest timeline zoom for the Day, Week, Month, or Agenda views. The feature works only on the timeline views.

## Required Configuration

Timeline zoom is enabled when `zoomLevels` is not empty. Inject the timeline view services that the presets use:

```tsx
import { TimelineViews, TimelineMonth, TimelineYear } from '@syncfusion/ej2-react-schedule';

<Inject services={[TimelineViews, TimelineMonth, TimelineYear]} />
```

The `TimelineZoom` action module is created by the Scheduler. It is not injected by the application.

## Zoom Presets

`zoomLevels` is an ordered list. Each entry needs a `key`. The other fields are the same as a `ViewsModel` entry, such as `option`, `displayName`, `cellWidth`, `timeScale`, `orientation`, and `allowVirtualScrolling`:

```tsx
const zoomLevels: ZoomLevel[] = [
  { key: 'month-compact', option: 'TimelineMonth', displayName: 'Month', cellWidth: 50, allowVirtualScrolling: true },
  { key: 'week-medium', option: 'TimelineWeek', displayName: 'Week', cellWidth: 80,
    timeScale: { enable: true, interval: 60 }, allowVirtualScrolling: true },
  { key: 'day-wide', option: 'TimelineDay', displayName: 'Day', cellWidth: 120,
    timeScale: { enable: true, interval: 60 }, allowVirtualScrolling: true }
];
```

The order matters. The first preset is the broadest, and the last preset is the finest. The Ctrl + mouse wheel and pinch gestures move through the list in that order.

## Selecting a Preset

`zoomLevel` holds the `key` of the active preset:

- When `zoomLevel` is not set, the first valid preset is selected during the first render.
- When `zoomLevel` names a key that is not in `zoomLevels`, the Scheduler logs a warning and uses the first valid preset.
- Setting `zoomLevel` to a new key changes the preset at run time.

```tsx
const [zoomKey, setZoomKey] = React.useState<string>('week-medium');

<ScheduleComponent zoomLevels={zoomLevels} zoomLevel={zoomKey} />
```

When users zoom with the wheel or pinch, the Scheduler updates its own `zoomLevel` value. If the application also keeps the key in React state, a re-render can set the old key again. Read the active key from the Scheduler instance (`zoomLevel` property) to stay in step. The public API has no zoom-change event.

## User Zoom Gestures

- **Ctrl + mouse wheel** moves one preset at a time.
- **Pinch** on a touch device moves between presets when the distance between the two fingers changes enough.

The Scheduler keeps the date and time under the zoom point in view during the change, so the user does not lose their place.

## Minimal Working Sample

```tsx
import * as React from 'react';
import {
  ScheduleComponent,
  TimelineViews,
  TimelineMonth,
  TimelineYear,
  ZoomLevel,
  Inject
} from '@syncfusion/ej2-react-schedule';

const zoomLevels: ZoomLevel[] = [
  { key: 'month-compact', option: 'TimelineMonth', displayName: 'Month', cellWidth: 50, allowVirtualScrolling: true },
  { key: 'month-wide', option: 'TimelineMonth', displayName: 'Month (wide)', cellWidth: 120, allowVirtualScrolling: true },
  { key: 'week-medium', option: 'TimelineWeek', displayName: 'Week', cellWidth: 80,
    timeScale: { enable: true, interval: 60 }, allowVirtualScrolling: true },
  { key: 'day-wide', option: 'TimelineDay', displayName: 'Day', cellWidth: 120,
    timeScale: { enable: true, interval: 60 }, allowVirtualScrolling: true }
];

const events = [
  {
    Id: 1,
    Subject: 'Site visit',
    StartTime: new Date(2026, 2, 25, 9, 0),
    EndTime: new Date(2026, 2, 25, 11, 0),
    RoomId: 1
  }
];

const App = () => {
  const [zoomKey, setZoomKey] = React.useState<string>('week-medium');

  return (
    <>
      <button type="button" onClick={() => setZoomKey('day-wide')}>Zoom to day</button>
      <ScheduleComponent
        height="600px"
        selectedDate={new Date(2026, 2, 25)}
        zoomLevels={zoomLevels}
        zoomLevel={zoomKey}
        eventSettings={{ dataSource: events }}
      >
        <Inject services={[TimelineViews, TimelineMonth, TimelineYear]} />
      </ScheduleComponent>
    </>
  );
};

export default App;
```

## Generation Rules

When generating a timeline zoom sample:
1. Set `zoomLevels` on `ScheduleComponent`. Give every preset a unique `key`.
2. Use only the timeline values for `option`: `TimelineDay`, `TimelineWeek`, `TimelineWorkWeek`, `TimelineMonth`, and `TimelineYear`.
3. Order the presets from the broadest to the finest.
4. Set `zoomLevel` only to a `key` that exists in `zoomLevels`.
5. Inject the timeline view services used by the presets.
6. Do not invent zoom events or methods. Control the zoom with `zoomLevel`.

## Behavior and Constraints

- A preset can change the timeline view. The Scheduler switches to the view that the preset names.
