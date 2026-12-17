# Text Formatting in React Modern Rich Text Editor

Inline (character-level) formatting for `RichTextEditorUIComponent`: bold/italic/underline/strikethrough, subscript/superscript, inline code, text case, font family, font size, font color, background (highlight) color, line height, clear formatting and the format painter. Every feature is an extension; a toolbar item is dropped (with a console warning) when its extension is not loaded.

## Table of Contents
- [Setup Rules That Apply to Every Feature](#setup-rules-that-apply-to-every-feature)
- [Feature Map](#feature-map)
- [Inline Formats (Bold, Italic, Underline, Strikethrough, Inline Code)](#inline-formats-bold-italic-underline-strikethrough-inline-code)
- [Subscript and Superscript](#subscript-and-superscript)
- [Uppercase and Lowercase](#uppercase-and-lowercase)
- [Font Family](#font-family)
- [Font Size](#font-size)
- [Font Color and Background Color](#font-color-and-background-color)
- [Line Height](#line-height)
- [Clear Formatting](#clear-formatting)
- [Format Painter](#format-painter)
- [Applying Formats from Code](#applying-formats-from-code)
- [Intercepting Formatting Commands](#intercepting-formatting-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup Rules That Apply to Every Feature

- Import everything from `@syncfusion/ej2-react-richtexteditor-ui`.
- Theme CSS (in `App.css` / `index.css`):
  ```css
  @import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
  ```
- With no `extensions` prop (or an empty array) the editor loads `basicExtension`. As soon as you pass a non-empty `extensions` array it **replaces** the default, so always include `basicExtension` (or `standardExtension`) next to individual extensions: `extensions={[basicExtension, fontColorExtension]}`.
- Loading an extension does **not** add its toolbar item. Add the item string to `toolbarSettings.items` (or `quickToolbarSettings.text`).
- Define settings objects and extension arrays outside the component (or memoize them) so re-renders do not recreate them.
- Settings types: use exported models where they exist (`ToolbarSettingsModel`, `FontColorModel`, `BackgroundColorModel`, `ClearFormatSettingsModel`, `FormatPainterSettingsModel`). For `fontFamily`, `fontSize`, `lineHeight` use `RichTextEditorUIModel['fontFamily']` etc. (no standalone `FontFamilyModel` export is listed in the public model index; the UG samples use the indexed type).

## Feature Map

| Feature | Toolbar item | Extension | In preset | Command builder |
| --- | --- | --- | --- | --- |
| Bold | `Bold` | `boldExtension` | basic | `bold()` |
| Italic | `Italic` | `italicExtension` | basic | `italic()` |
| Underline | `Underline` | `underlineExtension` | basic | `underline()` |
| Strikethrough | `Strikethrough` | `strikeThroughExtension` | basic | `strikethrough()` |
| Inline code | `InlineCode` | `inlineCodeExtension` | basic | `inlineCode()` |
| Subscript | `Subscript` | `subscriptExtension` | standard | `subscript()` |
| Superscript | `Superscript` | `superscriptExtension` | standard | `superscript()` |
| Uppercase | `UpperCase` | `toUpperCaseExtension` | standard | `uppercase()` |
| Lowercase | `LowerCase` | `toLowerCaseExtension` | standard | `lowercase()` |
| Font family | `FontName` | `fontFamilyExtension` | standard | `fontName().family(...)` |
| Font size | `FontSize` | `fontSizeExtension` | standard | `fontSize().size(...)` |
| Font color | `FontColor` | `fontColorExtension` | standard | `fontColor().color(...)` |
| Background color | `BackgroundColor` | `backgroundColorExtension` | standard | `backgroundColor().color(...)` |
| Line height | `LineHeight` | `lineHeightExtension` | standard | `lineHeight().lineHeight(...)` |
| Clear format | `ClearFormat` | `clearFormatExtension` | standard | `clearFormat()` |
| Format painter | `FormatPainter` | `formatPainterExtension` | standard | `copyFormat()`, `pasteFormat()`, `stopFormatPainter()`, `clearCopiedFormat()` |

Note the casing traps: the toolbar item is `Strikethrough` but the extension is `strikeThroughExtension`; the toolbar items are `UpperCase` / `LowerCase` but the extensions are `toUpperCaseExtension` / `toLowerCaseExtension` and the commands are `uppercase()` / `lowercase()`; the font family toolbar item is `FontName` and its command is `fontName()`.

The default toolbar (basic preset) is: `Undo, Redo, |, Bold, Italic, Underline, Strikethrough, |, Formats, Quote, |, NumberFormatList, BulletFormatList, |, Link, |, HorizontalLine, InlineCode`.

## Inline Formats (Bold, Italic, Underline, Strikethrough, Inline Code)

These are in `basicExtension`, so the default editor already has them. `InlineCode` renders the selection in a monospace font for short code fragments; use a code block for multi-line code (see `block-formatting.md`).

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';
import './App.css';

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'InlineCode']
};

function App() {
    return (
        <RichTextEditorUIComponent
            toolbarSettings={toolbarSettings}
            value="<p>Select some text and press <strong>Ctrl+B</strong>.</p>"
        />
    );
}

export default App;
```

### Inline formats in the quick toolbar

The text quick toolbar appears next to a text selection. `quickToolbarSettings.text` defaults to `null`, which means no text quick toolbar is rendered until you set items.

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, RichTextEditorUIModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    text: ['Bold', 'Italic', 'Underline', '|', 'Formats', 'Link']
};

function App() {
    return <RichTextEditorUIComponent quickToolbarSettings={quickToolbarSettings} />;
}

export default App;
```

### Markdown-style auto-format

With `interactionSettings.enableAutoFormat` (default `true`), typing Markdown syntax such as `**text**` applies the format. Set `interactionSettings={{ enableAutoFormat: false }}` to keep the characters as plain text.

## Subscript and Superscript

Load `subscriptExtension` and `superscriptExtension` (both in `standardExtension`) and add `Subscript` / `Superscript`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, subscriptExtension, superscriptExtension,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, subscriptExtension, superscriptExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Subscript', 'Superscript'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            toolbarSettings={toolbarSettings}
            value="<p>H2O and x2</p>"
        />
    );
}

export default App;
```

## Uppercase and Lowercase

`UpperCase` and `LowerCase` change the characters of the selected text itself (not a CSS `text-transform` style), so the change is permanent and survives export.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, toUpperCaseExtension, toLowerCaseExtension,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, toUpperCaseExtension, toLowerCaseExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['UpperCase', 'LowerCase'] };

function App() {
    return <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings} />;
}

export default App;
```

## Font Family

Extension: `fontFamilyExtension`. Toolbar item: `FontName`. Property: `fontFamily`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the dropdown in the toolbar |
| `items` | `FontFamilyItem[]` | Default, Arial, Helvetica, Times New Roman, Courier New | Dropdown entries |

`FontFamilyItem`: `{ text: string; id?: string; command?: string; value?: string }`. `text` is shown in the dropdown, `value` is the CSS font family applied. An item with `value: 'Default'` removes the font family so the text inherits the editor font.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, fontFamilyExtension, RichTextEditorUIModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const fontFamily: RichTextEditorUIModel['fontFamily'] = {
    width: '160px',
    items: [
        { text: 'Default', value: 'Default' },
        { text: 'Segoe UI', value: 'Segoe UI' },
        { text: 'Roboto', value: 'Roboto' },
        { text: 'Georgia', value: 'Georgia' },
        { text: 'Monospace', value: 'Consolas, "Courier New", monospace' }
    ]
};

const extensions = [basicExtension, fontFamilyExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['FontName', '|', 'Bold', 'Italic'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            fontFamily={fontFamily}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

To use a web font, load it on the page first (for example a `<link>` to the font stylesheet in `index.html`), then add it to `items`.

## Font Size

Extension: `fontSizeExtension`. Toolbar item: `FontSize`. Property: `fontSize`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string` | `null` | Width of the dropdown in the toolbar |
| `items` | `FontSizeItem[]` | Default, 8, 10, 12, 14, 16, 18, 24 (values in `px`) | Dropdown entries |

`FontSizeItem`: `{ text: string; id?: string; command?: string; value?: string }`. `value` must include a CSS unit (for example `'14px'`). `value: 'Default'` removes the size.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, fontFamilyExtension, fontSizeExtension,
    RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const fontSize: RichTextEditorUIModel['fontSize'] = {
    width: '80px',
    items: [
        { text: 'Default', value: 'Default' },
        { text: '12', value: '12px' },
        { text: '16', value: '16px' },
        { text: '20', value: '20px' },
        { text: '32', value: '32px' }
    ]
};

const extensions = [basicExtension, fontFamilyExtension, fontSizeExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['FontName', 'FontSize'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            fontSize={fontSize}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

## Font Color and Background Color

Extensions: `fontColorExtension`, `backgroundColorExtension`. Toolbar items: `FontColor`, `BackgroundColor`. Properties: `fontColor` (`FontColorModel`) and `backgroundColor` (`BackgroundColorModel`). Both open a split-button color picker; clicking the main part of the button applies the current color.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `string` | `'#DC2626'` (font) / `'#FFF7C7'` (background) | Color applied by the main button |
| `mode` | `'Palette' \| 'Picker'` | `'Palette'` | Preset swatches or a full color picker |
| `columns` | `number` | `5` | Swatches per row in the palette |
| `preset` | `{ [key: string]: string[] }` | `{ Custom: [25 colors] }` | Named palettes (key = group label) |
| `modeSwitcher` | `boolean` | `false` | Shows a button to switch palette/picker |
| `showRecentColors` | `boolean` | `true` | Shows recently used colors |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, fontColorExtension, backgroundColorExtension,
    FontColorModel, BackgroundColorModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const fontColor: FontColorModel = {
    default: '#1D4ED8',
    columns: 4,
    modeSwitcher: true,
    preset: { Brand: ['#1D4ED8', '#0F766E', '#B45309', '#BE123C', '#111827', '#6B7280', '#FFFFFF', '#000000'] }
};

const backgroundColor: BackgroundColorModel = { mode: 'Picker', showRecentColors: false };

const extensions = [basicExtension, fontColorExtension, backgroundColorExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', '|', 'FontColor', 'BackgroundColor'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            fontColor={fontColor}
            backgroundColor={backgroundColor}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

## Line Height

Extension: `lineHeightExtension`. Toolbar item: `LineHeight`. Property: `lineHeight`. Applies to whole paragraphs (all blocks in the selection), not to characters.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `supportAllValues` | `boolean` | `false` | Shows a line height from loaded/pasted content that is not in `items` as a `Custom: {value}` entry |
| `items` | `LineHeightItem[]` | Default, 1, 1.15, 1.5, 2, 2.5, 3 | Dropdown entries |

`LineHeightItem`: `{ text: string; id?: string; command?: string; value?: string }`. `value` is a unitless multiplier string; `'Default'` clears the line height.

Note: the source only applies the closed set `'1' | '1.15' | '1.5' | '2' | '2.5' | '3'` (and `'Default'` to clear). Any other value (for example `'1.6'` or `'24px'`) is silently ignored. You can rename these values (`text`) and choose a subset, but you cannot add new values. (The UG sample "Relaxed = 1.6" does not take effect.)

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, lineHeightExtension, RichTextEditorUIModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

// Only '1', '1.15', '1.5', '2', '2.5', '3' and 'Default' are applied by the editor.
const lineHeight: RichTextEditorUIModel['lineHeight'] = {
    supportAllValues: true,
    items: [
        { text: 'Default', value: 'Default' },
        { text: 'Single', value: '1' },
        { text: 'Relaxed', value: '1.5' },
        { text: 'Double', value: '2' }
    ]
};

const extensions = [basicExtension, lineHeightExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Formats', '|', 'LineHeight'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            lineHeight={lineHeight}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

## Clear Formatting

Extension: `clearFormatExtension`. Toolbar item: `ClearFormat`. Command: `clearFormat()`. Shortcut: Ctrl + Shift + R.

`clearFormatSettings` (`ClearFormatSettingsModel`) decides what is removed. It is read every time the command runs, so runtime changes apply immediately.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `clearInlineFormat` | `boolean` | `true` | Removes inline marks: bold, italic, underline, strikethrough, font family/size, font/background color |
| `clearBlockFormat` | `boolean` | `false` | Turns headings, blockquotes, alignment, indentation and lists back into plain paragraphs |
| `clearProtectedFormat` | `boolean` | `false` | Also removes marks that are normally kept, such as hyperlinks. Only effective when `clearInlineFormat` is also `true` |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, clearFormatExtension, ClearFormatSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const clearFormatSettings: ClearFormatSettingsModel = {
    clearInlineFormat: true,
    clearBlockFormat: true,     // also reset headings, quotes, lists, alignment
    clearProtectedFormat: false // keep links
};

const extensions = [basicExtension, clearFormatExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Formats', 'Bold', 'Italic', '|', 'ClearFormat'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            clearFormatSettings={clearFormatSettings}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

Note: the `ClearFormatSettings.clearInlineFormat` doc comment in source lists "hyperlinks" among the removed marks, while `clearProtectedFormat` says hyperlinks are preserved unless it is `true`. The extension passes `ignoreClearable: clearProtectedFormat`, so treat links as kept by default.

## Format Painter

Extension: `formatPainterExtension` (in `standardExtension`). Toolbar item: `FormatPainter`.

How users use it:
1. Put the cursor in text that has the wanted formatting and click **Format Painter**.
2. Select the target text. The formatting is applied on pointer-up and the painter turns off (once mode).
3. Double-click **Format Painter** for sticky mode (apply to many selections); click it again to stop. While active, the toolbar item is pressed (`aria-pressed="true"`) and the editor shows a brush cursor.

### formatPainterSettings

`formatPainterSettings` (`FormatPainterSettingsModel`) is **read once when the editor is created**; changing it later has no effect.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `include` | `FormatPainterFilterModel` | `{}` | Narrows what is copied/applied. A missing part allows everything eligible |
| `exclude` | `FormatPainterFilterModel` | `{}` | Removes marks/blocks/attributes from copying |

`FormatPainterFilterModel`:

| Field | Type | Description |
| --- | --- | --- |
| `marks` | `string[]` | Mark names, such as `bold`, `italic`, `textStyle` |
| `blocks` | `string[]` | Block node names, such as `heading`, `blockquote`; `'*'` matches every block |
| `attributes` | `Record<string, string[]>` | Attribute keys per mark/block, such as `{ textStyle: ['color'] }` |

The `link`, `commentThread` and `trackedDeletion` marks are always excluded, whatever you configure.

### Events

| Event | Args type | Fields |
| --- | --- | --- |
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat` |
| `formatPainted` | `FormatPaintedEventArgs` | `name`, `ranges` (`{ from, to }[]`), `marks` (`string[]`), `blockApplied`, `mode` |

`formatPainted` reports the attempt, not a committed change: a rejected or empty paste can still raise it.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, FormatPainterSettingsModel,
    FormatPainterStateChangeEventArgs, FormatPaintedEventArgs, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

// Copy inline styles only (no block formats), and never copy font size.
const formatPainterSettings: FormatPainterSettingsModel = {
    exclude: { blocks: ['*'], attributes: { textStyle: ['fontSize'] } }
};

const extensions = [standardExtension];
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'FontColor', 'BackgroundColor', '|', 'FormatPainter', 'ClearFormat']
};

function App() {
    const [mode, setMode] = React.useState<string>('idle');

    const onStateChange = React.useCallback((args: FormatPainterStateChangeEventArgs) => {
        setMode(args.mode);
    }, []);

    const onPainted = React.useCallback((args: FormatPaintedEventArgs) => {
        console.log('Painted marks:', args.marks, 'block applied:', args.blockApplied);
    }, []);

    return (
        <>
            <div>Format painter: {mode}</div>
            <RichTextEditorUIComponent
                extensions={extensions}
                toolbarSettings={toolbarSettings}
                formatPainterSettings={formatPainterSettings}
                formatPainterStateChange={onStateChange}
                formatPainted={onPainted}
            />
        </>
    );
}

export default App;
```

### Format painter commands

| Builder | Description |
| --- | --- |
| `copyFormat(mode?)` | Copies the formatting at the cursor. `mode`: `'once'` (default), `'sticky'` or `'none'` |
| `pasteFormat()` | Applies the copied formatting to the selection |
| `stopFormatPainter()` | Turns the painter off |
| `clearCopiedFormat()` | Discards the copied formatting |

Note: `copyFormat` takes the mode as a method argument (`copyFormat('sticky')`), not as a chained setter. The `'none'` mode exists in source (copy without activating paint mode) but is not documented in the UG.

Keyboard: Alt + Shift + C copies the formatting at the cursor without turning on paint mode; Alt + Shift + V applies it to the selection. These two are fixed in the extension and are not part of `keyBindings`.

## Applying Formats from Code

Get the instance with `useRef<RichTextEditorUIComponent>(null)` and call `commands()`. Each builder's `apply()` returns `Promise<CommandExecutedEventArgs>` (check `status`: `'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`). Commands act on the current selection; the matching extension must be loaded.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, CommandExecutedEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const highlight = async () => {
        const editor = editorRef.current;
        if (!editor) { return; }
        await editor.commands().bold().apply();
        await editor.commands().fontColor().color('#1D4ED8').apply();
        await editor.commands().backgroundColor().color('#FFF7C7').apply();
        const result: CommandExecutedEventArgs = await editor.commands().fontSize().size('20px').apply();
        console.log(result.command, result.status);
    };

    return (
        <>
            <button onClick={highlight}>Highlight selection</button>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} />
        </>
    );
}

export default App;
```

Full list of builder calls for this area (all verified in `command-builder.ts`):

```typescript
editor.commands().bold().apply();
editor.commands().italic().apply();
editor.commands().underline().apply();
editor.commands().strikethrough().apply();
editor.commands().subscript().apply();
editor.commands().superscript().apply();
editor.commands().inlineCode().apply();
editor.commands().uppercase().apply();
editor.commands().lowercase().apply();
editor.commands().fontName().family('Georgia').apply();      // 'Default' clears
editor.commands().fontSize().size('20px').apply();           // 'Default' clears
editor.commands().fontColor().color('#1D4ED8').apply();
editor.commands().backgroundColor().color('#FFF7C7').apply();
editor.commands().lineHeight().lineHeight('1.5').apply();    // 'Default' clears
editor.commands().clearFormat().apply();
editor.commands().copyFormat('sticky').apply();
editor.commands().pasteFormat().apply();
editor.commands().stopFormatPainter().apply();
editor.commands().clearCopiedFormat().apply();
```

Tip: a toolbar button outside the editor steals focus. If a command seems to do nothing, make sure the editor selection still exists (for example use `onMouseDown={e => e.preventDefault()}` on the external button).

## Intercepting Formatting Commands

`beforeCommandExecute` fires before every command (toolbar, keyboard, quick toolbar, slash, API) and can cancel it or change `value`; `commandExecuted` fires after. Command names in these events are the internal names: `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase`, `setFontFamily`, `setFontSize`, `fontColor`, `backgroundColor`, `setLineHeight`, `clearFormat`, `copyFormat`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat`.

Note: the builder `fontName()` raises `setFontFamily`, `fontSize()` raises `setFontSize`, `lineHeight()` raises `setLineHeight`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const ALLOWED_COLORS = ['#000000', '#1D4ED8', '#DC2626'];

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    // Block underline everywhere.
    if (args.command === 'underline') {
        args.cancel = true;
    }
    // Only allow brand colors.
    if (args.command === 'fontColor' && ALLOWED_COLORS.indexOf(args.value.color.toUpperCase()) === -1) {
        args.cancel = true;
    }
    // Cap font size at 32px.
    if (args.command === 'setFontSize' && parseInt(args.value.size, 10) > 32) {
        args.value = { size: '32px' };
    }
};

const extensions = [standardExtension];

function App() {
    return <RichTextEditorUIComponent extensions={extensions} beforeCommandExecute={beforeCommandExecute} />;
}

export default App;
```

## Keyboard Shortcuts

| `keyBindings` key | Default (Windows) | Action | Needs |
| --- | --- | --- | --- |
| `bold` | Ctrl + B | Bold | `boldExtension` |
| `italic` | Ctrl + I | Italic | `italicExtension` |
| `underline` | Ctrl + U | Underline | `underlineExtension` |
| `strikethrough` | Ctrl + Shift + S | Strikethrough | `strikeThroughExtension` |
| `inlinecode` | Ctrl + E | Inline code | `inlineCodeExtension` |
| `subscript` | Ctrl + = | Subscript | `subscriptExtension` |
| `superscript` | Ctrl + Shift + = | Superscript | `superscriptExtension` |
| `uppercase` | Ctrl + Shift + U | Uppercase | `toUpperCaseExtension` |
| `lowercase` | Ctrl + Shift + L | Lowercase | `toLowerCaseExtension` |
| `clear-format` | Ctrl + Shift + R | Clear format | `clearFormatExtension` |
| (fixed) | Alt + Shift + C / Alt + Shift + V | Copy / apply format | `formatPainterExtension` |

On macOS `ctrl` maps to Cmd. Font family, font size, colors and line height have no default shortcuts.

Rebind or remove with `keyBindings` (`EditorKeyBindingMap`); unspecified actions keep their defaults, an empty string removes a shortcut:

```tsx
<RichTextEditorUIComponent keyBindings={{ strikethrough: 'ctrl+alt+s', 'clear-format': '' }} />
```

Note: with `alignmentExtension` loaded, Ctrl+E would also be center-align in the headless layer; the editor routes it to inline code while `inlinecode` is bound to Ctrl+E.

## Common Use Cases

**Minimal "comment box" editor (bold, italic, link only)**

```tsx
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Link'] };
<RichTextEditorUIComponent toolbarSettings={toolbarSettings} />   // basic preset is enough
```

**Brand-restricted typography**: offer only brand fonts and sizes, a brand color palette, and hide recent colors.

```tsx
const fontFamily: RichTextEditorUIModel['fontFamily'] = {
    items: [{ text: 'Default', value: 'Default' }, { text: 'Inter', value: 'Inter, sans-serif' }]
};
const fontSize: RichTextEditorUIModel['fontSize'] = {
    items: [{ text: 'Body', value: '16px' }, { text: 'Large', value: '20px' }, { text: 'Small', value: '13px' }]
};
const fontColor: FontColorModel = {
    default: '#0F172A', columns: 3, showRecentColors: false,
    preset: { Brand: ['#0F172A', '#2563EB', '#DC2626', '#16A34A', '#F59E0B', '#FFFFFF'] }
};
const extensions = [basicExtension, fontFamilyExtension, fontSizeExtension, fontColorExtension];
```

**"Mark as important" button** that applies bold + red + yellow highlight from outside the editor: chain `bold()`, `fontColor().color('#DC2626')`, `backgroundColor().color('#FEF08A')` as in [Applying Formats from Code](#applying-formats-from-code).

**Reset pasted content to plain paragraphs**: set `clearFormatSettings={{ clearInlineFormat: true, clearBlockFormat: true, clearProtectedFormat: true }}`, select all and run `commands().clearFormat().apply()`.

**Format painter that copies only colors**: `formatPainterSettings={{ include: { marks: ['textStyle'], attributes: { textStyle: ['color', 'backgroundColor'] } }, exclude: { blocks: ['*'] } }}`. Attribute names inside `textStyle` (`color`, `fontSize`, ...) follow the headless schema; `fontSize` is confirmed by the UG sample, other attribute names were not verified in this source.

**Show the active format painter state in your own UI**: handle `formatPainterStateChange` and store `args.mode` in React state (example above).

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item missing, console says `toolbar item "X" was ignored because the "..." extension is not loaded` | Add the extension to `extensions` |
| Bold/italic stopped working after adding `extensions` | A non-empty `extensions` replaces the default; include `basicExtension` or `standardExtension` |
| Custom line height value does nothing | Only `1, 1.15, 1.5, 2, 2.5, 3` (and `Default`) are applied |
| `formatPainterSettings` change at runtime ignored | Read only at creation; re-mount the component (change its `key`) to apply |
| Links survive Clear Format | By design; set `clearProtectedFormat: true` (with `clearInlineFormat: true`) |
| Headings/lists survive Clear Format | `clearBlockFormat` defaults to `false` |
| Command from an external button does nothing | Editor lost its selection; prevent focus loss on the button, or check `status === 'noop'` in the returned promise |
| `StrikeThrough` / `SuperScript` / `Alignments` items from the classic editor not recognized | Modern names are `Strikethrough`, `Superscript`, `Subscript`, `Alignment` |
| Used command hooks from another editor | Not in this editor; use `beforeCommandExecute` / `commandExecuted` |
