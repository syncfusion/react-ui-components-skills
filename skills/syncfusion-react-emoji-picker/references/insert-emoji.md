# Insert an Emoji into a Text Area in React Emoji Picker

How to insert the selected emoji at the caret position of a text area, and return the focus to the text area after the popup
closes.

## Table of Contents

- [How the insertion works](#how-the-insertion-works)
- [Complete example](#complete-example)
- [Styles](#styles)
- [contenteditable elements](#contenteditable-elements)

## How the insertion works

The Emoji Picker does not insert the selected item by itself. Your application decides where the item goes, using the `select`
event. The steps are:

1. Store the caret position when the text area loses the focus, because the focus moves to the popup when it opens.
2. In the `select` event, insert `args.item.value` at the stored position with the `setRangeText` method of the text area.
3. Set the `focusOnClose` property to `false`, and move the focus back to the text area in the `close` event, so the user can
   continue typing.

## Complete example

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    const textarea = React.useRef<HTMLTextAreaElement>(null);
    const caret = React.useRef({ start: 0, end: 0 });

    // Stores the caret position before the focus moves to the popup.
    function onBlur(): void {
        caret.current = { start: textarea.current!.selectionStart, end: textarea.current!.selectionEnd };
    }
    // Inserts the selected emoji at the stored caret position.
    function onSelect(args: EmojiSelectEventArgs): void {
        const emoji: string = args.item.value ?? '';
        textarea.current!.setRangeText(emoji, caret.current.start, caret.current.end, 'end');
        const position: number = textarea.current!.selectionStart;
        caret.current = { start: position, end: position };
    }
    // Moves the focus back to the text area.
    function onClose(): void {
        textarea.current!.focus();
    }

    return (
        <div id='container'>
            <div className="editor-row">
                <textarea id="message" ref={textarea} placeholder="Type a message" onBlur={onBlur}></textarea>
                <EmojiPickerComponent select={onSelect} close={onClose} focusOnClose={false}></EmojiPickerComponent>
            </div>
        </div>
    );
}

export default App;
```

## Styles

```css
#message {
    width: 320px;
    height: 100px;
    resize: none;
}

.editor-row {
    display: flex;
    gap: 8px;
    align-items: flex-start;
}
```

## contenteditable elements

For a `contenteditable` element, store the selection `Range` instead of the caret position. Insert a text node with the emoji into
the stored range in the `select` event.
