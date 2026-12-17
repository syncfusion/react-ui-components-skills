# Telemetry (Response Metrics) in React AI AssistView

AI AssistView shows the response duration and token usage under each response. The `showResponseMetrics` property controls whether these details are shown.

## Table of Contents
- [Showing response metrics](#showing-response-metrics)
- [Reporting usage and timing](#reporting-usage-and-timing)
- [Complete example](#complete-example)
- [API reference](#api-reference)
- [Default behaviour, edge cases and restrictions](#default-behaviour-edge-cases-and-restrictions)
- [UG vs source](#ug-vs-source)

## Showing response metrics

| Property | Type | Default | Description |
|---|---|---|---|
| `showResponseMetrics` | `boolean` | `true` | Shows the response duration and token usage details under each response. Set to `false` to hide them. |

```tsx
<AIAssistViewComponent id="aiAssistView" showResponseMetrics={false} />
```

## Reporting usage and timing

The values come from your application. Pass them in the `details` argument (`ResponseDetails`) of `addPromptResponse(response, isFinalUpdate, details)`, in the `usage` and `timing` fields. `ResponseDetails` also carries `model`, `reasoning`, `reasoningDuration`, `sources` and `suggestions`.

`usage` (`Usage`):

| Field | Type | Description |
|---|---|---|
| `inputTokens` | `number` | Input (prompt) tokens, including the cached ones. |
| `cachedInputTokens` | `number` | Part of `inputTokens` read from the provider's prompt cache. Not added to `inputTokens`. |
| `outputTokens` | `number` | Tokens generated in the response. |
| `reasoningTokens` | `number` | Tokens used for reasoning by the model. |
| `toolCalls` | `number` (optional) | Number of tool calls made while generating the response. |
| `estimated` | `boolean` (optional) | `true` when the counts are estimates rather than provider-reported values. |

`timing` (`Timing`, milliseconds):

| Field | Type | Description |
|---|---|---|
| `durationMs` | `number` | Total time taken to generate the response. |
| `ttftMs` | `number` | Time to the first token. |
| `streamMs` | `number` | Time spent streaming the response. |
| `waitMs` | `number` (optional) | Time the response waited for the user (approvals, questions, plans, forms, actions). Not included in the other values. |

## Complete example

```tsx
import { AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-react-interactive-chat';
import * as React from 'react';

function App() {
    const assistInstance = React.useRef<AIAssistViewComponent>(null);

    const onPromptRequest = (args: PromptRequestEventArgs) => {
        const start = Date.now();
        setTimeout(() => {
            assistInstance.current.addPromptResponse('Here is the answer.', true, {
                model: 'gpt-4o',
                usage: { inputTokens: 120, cachedInputTokens: 20, outputTokens: 80, reasoningTokens: 0, toolCalls: 1 },
                timing: { durationMs: Date.now() - start, ttftMs: 300, streamMs: 700 }
            });
        }, 1000);
    };

    return (
        <AIAssistViewComponent id="aiAssistView" ref={assistInstance}
            showResponseMetrics={true} promptRequest={onPromptRequest} />
    );
}
```

## API reference

- Property: `showResponseMetrics` (`boolean`, default `true`).
- Method: `addPromptResponse(response, isFinalUpdate?, details?)` - `details.usage`, `details.timing`, `details.model`.
- Related: `getConversationUsage()` and `budgetSettings` (see [budgets-and-usage.md](budgets-and-usage.md)); `showReasoning` / `reasoningEffort` (see [chain-of-thoughts.md](chain-of-thoughts.md)).

## Default behaviour, edge cases and restrictions
- Metrics are shown by default (`true`); nothing is shown for values your app did not supply.
- The component does not measure tokens; the app must pass `usage` and `timing`.
- Mark estimated counts with `usage.estimated = true`.
- `cachedInputTokens` is a subset of `inputTokens`; do not add them together.
- `waitMs` is excluded from `durationMs`, so report user-wait time separately.
- Best practice: pass `details` only on the final update (`isFinalUpdate = true`).

## UG vs source
The former telemetry settings object (with `enable`, `metrics`, `beforeReport`, `customAttributes`) no longer exists; it was replaced by the boolean `showResponseMetrics`. The type names `TelemetrySettingsModel`, `TelemetryData`, `TelemetryReport` and `TelemetryMetric` are not present in source.
