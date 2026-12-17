# Answer Feedback

## Overview
With `enableFeedback`, users rate responses good/bad with optional reasons and a comment.

## Properties
| Name | Type | Default |
|---|---|---|
| enableFeedback | boolean | true |

Per-response fields (`PromptModel` / response data): `isResponseHelpful: boolean`, `feedbackReasons: string[]`, `feedbackComment: string`.

## Events
`responseFeedback` (`AssistEventArgs`): `payload` `{ messageId, threadId, value, reasons, reasonLabels, comment }`. Clearing a rating is reported too (`value` null).

## Methods
None; providers may implement `sendFeedback(messageId, value, reasons, comment)`.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  return (
    <AIAssistViewComponent
      enableFeedback={true}
      responseFeedback={(e) => fetch('/api/feedback', { method: 'POST', body: JSON.stringify(e.payload) })}
    />
  );
}
```

## Default behaviour
Enabled.

## Edge cases
Rating is persisted with the conversation; null value = cleared.

## Restrictions
No `cancel` on the event. UG has no dedicated page; names from source.

## Best practices
Send feedback server-side with `messageId` for traceability.
