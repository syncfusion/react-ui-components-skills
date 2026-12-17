# Tool Call (React)

## Overview

Shows one agent tool call: tool name, status, input, output, approval, progress, retry and cancel. The application owns the state and updates it with `setProperties`.

React component / class: `ToolCallPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new ToolCallPrimitive(options, hostElement)` (or `new ToolCallPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `toolName` | `string` | `''` |
| `title` | `string` | `''` |
| `status` | `ToolCallStatus (Pending, AwaitingApproval, Responded, Running, Completed, Error, Denied, Cancelled)` | `'Pending'` |
| `input` | `object` | `null` |
| `output` | `object \| string \| number \| boolean` | `null` |
| `errorText` | `string` | `''` |
| `approval` | `ToolCallApproval (id, message, approved, reason)` | `{}` |
| `serverName` | `string` | `''` |
| `untrusted` | `boolean` | `false` |
| `resultSummary` | `string` | `''` |
| `progress` | `number` | `null` |
| `progressText` | `string` | `''` |
| `startedAt` | `number` | `null` |
| `durationMs` | `number` | `null` |
| `expanded` | `boolean` | `false` |
| `expandOnApproval` | `boolean` | `true` |
| `expandOnError` | `boolean` | `true` |
| `expandOnComplete` | `boolean` | `false` |
| `allowRetry` | `boolean` | `false` |
| `allowCancel` | `boolean` | `false` |
| `redactionSettings` | `RedactionSettings` | `null` |
| `showInput` | `boolean` | `true` |
| `showOutput` | `boolean` | `true` |
| `showApproval` | `boolean` | `true` |
| `showDuration` | `boolean` | `true` |
| `toolIconCss, statusIconCss, retryIconCss, cancelIconCss` | `string / { [status]: string }` | `'' / null` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `approvalResponse` | `ToolCallApprovalEventArgs` | approved, approvalId, toolName, input, cancel |
| `retry` | `ToolCallActionEventArgs` | toolName, input, status, cancel |
| `cancel` | `ToolCallActionEventArgs` | toolName, input, status, cancel |
| `expandedChange` | `ToolCallExpandEventArgs` | expanded, cancel, isInteracted |
| `statusChange` | `ToolCallStatusEventArgs` | previousStatus, status |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `expand` | Shows details. |
| `collapse` | Hides details. |
| `toggle` | Switches expanded state. |
| `destroy` | Removes the primitive and handlers. |

## Templates

`headerTemplate`, `inputTemplate`, `outputTemplate`, `errorTemplate`, `approvalTemplate`, `footerTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { ToolCallPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const call: any = new ToolCallPrimitive({
            toolName: 'database_query', serverName: 'mcp-postgres', status: 'Pending', allowCancel: true,
            approvalResponse: (args: any) => {
                if (!args.approved) { call.setProperties({ approval: { approved: false, reason: 'Rejected' }, status: 'Denied' }); return; }
                call.setProperties({ approval: { approved: true }, status: 'Responded' });
            },
            cancel: () => call.setProperties({ status: 'Cancelled' })
        }, hostRef.current);
        call.setProperties({ input: { sql: 'select 1' }, status: 'AwaitingApproval',
            approval: { id: 'a1', message: 'Runs a query on production.' } });
        return () => call.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Renders collapsed with status `Pending`; input/output/approval/duration are shown when present.
- The primitive never advances status itself; `approvalResponse`, `retry` and `cancel` only report the click.
- Details auto-expand on approval request and on error (`expandOnApproval`, `expandOnError`).

## Edge cases

- `approval.approved` stays unset until the user (or app) decides.
- `cancel = true` in `approvalResponse`/`retry`/`cancel` stops the default handling.
- Sensitive values are masked only if `redactionSettings` is set.

## Restrictions

- Not a JSX component: no `ToolCallComponent` exists in source.
- Host element must exist before construction.

## Best practices

- Drive status via `setProperties` after backend confirmation.
- Set `redactionSettings` for tool inputs that may hold secrets.
- Call `destroy()` in the effect cleanup and clear timers.

## UG vs source

- UG lists `approval` without default; source default is `{}` (Complex). UG omits `showApproval`, `showDuration` and the icon CSS properties, which exist in source.
- UG example uses `new ToolCallPrimitive(options, element)`; same used here.
