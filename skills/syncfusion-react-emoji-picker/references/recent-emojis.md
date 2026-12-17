# Recently Used Emojis in React Emoji Picker

How the Emoji Picker tracks selected items, shows them in the Recently Used category, and keeps them across page loads.

## Table of Contents

- [Show recent emojis](#show-recent-emojis)
- [Keep recent emojis across page loads](#keep-recent-emojis-across-page-loads)
- [Add an item to the recent emojis](#add-an-item-to-the-recent-emojis)

## Show recent emojis

The Emoji Picker keeps track of the items that the user selects and shows them as the first category, **Recently Used**. The
recent category is shown by default and is controlled by the `showRecent` property. The category appears after the first item is
selected. It contains up to 16 items, with the most recently selected item first. Selecting an item that is already in the list
moves it to the top.

To hide the recent category, set the `showRecent` property to `false`.

```tsx
<EmojiPickerComponent showRecent={false}></EmojiPickerComponent>
```

## Keep recent emojis across page loads

The recent items are kept for each instance of the Emoji Picker. By default, they are lost when the page is reloaded. To keep them
in the local storage of the browser, set the `enablePersistence` property to `true`.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    return (
        <EmojiPickerComponent id="emoji-picker-recent" showRecent={true} enablePersistence={true}></EmojiPickerComponent>
    );
}

export default App;
```

The recent items are stored with the `id` of the Emoji Picker element. Set a unique and fixed `id` for each Emoji Picker that uses
persistence.

## Add an item to the recent emojis

To add an item to the recent category from code, call the `recordRecent` method with the item. This is useful when the item is
inserted by another action, such as an emoji shortcut typed in a text box. The method takes an `EmojiPickerItemModel`:

```tsx
emojiPicker.recordRecent({ value: '🎉', name: 'party popper', keywords: ['celebrate'] });
```

See [methods.md](methods.md).
