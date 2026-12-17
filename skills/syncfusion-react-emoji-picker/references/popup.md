# Popup in React Emoji Picker

How to set the size and position of the popup, open it from a custom trigger, and control the focus when it closes.

## Table of Contents

- [Popup size](#popup-size)
- [Open the popup from a custom trigger](#open-the-popup-from-a-custom-trigger)
- [Focus when the popup closes](#focus-when-the-popup-closes)
- [When the popup closes](#when-the-popup-closes)

## Popup size

The `popupWidth` and `popupHeight` properties set the size of the popup. The value can be a number in pixels or a string with a
valid CSS unit. The default value `auto` uses the size defined by the theme.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

<EmojiPickerComponent popupWidth={300} popupHeight='320px'></EmojiPickerComponent>
```

When the popup is too narrow to show all the category buttons, the category toolbar becomes scrollable.

## Open the popup from a custom trigger

By default, the Emoji Picker renders a button that opens and closes the popup. To use your own element instead:

* Set the `showButton` property to `false` to not render the built-in button.
* Set the `relateTo` property to the element, or to a CSS selector of the element. The popup is positioned relative to it.
* Call the `toggle`, `show`, or `hide` methods from your element.

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    const emojiPickerRef = React.useRef<EmojiPickerComponent>(null);

    // Opens or closes the popup from the custom trigger.
    function onTriggerClick(): void {
        emojiPickerRef.current?.toggle();
    }

    return (
        <div>
            <button id="emoji-trigger" className="e-btn" onClick={onTriggerClick}>Add reaction</button>
            <EmojiPickerComponent ref={emojiPickerRef} showButton={false} relateTo='#emoji-trigger'></EmojiPickerComponent>
        </div>
    );
}

export default App;
```

Clicking the `relateTo` element does not close the popup as an outside click. The custom trigger can therefore toggle the popup.

## Focus when the popup closes

By default, the focus moves back to the Emoji Picker element when the popup closes. To keep the focus where it is, or to move it
to another element in the `close` event, set the `focusOnClose` property to `false`.

```tsx
<EmojiPickerComponent focusOnClose={false}></EmojiPickerComponent>
```

## When the popup closes

The popup closes in the following cases:

* An item is selected, unless the `select` event is canceled.
* The <kbd>Esc</kbd> key is pressed.
* The user clicks outside the popup and the Emoji Picker.
* The Emoji Picker button is clicked again, or the `hide` or `toggle` method is called.

The `beforeOpen` and `beforeClose` events can be canceled to prevent the popup from opening or closing. For more information,
see [events.md](events.md).
