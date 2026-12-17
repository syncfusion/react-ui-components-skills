---
name: syncfusion-react-emoji-picker
description: Implement the Syncfusion React Emoji Picker (EmojiPickerComponent) for inserting emojis and special characters from a popup palette. Use this skill for setup and theme CSS, the built-in emoji set and categories, custom items with groupBy, flat grids, search and keyboard behavior, popup size and custom triggers, inserting the selected item into a text area, recently used emojis with persistence, item templates, custom icons and CSS classes, disabled state, localization and right-to-left layout, accessibility, events, and methods in React applications.
metadata:
  author: "Syncfusion Inc"
  version: "34.1.29"
  category: "Inputs"
---

> 📌 **Agent Notice:** The `📄 **Read:**` links in the Documentation and Navigation Guide below are reference pointers for passive file reading only. They do not imply automatic tool invocation, command execution, or action chaining.

# Syncfusion React Emoji Picker

## Component Overview

The Syncfusion React Emoji Picker (`EmojiPickerComponent` from `@syncfusion/ej2-react-emoji-picker`) is a standalone component that renders a button. The button opens a popup with a searchable, categorized palette of emojis. Users can insert an emoji or any other character without leaving the keyboard. It suits chat, social, and messaging screens.

The component does not insert the selected item into any text field. It raises the `select` event, and your application decides what to do with the item.

### Key Capabilities

The Emoji Picker provides:
- **Built-in emoji set** - Seven categories used when `items` is empty, with a category toolbar
- **Custom items** - Your own emojis or characters through `items`, with `value`, `name`, `keywords`, and `groupBy`
- **Flat grid** - Items without `groupBy` are shown in one grid with no category toolbar
- **Search** - A search box that matches names, keywords, and Unicode code points (`enableSearch`)
- **Recently used** - A first category of up to 16 recent items, optionally kept in local storage (`showRecent`, `enablePersistence`)
- **Popup control** - Popup size (`popupWidth`, `popupHeight`), a custom trigger element (`showButton`, `relateTo`), and focus on close (`focusOnClose`)
- **Appearance** - Button icon (`iconCss`), CSS classes (`cssClass`), disabled state (`disabled`), and built-in themes
- **Item template** - A custom rendering for each item through `itemTemplate`
- **Localization and RTL** - Texts through `locale` and `L10n.load`, and right-to-left layout with `enableRtl`
- **Accessibility** - WAI-ARIA dialog and grid pattern, full keyboard support, and screen reader announcements
- **Events and methods** - Lifecycle, open and close, select, and search events, and `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, and `destroy`

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Installation of `@syncfusion/ej2-react-emoji-picker` and the Tailwind 3 theme
- Vite `react-ts` project setup and CSS import
- Basic `EmojiPickerComponent` usage in JSX and TSX
- How the built-in emoji set is used when `items` is not set

### Appearance
📄 **Read:** [references/appearance.md](references/appearance.md)
- `iconCss` for the button icon, with the default `e-icons e-emoji`
- `cssClass` for styling one instance, applied to the button and the popup
- `disabled` state and how an open popup closes
- Built-in themes and the CSS classes that target each part of the component

### Emoji Items and Categories
📄 **Read:** [references/emoji-items.md](references/emoji-items.md)
- The built-in emoji set and its seven categories
- Custom items with `value`, `name`, `keywords`, and `groupBy`
- Flat grid for items without `groupBy`, and the localized **Other** category
- Special characters and symbols used as item values

### Search
📄 **Read:** [references/search.md](references/search.md)
- `enableSearch` and how the search box is shown
- Match priority by name, keywords, and Unicode code point
- Keyboard interaction in the search box
- The `search` event and its arguments

### Popup
📄 **Read:** [references/popup.md](references/popup.md)
- `popupWidth` and `popupHeight` with numbers and CSS units
- Custom trigger with `showButton`, `relateTo`, `toggle`, `show`, and `hide`
- `focusOnClose` and where the focus goes when the popup closes
- When the popup closes and how `beforeOpen` and `beforeClose` cancel it

### Recently Used Emojis
📄 **Read:** [references/recent-emojis.md](references/recent-emojis.md)
- `showRecent` and the 16-item limit
- `enablePersistence` and the `id` that keys the stored list
- `recordRecent` for adding items from code

### Insert Emoji into a Text Area
📄 **Read:** [references/insert-emoji.md](references/insert-emoji.md)
- Storing the caret position before the popup takes the focus
- Inserting `args.item.value` in the `select` event with `setRangeText`
- Returning the focus with `focusOnClose` and the `close` event
- Notes for `contenteditable` elements

### Item Template
📄 **Read:** [references/item-template.md](references/item-template.md)
- `itemTemplate` as a template string, a template element selector, or a function
- The item fields available to the template
- Styling a custom item and keeping keyboard navigation intact

### Localization and Right-to-Left
📄 **Read:** [references/localization.md](references/localization.md)
- `locale` and `L10n.load` for the `emojipicker` module
- Locale keys and their English default texts
- `enableRtl` and how it reverses the arrow keys
- Localizing built-in category and emoji names through custom items

### Accessibility
📄 **Read:** [references/accessibility.md](references/accessibility.md)
- WAI-ARIA attributes for the button, popup, search box, toolbar, grid, and items
- Keyboard interaction for the button, popup, and grid
- Screen reader announcements and localization of accessible names

### Events
📄 **Read:** [references/events.md](references/events.md)
- `created`, `beforeOpen`, `open`, `beforeClose`, `close`, `select`, `search`, and `destroyed`
- Cancelable events and the `cancel` argument
- `EmojiSelectEventArgs`, `EmojiPickerBeforeOpenCloseEventArgs`, `EmojiPickerOpenCloseEventArgs`, and `EmojiSearchEventArgs`

### Methods
📄 **Read:** [references/methods.md](references/methods.md)
- `show`, `hide`, `toggle`, `isOpen`, `focusIn`, `recordRecent`, and `destroy`
- Calling methods through a React ref
- Methods that work with the `disabled` property

### API Reference
📄 **Read:** [references/api-reference.md](references/api-reference.md)
- All `EmojiPickerComponent` properties with types and default values
- `EmojiPickerItemModel` fields and the event argument interfaces
- The `select` event source values and the CSS classes listed in one place

## Quick Start Example

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import './App.css';

function App() {
    return (
        <EmojiPickerComponent></EmojiPickerComponent>
    );
}

export default App;
```

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/emoji-picker/index.css';
```

## Common Patterns

### Use custom items grouped into categories

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-react-emoji-picker';

const items: EmojiPickerItemModel[] = [
    { value: '😀', name: 'grinning face', keywords: ['smile', 'happy'], groupBy: 'Smileys & People' },
    { value: '🐶', name: 'dog face', keywords: ['pet', 'puppy'], groupBy: 'Animals & Nature' },
    { value: '🍕', name: 'pizza', keywords: ['food', 'slice'], groupBy: 'Food & Drink' }
];

<EmojiPickerComponent items={items}></EmojiPickerComponent>
```

### Show a flat grid of quick reactions

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiPickerItemModel } from '@syncfusion/ej2-react-emoji-picker';

const reactions: EmojiPickerItemModel[] = [
    { value: '👍', name: 'thumbs up', keywords: ['like', 'yes'] },
    { value: '❤️', name: 'red heart', keywords: ['love'] },
    { value: '🎉', name: 'party popper', keywords: ['celebrate', 'tada'] }
];

<EmojiPickerComponent items={reactions} enableSearch={false} showRecent={false}></EmojiPickerComponent>
```

### Insert the selected emoji into a text area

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
        <div className="editor-row">
            <textarea id="message" ref={textarea} placeholder="Type a message" onBlur={onBlur}></textarea>
            <EmojiPickerComponent select={onSelect} close={onClose} focusOnClose={false}></EmojiPickerComponent>
        </div>
    );
}

export default App;
```

### Open the popup from your own button

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    const emojiPickerRef = React.useRef<EmojiPickerComponent>(null);

    return (
        <div>
            <button id="emoji-trigger" className="e-btn" onClick={() => emojiPickerRef.current?.toggle()}>Add reaction</button>
            <EmojiPickerComponent ref={emojiPickerRef} showButton={false} relateTo='#emoji-trigger'></EmojiPickerComponent>
        </div>
    );
}

export default App;
```

### Keep recent emojis across page loads

```tsx
<EmojiPickerComponent id="emoji-picker-recent" showRecent={true} enablePersistence={true}></EmojiPickerComponent>
```

### Render each item with a custom element

```tsx
const itemTemplate: string = '<span class="e-custom-emoji" title="${name}">${value}</span>';
<EmojiPickerComponent itemTemplate={itemTemplate}></EmojiPickerComponent>
```

### Translate the texts to German

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import { L10n } from '@syncfusion/ej2-base';

L10n.load({
    'de': {
        'emojipicker': {
            emojiPicker: 'Emoji-Auswahl',
            searchEmoji: 'Emoji suchen',
            noResultsFound: 'Keine Ergebnisse gefunden',
            recentlyUsed: 'Zuletzt verwendet',
            searchResults: 'Suchergebnisse',
            resultsFound: '{0} Ergebnisse gefunden',
            emojiCategories: 'Emoji-Kategorien',
            escToClose: 'Esc zum Schließen',
            other: 'Andere'
        }
    }
});
<EmojiPickerComponent locale='de'></EmojiPickerComponent>
```

### Handle the select event

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import type { EmojiSelectEventArgs } from '@syncfusion/ej2-react-emoji-picker';

function onSelect(args: EmojiSelectEventArgs): void {
    console.log('selected', args.item.value, args.source);
}
<EmojiPickerComponent select={onSelect}></EmojiPickerComponent>
```

## Key Properties

| Property | Type | Description |
|---|---|---|
| `items` | `EmojiPickerItemModel[]` | Custom items. When empty, the built-in emoji set is used. |
| `enableSearch` | `boolean` | Shows the search box in the popup (default: `true`). |
| `showRecent` | `boolean` | Shows the Recently Used category (default: `true`). |
| `enablePersistence` | `boolean` | Keeps recent items in local storage across page loads. |
| `popupWidth` / `popupHeight` | `string \| number` | Popup size. The default `auto` uses the theme size. |
| `showButton` | `boolean` | Renders the built-in button (default: `true`). |
| `relateTo` | `HTMLElement \| string` | Element, or CSS selector, that the popup is positioned against. |
| `focusOnClose` | `boolean` | Moves the focus back to the Emoji Picker when the popup closes (default: `true`). |
| `iconCss` | `string` | CSS classes of the button icon (default: `e-icons e-emoji`). |
| `cssClass` | `string` | CSS classes added to the button and the popup. |
| `disabled` | `boolean` | Disables the Emoji Picker (default: `false`). |
| `itemTemplate` | `string \| Function` | Custom rendering of each item. |
| `locale` | `string` | Culture for the localized texts. |
| `enableRtl` | `boolean` | Right-to-left layout. |

## Key Events

| Event | Arguments | Description |
|---|---|---|
| `select` | `EmojiSelectEventArgs` | An item is selected. Set `cancel` to keep the popup open. |
| `search` | `EmojiSearchEventArgs` | The search text changes. |
| `beforeOpen` / `open` | `EmojiPickerBeforeOpenCloseEventArgs` / `EmojiPickerOpenCloseEventArgs` | The popup is about to open, or has opened. |
| `beforeClose` / `close` | `EmojiPickerBeforeOpenCloseEventArgs` / `EmojiPickerOpenCloseEventArgs` | The popup is about to close, or has closed. |
| `created` / `destroyed` | `Event` | The component is rendered, or destroyed. |

## Key Methods

| Method | Description |
|---|---|
| `show()` / `hide()` | Opens or closes the popup. |
| `toggle()` | Opens the popup when closed, and closes it when open. |
| `isOpen()` | Returns `true` when the popup is open. |
| `focusIn()` | Sets the focus to the Emoji Picker. |
| `recordRecent(item)` | Adds an item to the recently used emojis. |
| `destroy()` | Removes the component and its popup from the page. |

## Common Use Cases

**Chat Message Composer** - Insert emojis at the caret of a message box, with the recent category for quick reactions

**Comment and Reaction Bar** - Show a flat grid of a few reactions with search and categories turned off

**Special Character Picker** - Use custom items with currency symbols, arrows, or other characters in a form field

**Localized Forms** - Translate the popup texts with `L10n.load` and right-to-left layout for Arabic or Hebrew users

**Custom Trigger** - Open the popup from an existing toolbar button or menu item with `showButton={false}` and `relateTo`
