# Emoji Items and Categories in React Emoji Picker

How to use the built-in emoji set, provide custom items, group them into categories, and show a flat grid.

## Table of Contents

- [Built-in emoji set](#built-in-emoji-set)
- [Custom items](#custom-items)
- [Flat grid without categories](#flat-grid-without-categories)
- [Items without a category](#items-without-a-category)
- [Special characters](#special-characters)
- [Built-in category icons](#built-in-category-icons)

## Built-in emoji set

When the `items` property is not set or is empty, the Emoji Picker uses its built-in emoji set. The built-in items are grouped
into the following categories:

* Smileys & People
* Animals & Nature
* Food & Drink
* Activities
* Travel & Places
* Objects
* Symbols

The category toolbar at the top of the popup shows one button for each category. Selecting a button scrolls the palette to that
category. The active button changes as the user scrolls through the palette.

## Custom items

To show your own items, set the `items` property to a list of objects with the following fields:

| Field | Type | Description |
|---|---|---|
| `value` | `string` | The emoji or character that is shown in the palette and returned when the item is selected. |
| `name` | `string` | The name of the item. It is used as the tooltip, as the accessible name, and to search for the item. |
| `keywords` | `string[]` | Additional words used to search for the item. |
| `groupBy` | `string` | The name of the category the item belongs to. |

Items that have the same `groupBy` value are shown together in one category. The categories appear in the order in which they
first occur in the list.

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    // Items with the same groupBy value are shown in one category.
    const items: EmojiPickerItemModel[] = [
        { value: '😀', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
        { value: '😂', name: 'face with tears of joy', keywords: ['laugh', 'lol'], groupBy: 'Smileys & People' },
        { value: '😍', name: 'smiling face with heart-eyes', keywords: ['love'], groupBy: 'Smileys & People' },
        { value: '🤔', name: 'thinking face', keywords: ['hmm', 'think'], groupBy: 'Smileys & People' },
        { value: '🐶', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
        { value: '🐱', name: 'cat face', keywords: ['pet', 'kitten'], groupBy: 'Animals & Nature' },
        { value: '🌵', name: 'cactus', keywords: ['plant', 'desert'], groupBy: 'Animals & Nature' },
        { value: '🍕', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' },
        { value: '☕', name: 'hot beverage', keywords: ['coffee', 'tea'], groupBy: 'Food & Drink' },
        { value: '🎂', name: 'birthday cake', keywords: ['birthday', 'party'], groupBy: 'Food & Drink' }
    ];

    return (
        <EmojiPickerComponent items={items}></EmojiPickerComponent>
    );
}

export default App;
```

When the `groupBy` value matches the name of a built-in category, such as `Food & Drink`, the category toolbar uses the built-in
icon of that category. Otherwise, the default emoji icon is used.

## Flat grid without categories

When none of the items has a `groupBy` value, the items are shown in one flat grid without the category toolbar. This suits a
short list of quick reactions. Set `enableSearch` and `showRecent` to `false` when the list is short and search is not needed.

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    // Items without a groupBy value are shown in one flat grid.
    const items: EmojiPickerItemModel[] = [
        { value: '👍', name: 'thumbs up', keywords: ['like', 'yes'] },
        { value: '❤️', name: 'red heart', keywords: ['love'] },
        { value: '😂', name: 'face with tears of joy', keywords: ['laugh'] },
        { value: '😮', name: 'face with open mouth', keywords: ['wow', 'surprise'] },
        { value: '😢', name: 'crying face', keywords: ['sad'] },
        { value: '🎉', name: 'party popper', keywords: ['celebrate', 'tada'] }
    ];

    return (
        <EmojiPickerComponent items={items} enableSearch={false} showRecent={false}></EmojiPickerComponent>
    );
}

export default App;
```

## Items without a category

When only some of the items have a `groupBy` value, the items without a category are shown in a localized **Other** category.
The text of the category is set with the `other` locale key. See [localization.md](localization.md).

## Special characters

The items are not limited to emojis. You can use any character, such as a currency symbol or an arrow, as the `value` of an
item. This lets you use the Emoji Picker as a special character picker.

```tsx
const symbols: EmojiPickerItemModel[] = [
    { value: '€', name: 'euro sign', keywords: ['currency', 'money'], groupBy: 'Currency' },
    { value: '£', name: 'pound sign', keywords: ['currency', 'money'], groupBy: 'Currency' },
    { value: '→', name: 'rightwards arrow', keywords: ['arrow', 'next'], groupBy: 'Arrows' },
    { value: '↑', name: 'upwards arrow', keywords: ['arrow', 'up'], groupBy: 'Arrows' }
];
```

## Built-in category icons

The built-in category names are the same as the group names listed in [Built-in emoji set](#built-in-emoji-set). Use one of
these names as `groupBy` to show the built-in icon of that category.

## See also

* [Search](search.md)
* [Recently used emojis](recent-emojis.md)
* [Item template](item-template.md)
