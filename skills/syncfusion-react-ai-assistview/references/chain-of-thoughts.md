# Chain of Thoughts in React AI AssistView

Reasoning models think through a question before they answer. AI AssistView can show a summary of that reasoning above each answer, and show tool calls as cards.

## Table of Contents
- [Showing reasoning](#showing-reasoning)
- [Providing reasoning](#providing-reasoning)
- [Showing tool calls](#showing-tool-calls)
- [Example](#example)
- [Default behaviour, edge cases and restrictions](#default-behaviour-edge-cases-and-restrictions)
- [UG vs source](#ug-vs-source)

## Showing reasoning

| Property | Type | Default | Description |
|---|---|---|---|
| `showReasoning` | `boolean` | `true` | Shows the model's reasoning summary above the answer. |
| `showToolCalls` | `boolean` | `true` | Shows tool calls (web search, function calls) as cards in the response. |
| `reasoningEffort` | `string` | - | How much effort reasoning models spend: `minimal`, `low`, `medium` or `high`. |

## Providing reasoning

Each response carries its reasoning in `ResponseDetails` (third argument of `addPromptResponse`) and in the stored `PromptModel`:

| Field | Type | Description |
|---|---|---|
| `reasoning` | `string` | Reasoning summary as Markdown. |
| `reasoningDuration` | `number` | How long the model reasoned, in milliseconds. When not set, the header reads "Thought". |

## Showing tool calls

Use `showToolCalls` together with `showReasoning` to show the full path from question to answer. See [tool-activity-display.md](tool-activity-display.md) for tool-call cards and [human-in-the-loop-approval.md](human-in-the-loop-approval.md) for approvals.

## Example

```tsx
import { AIAssistViewComponent, PromptRequestEventArgs } from '@syncfusion/ej2-react-interactive-chat';
import * as React from 'react';

function App() {
    const assistRef = React.useRef<AIAssistViewComponent>(null);
    const onPromptRequest = (args: PromptRequestEventArgs) => {
        setTimeout(() => {
            assistRef.current.addPromptResponse('The answer is 42.', true, {
                reasoning: '**Step 1.** Parse the question.\n\n**Step 2.** Compute the result.',
                reasoningDuration: 2400
            });
        }, 800);
    };
    return (
        <AIAssistViewComponent id="aiAssistView" ref={assistRef}
            showReasoning={true} showToolCalls={true} reasoningEffort="medium"
            promptRequest={onPromptRequest} />
    );
}
```

## Default behaviour, edge cases and restrictions
- Both `showReasoning` and `showToolCalls` are `true` by default.
- Nothing is rendered when a response has no `reasoning`.
- `reasoning` is Markdown; keep it to a short summary.
- `reasoningEffort` only has an effect on models that support reasoning.
- Best practice: send `reasoningDuration` so users see how long the model thought.

## UG vs source
The earlier thinking-block model (`AssistThinking` module, `ThinkingBlock`, `ThinkingStage`, `ThinkingContextItem`, `blockTemplate`, `editableContext`, `editableContextClicked`) is not present in source and has been removed. Source exposes `showReasoning`, `reasoning`, `reasoningDuration`, `reasoningEffort` and `showToolCalls`.
