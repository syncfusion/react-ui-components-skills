# Getting Started with React Modern Rich Text Editor

How to install `@syncfusion/ej2-react-richtexteditor-ui` in a Vite + React + TypeScript app, render `RichTextEditorUIComponent`,
size and style it, and migrate from the classic `RichTextEditorComponent` (`@syncfusion/ej2-react-richtexteditor`).
Applies to version `36.1.1` and later (the first version with the `extensions` property).

## Table of Contents

- [Prerequisites](#prerequisites)
- [Create a Vite React app](#create-a-vite-react-app)
- [Install the package](#install-the-package)
- [Add the theme CSS](#add-the-theme-css)
- [First editor](#first-editor)
- [Run the app](#run-the-app)
- [Mental model: extensions + toolbar items](#mental-model-extensions--toolbar-items)
- [Full-featured starter](#full-featured-starter)
- [Imperative access with a ref](#imperative-access-with-a-ref)
- [Basic setup properties](#basic-setup-properties)
- [Appearance](#appearance)
- [Common use cases](#common-use-cases)
- [Migrating from the classic RichTextEditorComponent](#migrating-from-the-classic-richtexteditorcomponent)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- Node.js `24.13.0` or later (includes npm).
- This guide uses Vite as bundler and dev server.

## Create a Vite React app

```bash
npm create vite@latest my-app -- --template react-ts
```

When asked for a linter choose Oxlint or ESLint. When asked whether to install dependencies and start now, choose **No**
(the Syncfusion packages are not installed yet). Then:

```bash
cd my-app
npm install
```

## Install the package

```bash
npm install @syncfusion/ej2-react-richtexteditor-ui
```

This installs the packages the editor depends on, including the editing engine `@syncfusion/ej2-headless-editor` and the
framework-agnostic `@syncfusion/ej2-richtexteditor-ui`. The React package re-exports everything from
`@syncfusion/ej2-richtexteditor-ui`, so import every name (component, extensions, settings models, event-arg types) from
`@syncfusion/ej2-react-richtexteditor-ui`.

## Add the theme CSS

```bash
npm install @syncfusion/ej2-tailwind3-theme
```

Remove the default Vite styles from `src/App.css` and `src/index.css`, then add to `src/App.css`:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

The editor `index.css` already imports the styles of every control the editor uses (toolbar, dialogs, dropdowns, ...).
Do not import the classic `rich-text-editor/index.css` path; the modern editor uses `richtexteditor-ui`.

## First editor

`src/App.tsx`:

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent } from '@syncfusion/ej2-react-richtexteditor-ui';
import './App.css';

function App() {
    return (
        <RichTextEditorUIComponent />
    );
}

export default App;
```

With no options the editor loads `basicExtension` (bold, italic, underline, strikethrough, headings/paragraph formats, quote,
link, numbered/bulleted lists, inline code, horizontal rule) and shows the default toolbar:

```typescript
['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'Formats', 'Quote', '|',
 'NumberFormatList', 'BulletFormatList', '|', 'Link', '|', 'HorizontalLine', 'InlineCode']
```

## Run the app

```bash
npm run dev
```

Open the URL Vite prints (for example `http://localhost:5173`).

## Mental model: extensions + toolbar items

Every feature (table, image, font color, emoji, find and replace, ...) is an **extension**. To use a feature you do two things:

1. Load its extension in `extensions` (a preset such as `standardExtension`, or individual handles such as `tableExtension`).
2. Add its item to `toolbarSettings.items` (and/or quick toolbar or slash menu). A preset does **not** change the toolbar.

If a toolbar item's extension is not loaded, the item is dropped and the console warns:
`RichTextEditorUI: toolbar item "Table" was ignored because the "table" extension is not loaded.`
`extensions` is read once at render; changing it later has no effect. See `extensions.md` for the full map.

There is no `Inject` component and no `services` list in the modern editor.

## Full-featured starter

A typical "everything" editor: `standardExtension`, a rich toolbar, HTML value, uploads, sizing. Settings objects are defined
outside the component so re-renders do not recreate them.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel, ImageSettingsModel,
    ChangeEventArgs, RichTextEditorUIModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import './App.css';

const extensions: RichTextEditorUIModel['extensions'] = [standardExtension];

const toolbarSettings: ToolbarSettingsModel = {
    type: 'Auto',
    enableFloating: true,
    items: [
        'Undo', 'Redo', '|',
        'Formats', 'FontName', 'FontSize', 'LineHeight', '|',
        'Bold', 'Italic', 'Underline', 'Strikethrough', 'Subscript', 'Superscript', 'InlineCode', '|',
        'FontColor', 'BackgroundColor', 'ClearFormat', 'FormatPainter', '|',
        'Alignment', 'NumberFormatList', 'BulletFormatList', 'Checklist', 'Indent', 'Outdent', '|',
        'Link', 'Image', 'Video', 'Audio', 'Table', 'CodeBlock', 'Quote', 'Callout', 'HorizontalLine', 'EmojiPicker', '|',
        'FindReplace', 'SourceCode', 'Print', 'FullScreen'
    ]
};

const imageSettings: ImageSettingsModel = {
    allowedTypes: ['.png', '.jpg', '.jpeg', '.webp'],
    maxFileSize: 2000000,
    saveFormat: 'Base64'
};

const initialValue: string = '<h2>Welcome</h2><p>Start writing here.</p>';

function App() {
    const onChange = React.useCallback((args: ChangeEventArgs) => {
        // args.value is in the `valueFormat` format (HTML string here).
        console.log(args.action, args.value);
    }, []);

    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            toolbarSettings={toolbarSettings}
            imageSettings={imageSettings}
            valueFormat="html"
            value={initialValue}
            placeholder="Type something..."
            height={500}
            saveInterval={1000}
            change={onChange}
        />
    );
}

export default App;
```

`standardExtension` also loads: slash command (`/` menu), markdown, paste cleanup, counter (word/character footer), resize,
mention, AI Assist, import/export, print. Comments, Track Changes, Version History and Collaboration are **not** in any preset.

For a lighter bundle list only what you need:

```tsx
import {
    RichTextEditorUIComponent, basicExtension, tableExtension, imageExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, tableExtension, imageExtension];
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', '|', 'Link', 'Image', 'Table']
};

function App() {
    return <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings} />;
}

export default App;
```

## Imperative access with a ref

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent } from '@syncfusion/ej2-react-richtexteditor-ui';

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const makeBold = () => { editorRef.current?.commands().bold().apply(); };
    const insertSignature = () => {
        editorRef.current?.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
    };
    const logHtml = () => { console.log(editorRef.current?.getHtml()); };

    return (
        <div>
            <button onClick={makeBold}>Bold</button>
            <button onClick={insertSignature}>Signature</button>
            <button onClick={logHtml}>Log HTML</button>
            <RichTextEditorUIComponent ref={editorRef} />
        </div>
    );
}

export default App;
```

- `commands()` returns a builder; every chain ends with `.apply()`, which returns a `Promise<CommandExecutedEventArgs>`.
- Value getters: `getHtml()`, `getText()`, `getMarkdown()` (needs `markdownExtension`), `getDocument()`.
- Focus: `focusIn()`, `focusOut()`. UI actions: `editorRef.current.ui.print()`, `ui.fullScreen?.enter()`,
  `ui.sourceCode?.show()`, `ui.counter?.getWordCount()` (each getter is `undefined` when its extension is not loaded).

## Basic setup properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `string \| number` | `'100%'` | Editor width; number = pixels, or any CSS unit |
| `height` | `string \| number` | `'auto'` | Editor height; `'auto'` grows with content |
| `enabled` | `boolean` | `true` | `false` disables input and all toolbar items |
| `readOnly` | `boolean` | `false` | Content can be read/selected but not changed; content-changing toolbar items are disabled |
| `placeholder` | `string` | `''` | Hint text shown while the editor is empty (always-on core feature) |
| `cssClass` | `string` | `''` | Space-separated classes added to the root element |
| `htmlAttributes` | `{ [key: string]: string }` | `{}` | Attributes set on the root element (`title`, `aria-label`, `name`, ...) |
| `enableRtl` | `boolean` | `false` | Right-to-left layout, toolbar and content |
| `locale` | `string` | `'en-US'` | Culture for UI strings (translations: see the globalization reference) |
| `value` | `string \| EditorDocument` | `undefined` | Content in the format named by `valueFormat` |
| `valueFormat` | `'html' \| 'json' \| 'markdown'` | `'json'` | Format of `value` and `change` args; `'markdown'` needs `markdownExtension` |
| `saveInterval` | `number` | `10000` | ms after the last edit before `change` fires (blur flushes immediately) |
| `undoRedoSteps` | `number` | `30` | Undo history depth (always-on core) |
| `undoRedoTimer` | `number` | `300` | ms window that groups adjacent edits into one undo step |
| `enablePersistence` | `boolean` | `false` | Persist editor state in local storage across reloads |
| `enableFormSupport` | `boolean` | `false` | Renders a hidden `<textarea>` that carries the value in HTML form submit; enables `reset()` |
| `extensions` | `EditorExtension[]` | `[]` (loads `basicExtension`) | Features to load; read once at render |

### Size

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent } from '@syncfusion/ej2-react-richtexteditor-ui';

function App() {
    return <RichTextEditorUIComponent width="800px" height={400} />;
}

export default App;
```

### Disabled and read-only

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent } from '@syncfusion/ej2-react-richtexteditor-ui';

function App() {
    const [locked, setLocked] = React.useState(true);
    return (
        <div>
            <button onClick={() => setLocked(!locked)}>{locked ? 'Edit' : 'Lock'}</button>
            <RichTextEditorUIComponent
                readOnly={locked}
                valueFormat="html"
                value="<p>This content cannot be edited while locked.</p>"
            />
            <RichTextEditorUIComponent enabled={false} placeholder="Disabled editor" />
        </div>
    );
}

export default App;
```

In read-only mode tools that do not change content still work: source code view opens read-only, find and replace can
search but not replace.

### CSS classes and HTML attributes

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, RichTextEditorUIModel } from '@syncfusion/ej2-react-richtexteditor-ui';
import './App.css'; // .e-custom-editor { border: 2px solid #4f46e5; }

const htmlAttributes: RichTextEditorUIModel['htmlAttributes'] = { title: 'Article editor', name: 'article' };

function App() {
    return <RichTextEditorUIComponent cssClass="e-custom-editor e-compact" htmlAttributes={htmlAttributes} />;
}

export default App;
```

### Placeholder and RTL

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent } from '@syncfusion/ej2-react-richtexteditor-ui';

function App() {
    return (
        <div>
            <RichTextEditorUIComponent placeholder="Start typing your release notes..." />
            <RichTextEditorUIComponent enableRtl={true} locale="ar" />
        </div>
    );
}

export default App;
```

## Appearance

### Built-in themes

The editor ships with the Syncfusion themes (Tailwind 3, Fluent 2, Material 3, Bootstrap 5.3, ...). Install a theme package
and import its editor stylesheet `styles/richtexteditor-ui/index.css`:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

Some popups (for example the emoji picker) are appended to `document.body`. Import the theme in a global stylesheet
(e.g. `App.css` imported by `App.tsx`, or `index.css`) so those popups are styled too, not in a CSS module scoped to a component.

### Theme Studio

Use Syncfusion Theme Studio to change theme colors and download a custom theme that includes the Modern Rich Text Editor;
import its `richtexteditor-ui` stylesheet the same way.

### Custom CSS

Scope your overrides with `cssClass`:

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent } from '@syncfusion/ej2-react-richtexteditor-ui';
import './App.css'; // .e-article-editor { border-radius: 8px; }

function App() {
    return <RichTextEditorUIComponent cssClass="e-article-editor" />;
}

export default App;
```

### Tailwind CSS Preflight

Tailwind's Preflight resets list markers, heading sizes and other element styles the editor content relies on. If lists or
headings render unstyled inside the editor, exclude the editor content from Preflight or restore those styles inside the
editor (for example under your `cssClass`).

## Common use cases

| Need | How |
| --- | --- |
| Comment box, no toolbar | `toolbarSettings={{ enable: false }}` with default `basicExtension` |
| Fixed-height scrolling editor | `height={400}` (number = px) |
| Store HTML in a database | `valueFormat="html"`, read `args.value` in `change`, or `editorRef.current.getHtml()` on save |
| Store/round-trip Markdown | `extensions={[basicExtension, markdownExtension]}` + `valueFormat="markdown"` |
| Faster `change` notifications | Lower `saveInterval` (e.g. `1000`) |
| Submit inside an HTML `<form>` | `enableFormSupport={true}`; the hidden textarea takes its `name` from `htmlAttributes.name` |
| Show word/char count | Load `counterExtension` (or `standardExtension`); configure `counterSettings` |
| Arabic/Hebrew UI | `enableRtl={true}` and `locale="ar"` (with translations loaded) |

## Migrating from the classic RichTextEditorComponent

### Package and component

| Classic (`@syncfusion/ej2-react-richtexteditor`) | Modern (`@syncfusion/ej2-react-richtexteditor-ui`) |
| --- | --- |
| `RichTextEditorComponent` | `RichTextEditorUIComponent` |
| `<Inject services={[Toolbar, Link, Image, HtmlEditor, QuickToolbar, Table, ...]} />` | `extensions={[standardExtension]}` or individual handles |
| Theme path `styles/rich-text-editor/index.css` | `styles/richtexteditor-ui/index.css` |

```tsx
// After
import { RichTextEditorUIComponent, standardExtension } from '@syncfusion/ej2-react-richtexteditor-ui';
<RichTextEditorUIComponent extensions={[standardExtension]} />
```

Toolbar, quick toolbar and the editing surface are built in (no `Toolbar`, `QuickToolbar`, `HtmlEditor` modules).

### Module to extension

| Classic module (`Inject`) | Modern extension |
| --- | --- |
| `Toolbar`, `QuickToolbar`, `HtmlEditor` | Built in; nothing to load |
| `Link` | `linkExtension` (basic) |
| `Image` | `imageExtension` |
| `Video` / `Audio` | `videoExtension` / `audioExtension` |
| `Table` | `tableExtension` |
| `PasteCleanup` | `pasteCleanupExtension` |
| `Count` | `counterExtension` |
| `Resize` | `resizeExtension` |
| `EmojiPicker` | `emojiExtension` |
| `FormatPainter` | `formatPainterExtension` |
| `SlashMenu` | `slashCommandExtension` |
| `ImportExport` | `importExportExtension` |
| `MarkdownEditor` (editorMode `'Markdown'`) | `markdownExtension` + `valueFormat: 'markdown'` |
| `FileManager` | Not available |
| `Mention` component | `mentionExtension` + `mentionSettings` |

### Content loading

- `value` is interpreted using `valueFormat`, whose default is **`'json'`** (an `EditorDocument`). Classic editors stored HTML,
  so set `valueFormat="html"` when you pass HTML strings.
- Content placed as children of the component / inside the host element is **not** loaded. Use `value`.
- Content is stored as a structured document: HTML elements that no loaded extension supports are not kept.

```tsx
<RichTextEditorUIComponent valueFormat="html" value="<p>Sample content</p>" />
```

### Toolbar item names

| Classic | Modern |
| --- | --- |
| `StrikeThrough` | `Strikethrough` |
| `SuperScript` | `Superscript` |
| `SubScript` | `Subscript` |
| `CreateLink` | `Link` |
| `CreateTable` | `Table` |
| `Blockquote` | `Quote` |
| `Alignments` | `Alignment` |
| `OrderedList` | `NumberedList` |
| `UnorderedList` | `BulletList` |
| `InsertCode` | `CodeBlock` |
| `ExportPdf` | `ExportPDF` |

Unchanged names that still exist: `Undo`, `Redo`, `Bold`, `Italic`, `Underline`, `Formats`, `FontName`, `FontSize`,
`FontColor`, `BackgroundColor`, `LowerCase`, `UpperCase`, `NumberFormatList`, `BulletFormatList`, `Indent`, `Outdent`,
`Image`, `Video`, `Audio`, `HorizontalLine`, `ClearFormat`, `FormatPainter`, `EmojiPicker`, `SourceCode`, `FullScreen`,
`Print`, `ImportWord`, `ExportWord`, `InlineCode`. Each needs its extension loaded.

### Table quick toolbar items

| Classic | Modern |
| --- | --- |
| `TableRows` | `Row` |
| `TableColumns` | `Column` |
| `TableHeader` | Header Row / Header Column switches inside the `Row` / `Column` dropdowns (also `Header` and `ColumnHeader` items) |
| `BackgroundColor` | `CellBackgroundColor` |
| `Alignments` | `Align` |
| `TableCellVerticalAlign` | `VerticalAlign` |
| `TableRemove` | `Remove` |
| `TableEditProperties` | `TableProperties` |
| `TableCellProperties` | `CellProperties` |

Note: the UG lists only the dropdown switches for `TableHeader`; the source `TableQuickToolbarItem` type also has standalone
`'Header'` (toggles header row) and `'ColumnHeader'` (toggles header column) items. New: `'Styles'`, `'MergeCells'`.
Default table quick toolbar: `['Row', 'Column', '|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '|', 'Remove']`.

Link quick toolbar items are now `'Open'`, `'Copy'`, `'Edit'`, `'Remove'` (classic `'UnLink'` becomes `'Remove'`).

### Properties

| Classic | Modern |
| --- | --- |
| `insertImageSettings` | `imageSettings` |
| `insertImageSettings.saveUrl` | `imageSettings.uploadUrl` |
| `insertImageSettings.path` | `imageSettings.imageUrl` |
| `insertVideoSettings` / `insertAudioSettings` | `videoSettings` (`videoUrl`) / `audioSettings` (`audioUrl`) |
| `slashMenuSettings` | `slashCommandSettings` |
| `emojiPickerSettings` | `emojiSettings` |
| `enableTabKey` | `interactionSettings.enableTabKeyIndent` (default `true`) |
| `showCharCount`, `maxLength` | `counterExtension` + `counterSettings.characters` `{ enable, limit, autoTrim }` (also `counterSettings.words`) |
| `importWord`, `exportWord`, `exportPdf` | `importExportExtension` + `importExportSettings.importWord` / `.exportWord` / `.exportPDF` (also `.exportHTML`, `.exportMarkdown`) |
| `enableResize` | `resizeExtension` + `resizeSettings` |
| `readonly` | `readOnly` |
| `editorMode: 'Markdown'` | `markdownExtension` + `valueFormat: 'markdown'` |
| `keyConfig` | `keyBindings` (`EditorKeyBindingMap`, e.g. `{ link: 'ctrl+k' }`) |
| `floatingToolbarOffset` | `toolbarSettings.floatingOffset` |
| `toolbarSettings.type` `'Expand'` / `'MultiRow'` / `'Scrollable'` | `'Expanded'` / `'MultiRow'` / `'Scrollable'`, plus `'Auto'` (default) |
| `quickToolbarSettings.showOnRightClick` | Not available |
| `iframeSettings`, `inlineMode`, `fileManagerSettings` | Not available |
| `enterKey`, `shiftEnterKey` | Not available (use `beforeKeyAction` to intercept Enter) |

Unchanged: `value`, `placeholder`, `width`, `height`, `enabled`, `cssClass`, `htmlAttributes`, `locale`, `enableRtl`,
`enablePersistence`, `saveInterval`, `undoRedoSteps`, `undoRedoTimer`, `fontFamily`, `fontSize`, `fontColor`,
`backgroundColor`, `format`, `tableSettings`, `quickToolbarSettings`, `pasteCleanupSettings`, `codeBlockSettings`.

### Events

| Classic | Modern |
| --- | --- |
| `actionBegin` | `beforeCommandExecute` (`args.command`, `args.value`, `args.source`, `args.cancel`) |
| `actionComplete` | `commandExecuted` (`args.command`, `args.status`, `args.documentChanged`) |
| `change` | `change`, raised after `saveInterval` or on blur, args `value`, `action`, `affectedNodes` |
| `toolbarClick` | `toolbarSettings.itemClicked` |
| `updatedToolbarStatus` | `toolbarSettings.updatedToolbarStatus` |
| `slashMenuItemSelect` | `slashCommandSettings.itemSelect` |
| `imageSelected`, `imageUploading`, `imageUploadSuccess`, `imageUploadFailed`, `imageRemoving`, `beforeImageUpload` | `fileSelected`, `fileUploading`, `fileUploadSuccess`, `fileUploadFailed`, `fileRemoving`, `beforeFileUpload` (shared by image, video, audio) |
| `beforeImageDrop` | `beforeFileDrop` |
| `beforeDialogOpen` / `beforeDialogClose` | Same names (`dialogOpen` / `dialogClose` have no counterpart) |
| `beforeQuickToolbarOpen`, `quickToolbarOpen`, `quickToolbarClose` | Not available |
| `created`, `destroyed`, `focus`, `blur`, `beforePasteCleanup`, `afterPasteCleanup`, `resizeStart`, `resizing`, `resizeStop` | Same names |
| (new) | `selectionChanged`, `beforeKeyAction`, `wordImporting`, `documentExporting`, `beforeSidebarOpen`, `beforeSidebarClose`, `beforeAIPromptSend`, `aiResponseError`, `formatPainterStateChange`, `formatPainted` |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, BeforeCommandExecuteEventArgs, CommandExecutedEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'bold' && args.source === 'keyboard') {
        args.cancel = true;
    }
};

const commandExecuted = (args: CommandExecutedEventArgs) => {
    console.log(`${args.command}: ${args.status}`);
};

function App() {
    return <RichTextEditorUIComponent beforeCommandExecute={beforeCommandExecute} commandExecuted={commandExecuted} />;
}

export default App;
```

### Methods

| Classic | Modern |
| --- | --- |
| `executeCommand('bold')` | `commands().bold().apply()` |
| `executeCommand('insertHTML', html)` | `commands().insertContent().content(html).apply()` |
| `executeCommand('createLink', ...)` | `commands().link().url('https://...').text('Link').apply()` |
| `getHtml()`, `getText()` | Same |
| `focusIn()`, `focusOut()` | Same |
| `print()` | `ui.print()` (needs `printExtension`) |
| `showFullScreen()` | `ui.fullScreen?.enter()` (needs `fullScreenExtension`) |
| `showSourceCode()` | `ui.sourceCode?.show()` (needs `sourceCodeExtension`) |
| `getCharCount()` | `ui.counter?.getCharacterCount()` (needs `counterExtension`) |
| `closeDialog(type)` | `closeDialog(type)` |

### Features that work differently

- Each formatting tool, media type and tool is an extension: load the extension and add its toolbar item.
- Iframe mode, inline (toolbar-less floating) mode, the Markdown editor mode and the File Manager are not part of the modern
  editor. Use `valueFormat: 'markdown'` for Markdown content.

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Editor renders without styles | Theme not imported, or `App.css` not imported in `App.tsx` | Add the `@import` to `src/App.css` and `import './App.css';` |
| Vite cannot resolve the theme `index.css` | Wrong path or theme not installed | `npm install @syncfusion/ej2-tailwind3-theme`; path must end in `styles/richtexteditor-ui/index.css` |
| Editor does not render | `App.tsx` does not return `RichTextEditorUIComponent`, or `main.tsx` does not render `App` | Return `<RichTextEditorUIComponent />`; keep the default `main.tsx` |
| `npm run dev` fails with a Node version error | Node too old | Install Node.js 24.13.0+ |
| A toolbar item is missing; console says "toolbar item ... was ignored" | Its extension is not loaded | Add the extension (or `standardExtension`) to `extensions` |
| HTML `value` shows as raw text / nothing | `valueFormat` defaults to `'json'` | Set `valueFormat="html"` |
| Changing `extensions` state has no effect | `extensions` is read once at render | Decide the list up front, or remount the component with a new `key` |
| Popups (emoji picker) unstyled | Theme imported in a scoped stylesheet | Import the theme globally |
| Lists/headings unstyled with Tailwind | Tailwind Preflight resets | Restore the styles inside the editor's `cssClass` |
