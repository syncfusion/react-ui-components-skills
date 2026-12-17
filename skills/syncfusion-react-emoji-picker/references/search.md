# Search in React Emoji Picker

How the search box filters items by name, keywords, and code point, and how to disable it.

## Table of Contents

- [Search box](#search-box)
- [How items are matched](#how-items-are-matched)
- [Keyboard interaction in the search box](#keyboard-interaction-in-the-search-box)
- [Disable search](#disable-search)
- [Search event](#search-event)

## Search box

The Emoji Picker shows a search box at the top of the popup. As the user types, the palette is replaced by the items that match
the text. The search box is shown by default and is controlled by the `enableSearch` property.

## How items are matched

The search ignores the letter case and accents. It matches an item in the following order of priority:

1. The `name` of the item is the same as the text.
2. The `name` starts with the text.
3. A word in the `name` starts with the text.
4. A keyword starts with the text.
5. A word in a keyword starts with the text.
6. The text is the Unicode code point of the item, such as `1F600` or `U+1F600`. At least four hexadecimal digits are required.

Items with a higher priority are shown first. When no item matches, the popup shows the localized **No results found** message.
The number of results is also announced to screen readers.

## Keyboard interaction in the search box

| Key | Action |
|---|---|
| <kbd>Down Arrow</kbd> | Moves the focus to the first result. |
| <kbd>Enter</kbd> | Selects the first result. |
| <kbd>Esc</kbd> | Clears the search text. When the search box is empty, closes the popup. |

## Disable search

To hide the search box, set the `enableSearch` property to `false`.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

<EmojiPickerComponent enableSearch={false}></EmojiPickerComponent>
```

## Search event

The `search` event is triggered when the search text changes. The event arguments contain the search text (`query`) and the
matched items (`items`). See [events.md](events.md).

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiSearchEventArgs } from '@syncfusion/ej2-react-emoji-picker';

function onSearch(args: EmojiSearchEventArgs): void {
    console.log('search', args.query, args.items.length);
}

<EmojiPickerComponent search={onSearch}></EmojiPickerComponent>
```
