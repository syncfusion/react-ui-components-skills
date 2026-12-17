# Methods in React Emoji Picker

The methods of the Emoji Picker and how to call them from a React component through a ref.

## Table of Contents

- [Method list](#method-list)
- [Open and close the popup](#open-and-close-the-popup)

## Method list

| Method | Description |
|---|---|
| `show()` | Opens the popup. |
| `hide()` | Closes the popup. |
| `toggle()` | Opens the popup when it is closed, and closes it when it is open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | Adds an item to the recently used emojis. |
| `destroy()` | Removes the Emoji Picker and its popup from the page. |

The `show` and `toggle` methods do nothing when the `disabled` property is `true`.

## Open and close the popup

The following example opens and closes the popup with the `show`, `hide`, and `toggle` methods. The component is referenced
through a `useRef` object that is typed with the component class.

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    const emojiPickerRef = React.useRef<EmojiPickerComponent>(null);

    return (
        <div id='container'>
            <div className="method-buttons">
                <button className="e-btn" onClick={() => emojiPickerRef.current?.show()}>Show</button>
                <button className="e-btn" onClick={() => emojiPickerRef.current?.hide()}>Hide</button>
                <button className="e-btn" onClick={() => emojiPickerRef.current?.toggle()}>Toggle</button>
            </div>
            <EmojiPickerComponent ref={emojiPickerRef}></EmojiPickerComponent>
        </div>
    );
}

export default App;
```

```css
.method-buttons {
    display: flex;
    gap: 8px;
    margin-bottom: 12px;
}
```

For the `recordRecent` method, see [recent-emojis.md](recent-emojis.md).
