# Events in React Emoji Picker

The events that the Emoji Picker triggers, their arguments, and an example that handles them.

## Table of Contents

- [Event list](#event-list)
- [Event arguments](#event-arguments)
- [Example](#example)

## Event list

| Name | Arguments | Description |
|---|---|---|
| `created` | `Event` | Triggers when the Emoji Picker is rendered. |
| `beforeOpen` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup opens. Set `cancel` to `true` to prevent it from opening. |
| `open` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup opens. |
| `beforeClose` | `EmojiPickerBeforeOpenCloseEventArgs` | Triggers before the popup closes. Set `cancel` to `true` to prevent it from closing. |
| `close` | `EmojiPickerOpenCloseEventArgs` | Triggers after the popup closes. |
| `select` | `EmojiSelectEventArgs` | Triggers when an item is selected. Set `cancel` to `true` to keep the popup open and not add the item to the recent emojis. |
| `search` | `EmojiSearchEventArgs` | Triggers when the search text changes. |
| `destroyed` | `Event` | Triggers when the Emoji Picker is destroyed. |

## Event arguments

**EmojiSelectEventArgs**

| Name | Type | Description |
|---|---|---|
| `item` | `EmojiPickerItemModel` | The selected item. |
| `element` | `HTMLElement` | The element of the selected item. |
| `source` | `'Category'` \| `'Recent'` \| `'Search'` | Where the item was selected: a category, the recent emojis, or the search results. |
| `event` | `Event` | The event that selected the item. |
| `cancel` | `boolean` | Set to `true` to cancel the selection. |

**EmojiPickerBeforeOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |
| `event` | `Event` | The event that opens or closes the popup. |
| `cancel` | `boolean` | Set to `true` to cancel the action. |

**EmojiPickerOpenCloseEventArgs**

| Name | Type | Description |
|---|---|---|
| `element` | `HTMLElement` | The popup element. |

**EmojiSearchEventArgs**

| Name | Type | Description |
|---|---|---|
| `query` | `string` | The search text. |
| `items` | `EmojiPickerItemModel[]` | The items that match the search text. |

## Example

The following example handles the events of the Emoji Picker.

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiPickerBeforeOpenCloseEventArgs, EmojiPickerOpenCloseEventArgs, EmojiSearchEventArgs, EmojiSelectEventArgs } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    function onCreated(): void {
        console.log('created');
    }
    function onBeforeOpen(args: EmojiPickerBeforeOpenCloseEventArgs): void {
        console.log('beforeOpen', args);
    }
    function onOpen(args: EmojiPickerOpenCloseEventArgs): void {
        console.log('open', args);
    }
    function onBeforeClose(args: EmojiPickerBeforeOpenCloseEventArgs): void {
        console.log('beforeClose', args);
    }
    function onClose(args: EmojiPickerOpenCloseEventArgs): void {
        console.log('close', args);
    }
    function onSelect(args: EmojiSelectEventArgs): void {
        console.log('select', args);
    }
    function onSearch(args: EmojiSearchEventArgs): void {
        console.log('search', args);
    }
    function onDestroyed(): void {
        console.log('destroyed');
    }

    return (
        <EmojiPickerComponent created={onCreated} beforeOpen={onBeforeOpen} open={onOpen} beforeClose={onBeforeClose} close={onClose} select={onSelect} search={onSearch} destroyed={onDestroyed}></EmojiPickerComponent>
    );
}

export default App;
```
