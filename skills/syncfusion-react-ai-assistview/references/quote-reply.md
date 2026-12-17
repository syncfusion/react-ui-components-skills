# Quote Reply

## Overview
Users select text in an assistant answer and choose Quote in reply (or press Alt+Q); the text is quoted in the composer and sent with the next prompt (`PromptRequestEventArgs.quote`).

## Properties
None dedicated.

## Events
`promptRequest` args include `quote?: string`.

## Methods
`setQuotedText(text: string | null, sourceMessageId?: string): void`: sets or clears the quote; text over 800 characters is shortened with `…`; a valid `sourceMessageId` links the quote back to that answer (ignored when the message is not found).
Related: `setPromptText(text)`, `focusPromptInput()`.

## React TSX
```tsx
import { useRef } from 'react';
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  const ref = useRef<AIAssistViewComponent>(null);
  return (
    <>
      <button onClick={() => ref.current?.setQuotedText('Selected sentence')}>Quote</button>
      <button onClick={() => ref.current?.setQuotedText(null)}>Clear</button>
      <AIAssistViewComponent ref={ref} promptRequest={(e) => console.log(e.quote)} />
    </>
  );
}
```

## Default behaviour
No quote; selection toolbar offers Quote in reply.

## Edge cases
Long quotes truncated; `null` clears.

## Restrictions
Quote is excluded from `prompt` text; read `quote` separately.

## Best practices
Pass `sourceMessageId` so users can jump back to the origin.
