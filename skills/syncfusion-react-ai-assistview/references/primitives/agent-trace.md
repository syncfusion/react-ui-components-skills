# Agent Trace (React)

## Overview

Inspector for one agent run as a span tree and timeline: model, tool, retrieval, handoff and approval spans with tokens, cost and detail.

React component / class: `AgentTracePrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new AgentTracePrimitive(options, hostElement)` (or `new AgentTracePrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `traceId` | `string` | `''` |
| `title` | `string` | `''` |
| `live` | `boolean` | `false` |
| `loading` | `boolean` | `false` |
| `currency` | `string` | `'USD'` |
| `selectedSpanId` | `string` | `''` |
| `expandedSpanIds` | `string[]` | `null` |
| `kindFilter` | `AgentTraceSpanKind[] (Model, Tool, Retrieval, Handoff, Approval, Agent, Custom)` | `null` |
| `statusFilter` | `ExecutionStatus[]` | `null` |
| `followLive` | `boolean` | `true` |
| `virtualizationThreshold` | `number` | `200` |
| `redactionSettings` | `RedactionSettings` | `null` |
| `showHeader` | `boolean` | `true` |
| `showToolbar` | `boolean` | `true` |
| `expanded` | `boolean` | `true` |
| `showTimeline` | `boolean` | `true` |
| `showDetail` | `boolean` | `true` |
| `showTokens` | `boolean` | `true` |
| `showCost` | `boolean` | `true` |
| `spans` | `AgentTraceSpan[] (id, parentId, name, kind, status, startTime, endTime, input, output, errorText, model, provider, inputTokens, outputTokens, cost, approval, approvedBy, agentName, targetAgentName ...)` | `[]` |
| `kindIconCss, statusIconCss` | `{ [key]: string }` | `null` |
| `expandIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `spanSelect` | `AgentTraceSelectEventArgs` | traceId, span, previousSpanId, isInteracted, cancel |
| `spanExpand` | `AgentTraceExpandEventArgs` | traceId, spanId, expanded, expandedSpanIds, isInteracted, cancel |
| `filterChange` | `AgentTraceFilterEventArgs` | traceId, kindFilter, statusFilter, cancel |
| `traceStatusChange` | `AgentTraceStatusEventArgs` | traceId, previousStatus, status |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `upsertSpans` | (spans) adds or updates spans by id. |
| `selectSpan` | (id) selects. |
| `expandAll` | Expands all. |
| `collapseAll` | Collapses all. |
| `nextError` | Selects next failed span. |
| `scrollToSpan` | (id) scrolls into view. |
| `destroy` | Removes the primitive. |

## Templates

`headerTemplate`, `spanTemplate`, `detailTemplate`, `emptyTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { AgentTracePrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const trace: any = new AgentTracePrimitive({
            traceId: 'support-1', title: 'Support agent run',
            spans: [
                { id: 'run', name: 'Support agent', kind: 'Agent', startTime: 0, endTime: 9200, status: 'Completed' },
                { id: 'lookup', parentId: 'run', name: 'lookup_order', kind: 'Tool', startTime: 1950, endTime: 3100,
                  input: { orderId: 1042 }, output: { status: 'delayed' } }
            ]
        }, hostRef.current);
        return () => trace.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Renders header, toolbar, tree, timeline and detail; times are ms from run start.
- `followLive` keeps the newest span in view when `live`.
- Virtualizes beyond `virtualizationThreshold` spans.

## Edge cases

- Spans with unknown `parentId` cannot nest under a parent.
- Use `upsertSpans` for streaming; avoid resetting `spans`.
- Costs use `currency`.

## Restrictions

- No JSX component.
- `buildTree` is exported by source for this primitive (the conversation tree is `buildConversationTree`).

## Best practices

- Set `redactionSettings` for span input/output.
- Use `upsertSpans` for live runs.

## UG vs source

- UG omits followLive, virtualizationThreshold, redactionSettings, showHeader/Toolbar/Timeline/Detail/Tokens/Cost, expanded, templates; source has them.
