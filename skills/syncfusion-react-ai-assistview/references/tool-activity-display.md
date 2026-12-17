# Tool Activity Display

## Overview
Tool calls made by the assistant render as tool-call cards in the response (name, status, arguments, result, duration). `showToolCalls` toggles them, `toolResultTemplates` replaces the result rendering for specific tools, and `agentActivity` reports agent run lifecycle.

## Properties
| Name | Type | Default | Notes |
|---|---|---|---|
| showToolCalls | boolean | true | Show tool-call cards in responses |
| toolResultTemplates | { [serverTool: string]: string \| Function } | null | Key `connector.tool` (e.g. `weather.get_weather`); context `{ part, message, result }` |
| uiTemplates | { [type: string]: string \| Function } | null | Renderers for generated UI by `UiSpec.type` |
| showResponseMetrics | boolean | true | Duration and token usage under responses |

Tool status values: `running`, `awaiting`, `complete`, `error`, `denied`, `cancelled`.

## Events
- `assistEvent` receives `toolResult` with `payload` `{ tool, ms, status }`.
- `agentActivity` (`AssistEventArgs`): `eventName` `agentStarted` / `agentCompleted` / `agentHandoff`.

## Methods
- `registerToolUI(tool: ToolUIConfig): void`: register UI for a tool.
- `executeTool(name, args?)`: Promise<unknown>.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

const weatherTemplate = (ctx: any) => `<div class="weather">${ctx.result?.text ?? ''}</div>`;

export default function App() {
  return (
    <AIAssistViewComponent
      showToolCalls={true}
      toolResultTemplates={{ 'weather.get_weather': weatherTemplate }}
    />
  );
}
```

## Default behaviour
Cards are shown; results use the built-in renderer.

## Edge cases
- Key must be exactly `server.tool`; non-matching keys silently fall back.
- Templates returning untrusted HTML must be sanitized.
- Setting `showToolCalls` false hides cards, but approvals still prompt.

## Restrictions
Template receives a data context only; no inline-style guarantees. Not a replacement for approval UI.

## Best practices
Return compact summaries for heavy results; sanitize any model-supplied strings.
