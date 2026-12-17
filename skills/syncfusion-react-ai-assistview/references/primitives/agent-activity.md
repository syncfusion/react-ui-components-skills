# Agent Activity (React)

## Overview

Shows the state of a long-running agent run: status, queue position, steps, progress and pause/resume/stop/retry controls. The app owns status and steps.

React component / class: `AgentActivityPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new AgentActivityPrimitive(options, hostElement)` (or `new AgentActivityPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `agentName` | `string` | `''` |
| `agentIconCss` | `string` | `''` |
| `runId` | `string` | `''` |
| `status` | `ExecutionStatus (Queued, Running, Waiting, Paused, Failed, Completed, Cancelled)` | `'Queued'` |
| `waitReason` | `WaitReason (Input, Approval)` | `null` |
| `waitMessage` | `string` | `''` |
| `activity` | `string` | `''` |
| `errorText` | `string` | `''` |
| `queuePosition` | `number` | `null` |
| `queueLength` | `number` | `null` |
| `startedAt` | `number` | `null` |
| `pausedAt` | `number` | `null` |
| `pausedTotalMs` | `number` | `0` |
| `durationMs` | `number` | `null` |
| `progress` | `number` | `null` |
| `progressText` | `string` | `''` |
| `layout` | `AgentActivityLayout (Card, Compact)` | `'Card'` |
| `expanded` | `boolean` | `null` |
| `allowPause` | `boolean` | `false` |
| `allowStop` | `boolean` | `false` |
| `allowRetry` | `boolean` | `false` |
| `showSteps` | `boolean` | `true` |
| `showProgress` | `boolean` | `false` |
| `showStepDurations` | `boolean` | `true` |
| `popupMode` | `FloatingMode (Auto, Popover, Sheet)` | `'Auto'` |
| `popupContainer` | `string \| HTMLElement` | `null` |
| `steps` | `AgentActivityStep[] (id, label, detail, status AgentStepStatus, durationMs)` | `[]` |
| `statusIconCss, stepIconCss` | `{ [status]: string }` | `null` |
| `pauseIconCss, resumeIconCss, stopIconCss, retryIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `pause` | `AgentActivityActionEventArgs` | runId, status, cancel |
| `resume` | `AgentActivityActionEventArgs` | runId, status, cancel |
| `stop` | `AgentActivityActionEventArgs` | runId, status, cancel |
| `retry` | `AgentActivityActionEventArgs` | runId, status, cancel |
| `review` | `AgentActivityActionEventArgs` | runId, status, cancel |
| `statusChange` | `AgentActivityStatusEventArgs` | runId, previousStatus, status |
| `expandedChange` | `AgentActivityExpandEventArgs` | expanded, isInteracted, cancel |
| `opened` | `(no args documented)` | compact popup opened |
| `closed` | `(no args documented)` | compact popup closed |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `open` | Opens the compact popup. |
| `close` | Closes it. |
| `expand` | Expands steps. |
| `collapse` | Collapses steps. |
| `elapsedMs` | Returns elapsed time (excludes paused time). |
| `progressBarValue` | Returns the progress value used by the bar. |
| `destroy` | Removes the primitive. |

## Templates

`headerTemplate`, `activityTemplate`, `stepTemplate`, `attentionTemplate`, `compactTemplate`, `footerTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { AgentActivityPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const activity: any = new AgentActivityPrimitive({
            agentName: 'Support agent', runId: 'run-1', status: 'Running',
            allowPause: true, allowStop: true, allowRetry: true, showSteps: true,
            steps: [{ label: 'Search', status: 'Completed' }, { label: 'Draft reply', status: 'Active' }],
            pause: () => activity.setProperties({ status: 'Paused' }),
            resume: () => activity.setProperties({ status: 'Running' }),
            stop: () => activity.setProperties({ status: 'Cancelled' }),
            retry: () => activity.setProperties({ status: 'Queued' })
        }, hostRef.current);
        return () => activity.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Starts `Queued` in `Card` layout with steps shown; controls appear only when `allowPause/allowStop/allowRetry` are set.
- Controls only raise events; status never changes on its own.

## Edge cases

- `status: Waiting` uses `waitReason`/`waitMessage` for the attention area.
- `Compact` layout uses a popup governed by `popupMode`.
- `queuePosition`/`queueLength` matter only while Queued.

## Restrictions

- No JSX component.
- Steps use `AgentStepStatus` (Pending, Active, Completed, Failed, Skipped, Cancelled), distinct from `ExecutionStatus`.

## Best practices

- Replace `steps` as a whole via `setProperties`.
- Clear timers and `destroy()` on unmount.

## UG vs source

- UG omits `startedAt` timing props, `popupMode`, `popupContainer`, `showProgress`, `showStepDurations`, icon props, `open/close/elapsedMs/progressBarValue`, `opened/closed`; source has them. UG lists the `review` event; confirmed in source.
