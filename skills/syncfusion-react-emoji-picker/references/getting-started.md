# Getting Started with React Emoji Picker

How to install `@syncfusion/ej2-react-emoji-picker` in a Vite + React + TypeScript app and render `EmojiPickerComponent`.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Create a Vite React app](#create-a-vite-react-app)
- [Install the package](#install-the-package)
- [Add the theme CSS](#add-the-theme-css)
- [First Emoji Picker](#first-emoji-picker)
- [Run the app](#run-the-app)
- [Built-in emoji set or custom items](#built-in-emoji-set-or-custom-items)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Node.js `24.13.0` or later (includes npm).
- This guide uses Vite as bundler and dev server.
- The system requirements for Syncfusion React components.

## Create a Vite React app

```bash
npm create vite@latest my-app -- --template react-ts
```

When asked for a linter choose ESLint or Oxlint. When asked whether to install dependencies and start now, choose **No**
(the Syncfusion packages are not installed yet). Then:

```bash
cd my-app
npm install
```

## Install the package

```bash
npm install @syncfusion/ej2-react-emoji-picker
```

The package provides `EmojiPickerComponent` and the TypeScript types for its items, events, and event arguments. Import
every name from `@syncfusion/ej2-react-emoji-picker`.

## Add the theme CSS

```bash
npm install @syncfusion/ej2-tailwind3-theme
```

Remove the default Vite styles from `src/App.css` and `src/index.css`, then add to `src/App.css`:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/emoji-picker/index.css';
```

The `emoji-picker/index.css` file loads the styles that the Emoji Picker needs. Other Syncfusion themes, such as Bootstrap 5.3,
Fluent 2, and Material 3, are available from the same theme packages. For theme options, see the Syncfusion theme
documentation.

## First Emoji Picker

`src/App.tsx`:

```tsx
import * as React from 'react';
import { EmojiPickerComponent } from '@syncfusion/ej2-react-emoji-picker';
import './App.css';

function App() {
    return (
        <EmojiPickerComponent></EmojiPickerComponent>
    );
}

export default App;
```

The component renders a button with an emoji icon. Selecting the button opens the palette in a popup. The palette uses the
built-in emoji set until you set the `items` property.

## Run the app

```bash
npm run dev
```

## Built-in emoji set or custom items

| Setup | Result |
|---|---|
| No `items` value | The built-in emoji set is shown in seven categories, with the category toolbar and search box. |
| `items` with `groupBy` values | Items are shown in categories in the order that the categories first appear. |
| `items` without `groupBy` values | Items are shown in one flat grid with no category toolbar. |

See [emoji-items.md](emoji-items.md) for the item fields and the rules for categories.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| The button is unstyled or the popup has no layout | The theme CSS is not imported. Add the `emoji-picker/index.css` import from the theme package to `src/App.css`. |
| Default Vite styles change the component look | Clear the contents of `src/index.css` and `src/App.css` before adding the theme import. |
| `Cannot find module '@syncfusion/ej2-react-emoji-picker'` | The package is not installed. Run `npm install @syncfusion/ej2-react-emoji-picker` in the project folder. |
