# Appearance in React Emoji Picker

How to change the button icon, add CSS classes to one instance, disable the component, and style it with themes and CSS.

## Table of Contents

- [Custom icon](#custom-icon)
- [CSS class](#css-class)
- [Disabled state](#disabled-state)
- [Themes](#themes)
- [CSS classes for customization](#css-classes-for-customization)

## Custom icon

The Emoji Picker button shows only an icon. The `iconCss` property sets the CSS classes of the icon. The default value is
`e-icons e-emoji`. The accessible name of the button is the localized **Emoji Picker** text.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

<EmojiPickerComponent iconCss='e-custom-icon'></EmojiPickerComponent>
```

Define the icon in CSS. The following rule shows a smiling face:

```css
.e-custom-icon::before {
    content: '\1F60A';
    font-size: 18px;
}
```

## CSS class

The `cssClass` property adds one or more CSS classes, separated by a space, to both the Emoji Picker button and the popup.
Use it to style one Emoji Picker without changing the others.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

<EmojiPickerComponent cssClass='e-custom-picker'></EmojiPickerComponent>
```

```css
.e-emoji-picker.e-custom-picker,
.e-emoji-picker-popup.e-custom-picker .e-emoji-picker-header {
    background-color: #e0f2fe;
}

.e-emoji-picker-popup.e-custom-picker .e-emoji-picker-item:hover {
    background-color: #bae6fd;
}
```

## Disabled state

To disable the Emoji Picker, set the `disabled` property to `true`. A disabled Emoji Picker cannot be opened, and an open popup
is closed when the property changes to `true`.

```tsx
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';

<EmojiPickerComponent disabled={true}></EmojiPickerComponent>
```

## Themes

The Emoji Picker supports the Syncfusion built-in themes, such as Tailwind 3, Bootstrap 5.3, Fluent 2, Material 3, and High
Contrast, in light and dark modes. Use the Syncfusion Theme Studio to customize a theme.

## CSS classes for customization

The following CSS classes can be used to customize the Emoji Picker.

| CSS class | Element |
|---|---|
| `e-emoji-picker` | The Emoji Picker button. |
| `e-emoji-picker-popup` | The popup. |
| `e-emoji-picker-header` | The header that contains the search box. |
| `e-emoji-picker-search` | The search box. |
| `e-emoji-picker-toolbar` | The category toolbar. |
| `e-emoji-picker-category` | A category button in the toolbar. |
| `e-emoji-picker-content` | The scrollable area of the palette. |
| `e-emoji-picker-grid` | The grid of items. |
| `e-emoji-picker-item` | An item in the grid. |
| `e-emoji-picker-selected` | The last selected item. |
| `e-emoji-picker-no-result` | The message shown when the search finds no items. |
| `e-emoji-picker-footer` | The footer that shows the focused item and the **Esc to close** hint. |
