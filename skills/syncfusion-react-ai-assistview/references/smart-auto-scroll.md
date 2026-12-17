# Smart Auto-Scroll

## Overview
The thread follows streaming output (follow mode) and anchors the sent prompt. Follow mode turns off only on user intent (e.g. scrolling up); programmatic scrolls do not change it. A jump button returns to the latest message.

## Properties
| Name | Type | Default |
|---|---|---|
| enableScrollToBottom | boolean | true |

False hides the jump button; follow mode still works (per `scroll-controller.ts`).

## Events
None.

## Methods
`scrollToBottom(): void` jumps to the latest message.

## React TSX
```tsx
import { useRef } from 'react';
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';

export default function App() {
  const ref = useRef<AIAssistViewComponent>(null);
  return (<>
    <button onClick={() => ref.current?.scrollToBottom()}>Latest</button>
    <AIAssistViewComponent ref={ref} enableScrollToBottom={true} />
  </>);
}
```

## Default behaviour
Button appears when not at the bottom; click scrolls smoothly and hides it.

## Edge cases
Calling `scrollToBottom` resumes following.

## Restrictions
UG-vs-source: `enableScrollToBottom=false` only hides the button in source; users still can scroll manually.

## Best practices
Leave enabled for long answers.
