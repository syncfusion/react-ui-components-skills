# Budgets and Usage

## Overview
Budgets cap tokens and cost per response and per conversation; the context-window indicator shows how full the model context is. `0` means no limit.

## Properties
`budgetSettings`:
| Name | Type | Default |
|---|---|---|
| maxResponseTokens | number | 0 |
| maxResponseCost | number | 0 |
| maxConversationTokens | number | 0 |
| maxConversationCost | number | 0 |
| warnAt | number (0-1) | 0.8 (per UG) |
| currency | string | `$` (per UG) |

`contextWindowSettings`: `enable` (true), `warningThreshold` (0.7), `nearFullThreshold` (0.9), `defaultContextWindow` (128000).
Related: `models[].pricing` `{ input, output, cachedInput? }` per million tokens, `models[].contextWindow`, `showResponseMetrics` (true).

## Events
`budgetExceeded` (`AssistEventArgs`): `payload` `{ scope: 'response' | 'conversation', kind, used, limit }`.

## Methods
`getConversationUsage(): ConversationUsage` returns `{ inputTokens, outputTokens, totalTokens, cost, responses }`.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      models={[{ id: 'm1', name: 'Model 1', contextWindow: 128000, pricing: { input: 1, output: 3 } }]}
      budgetSettings={{ maxResponseTokens: 2000, maxConversationCost: 2, warnAt: 0.8, currency: '$' }}
      contextWindowSettings={{ enable: true, warningThreshold: 0.7, nearFullThreshold: 0.9 }}
      budgetExceeded={(e) => console.warn(e.payload)}
    />
  );
}
```

## Default behaviour
No limits; context indicator shown.

## Edge cases
- Cost needs model `pricing`; without it cost limits cannot be evaluated.
- Response limits stop the response; conversation limits block sending.

## Restrictions
Client-side limits only; enforce server-side too.

## Best practices
Set `warnAt` below 1 so users see a warning before blocking.
