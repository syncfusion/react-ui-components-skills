# Prompt History Recall

## Overview
Terminal-style recall in the composer (source: `views/composer.ts` `recallPrompt`). No property controls it; it is always on.

## Properties
None.

## Events
None.

## Methods
`setPromptText(text)`, `focusPromptInput()` for programmatic input.

## Keyboard behaviour
- ArrowUp when the input is empty (or while recalling with caret at start) shows the previous prompt.
- ArrowDown while recalling with caret at end shows the next one; past the newest restores the typed draft.
- Typing ends recall. Modifier combos (Shift/Alt/Ctrl/Meta) are ignored.
- Esc then ArrowUp on an empty input restores the draft cleared by Esc.
- Recalled prompts are unique user prompts of the open conversation path (duplicates removed), newest first.

## React TSX
```tsx
import { AIAssistViewComponent } from '@syncfusion/ej2-react-interactive-chat';
export default function App() { return <AIAssistViewComponent />; }
```

## Default behaviour
Always active; no UG page.

## Edge cases
- Popup menus in the composer use ArrowUp/Down for their own list; recall is not used then.
- Per conversation, not global.

## Restrictions
Cannot be disabled or configured; UG has no page (source-only).

## Best practices
Describe the shortcut in help/disclaimer text.
