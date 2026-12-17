# Item Template in React Emoji Picker

How the `itemTemplate` property customizes the rendering of each item in the palette.

## Table of Contents

- [Default rendering](#default-rendering)
- [Template forms](#template-forms)
- [Custom item element](#custom-item-element)
- [Keyboard and accessibility](#keyboard-and-accessibility)

## Default rendering

By default, the `value` of each item is shown in the palette. The `itemTemplate` property replaces this rendering.

## Template forms

The template can be one of the following:

* A template string. Use `${value}`, `${name}`, `${keywords}`, and `${groupBy}` to read the fields of the item.
* The CSS selector of a template element in the page.
* A function.

The item is passed to the template, so you can use its `value`, `name`, `keywords`, and `groupBy` fields.

## Custom item element

The following example shows each item in a custom element that grows when it is hovered.

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

function App() {
    // Renders each item with a custom element.
    const itemTemplate: string = '<span class="e-custom-emoji" title="${name}">${value}</span>';

    return (
        <EmojiPickerComponent itemTemplate={itemTemplate}></EmojiPickerComponent>
    );
}

export default App;
```

```css
.e-custom-emoji {
    display: inline-block;
    transition: transform 0.15s ease-in-out;
}

.e-emoji-picker-item:hover .e-custom-emoji {
    transform: scale(1.3);
}
```

## Keyboard and accessibility

The template only changes the content of the item. Keyboard navigation, selection, and the accessible name of the item work in
the same way as for the default items. Keep the `name` field meaningful, because it is used as the accessible name.
