# Editor Tools: Find and Replace, Print, Source Code, Word Count, Full Screen, Resize, Import and Export

Utility features of the React Modern Rich Text Editor. Each tool is a separate extension (all of them are inside `standardExtension`, none are in `basicExtension`) plus, usually, a toolbar item string. Loading an extension does not add its toolbar item: add the item to `toolbarSettings.items` yourself.

## Table of Contents
- [Quick Reference](#quick-reference)
- [Find and Replace](#find-and-replace)
- [Print](#print)
- [Source Code View](#source-code-view)
- [Word and Character Count](#word-and-character-count)
- [Full-Screen Mode](#full-screen-mode)
- [Resizable Editor](#resizable-editor)
- [Import and Export](#import-and-export)
- [Combined Example](#combined-example)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

---

## Quick Reference

| Tool | Extension | Toolbar item(s) | Settings | Programmatic API (`editorRef.current.ui...`) | Command names (for `beforeCommandExecute`) | Default shortcut (`keyBindings` key) |
| --- | --- | --- | --- | --- | --- | --- |
| Find and replace | `findReplaceExtension` | `FindReplace` | none | none | none (use `beforeDialogOpen`, `source: 'FindReplace'`) | Ctrl+F (`find`), Ctrl+H (`replace`) |
| Print | `printExtension` | `Print` | none | `ui.print()` | `print` | none |
| Source code view | `sourceCodeExtension` | `SourceCode` | follows `valueFormat` | `ui.sourceCode.show() / hide() / toggle()` | `showSourceCode`, `hideSourceCode` | Ctrl+Shift+H (`source-code`) |
| Word / character count | `counterExtension` | none (footer status) | `counterSettings` | `ui.counter.getCharacterCount() / getWordCount()` | none | none |
| Full screen | `fullScreenExtension` | `FullScreen` | `fullScreenMode` | `ui.fullScreen.enter() / exit() / toggle()` | `enterFullScreen`, `exitFullScreen` | Ctrl+Shift+F (`full-screen`), Esc exits |
| Resize | `resizeExtension` | none (resize handle) | `resizeSettings` | none | none | none |
| Import / export | `importExportExtension` | `Import`, `Export`, `ImportWord`, `ImportHTML`, `ImportMarkdown`, `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | `importExportSettings` | `ui.importExport.exportPdf() / exportWord() / exportHtml() / exportMarkdown()` | `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown` | none |

All imports come from `@syncfusion/ej2-react-richtexteditor-ui`. On macOS, `ctrl` in a binding maps to Cmd automatically.

Note: these tools are not methods of the command builder (`commands()`); there is no `commands().print()` or `commands().fullScreen()`. Use `editorRef.current.ui.*`. The command names above exist only as `args.command` values in `beforeCommandExecute` / `commandExecuted`.

`ui.sourceCode`, `ui.fullScreen`, `ui.importExport` and `ui.counter` are `undefined` when their extension is not loaded; use optional chaining. `ui.print()` instead throws an `Error` when `printExtension` is not loaded or the editor is not initialized.

---

## Find and Replace

Searches the content, highlights every match, and replaces one match or all matches.

- Extension: `findReplaceExtension`
- Toolbar item: `FindReplace`
- Open: toolbar button, Ctrl+F (find) or Ctrl+H (replace). A short single-line selection pre-fills the Find box.
- No settings object and no `ui.*` API.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, findReplaceExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, findReplaceExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'FindReplace'] };

function App() {
    return <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings} />;
}

export default App;
```

Keyboard inside the dialog:

| Action | Keys |
| --- | --- |
| Next match | Enter or Down Arrow |
| Previous match | Shift+Enter or Up Arrow |
| Close | Esc |
| Match case toggle | Alt+C |
| Whole word toggle | Alt+W |
| Find in selection toggle | Alt+L |

Behavior:
- The counter shows "1 of 5"; search wraps from the end back to the start.
- **Replace** replaces the active match and moves to the next; **Replace All** replaces every match as one undo step.
- In a read-only editor the dialog opens and search works, but Replace controls are disabled.

Change the shortcuts:

```tsx
import { RichTextEditorUIModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const keyBindings: RichTextEditorUIModel['keyBindings'] = { find: 'ctrl+shift+f', replace: 'ctrl+alt+h' };
```

Caution: `ctrl+shift+f` is the default `full-screen` key and `ctrl+shift+h` the default `source-code` key. If you load those extensions, reassign or clear the conflicting action too (a duplicate binding among the formatting actions throws `Duplicate editor key binding detected`).

Prevent opening / closing: `beforeDialogOpen` / `beforeDialogClose` with `args.source === 'FindReplace'`; set `args.cancel = true`.

---

## Print

- Extension: `printExtension`
- Toolbar item: `Print`
- API: `editorRef.current.ui.print()` (works in read-only and disabled editors; must be called from a user gesture because browsers only open print windows in response to user actions)
- Command: `print` (cancel in `beforeCommandExecute`)
- The editor cannot tell whether the user printed or cancelled in the browser dialog.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, printExtension, BeforeCommandExecuteEventArgs,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, printExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Print'] };

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    // Block printing an empty document.
    const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
        if (args.command === 'print' && editorRef.current!.getText().trim() === '') {
            args.cancel = true;
        }
    };

    return (
        <>
            <button onClick={() => editorRef.current?.ui.print()}>Print</button>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                toolbarSettings={toolbarSettings}
                beforeCommandExecute={beforeCommandExecute}
            />
        </>
    );
}

export default App;
```

---

## Source Code View

Replaces the editing area with the source of the content so users can inspect or edit it.

- Extension: `sourceCodeExtension`
- Toolbar item: `SourceCode`
- Shortcut: Ctrl+Shift+H (`source-code`), press again to return
- API: `editorRef.current.ui.sourceCode?.show()`, `.hide()`, `.toggle()`
- Commands: `showSourceCode`, `hideSourceCode` (value `{ source: string }`, the edited source)

Source format follows `valueFormat`:

| `valueFormat` | Source shown |
| --- | --- |
| `'json'` (default) | Formatted JSON of the document |
| `'html'` | Formatted HTML |
| `'markdown'` | Markdown (requires `markdownExtension`; without it, HTML is shown) |

Applying changes:
- When the view closes, the edited source is parsed and applied; undo reverts the whole edit in one step.
- Unsupported or unsafe content (`<script>`, `on*` attributes, `javascript:` links) is removed and the user sees a notice.
- Invalid source (for example a JSON syntax error) keeps the view open and shows the error with its location; content is unchanged.
- In a read-only editor the view opens read-only.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, sourceCodeExtension, ToolbarSettingsModel,
    BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, sourceCodeExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'SourceCode'] };

// Example: reject source edits that contain an <iframe>.
const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'hideSourceCode' && /<iframe/i.test(args.value.source)) {
        args.cancel = true;
    }
};

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    return (
        <>
            <button onClick={() => editorRef.current?.ui.sourceCode?.toggle()}>Toggle source</button>
            <RichTextEditorUIComponent
                ref={editorRef}
                valueFormat="html"
                extensions={extensions}
                toolbarSettings={toolbarSettings}
                beforeCommandExecute={beforeCommandExecute}
            />
        </>
    );
}

export default App;
```

---

## Word and Character Count

Shows a live word and character count at the bottom right of the editor.

- Extension: `counterExtension`
- No toolbar item
- API: `editorRef.current.ui.counter?.getCharacterCount()`, `.getWordCount()` (return `0` if unavailable)

### counterSettings (`CounterSettingsModel`)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `characters` | `CounterUnitSettings` | `{ enable: true, limit: -1, autoTrim: true }` | Character counter |
| `words` | `CounterUnitSettings` | `{ enable: true, limit: -1, autoTrim: true }` | Word counter |

`CounterUnitSettings`:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` | Shows this count in the footer |
| `limit` | `number` | `-1` | Maximum count; negative means no limit. When set, the footer shows `count / limit` |
| `autoTrim` | `boolean` | `true` | Trims content that exceeds the limit (the source documents it for programmatically set content) |

The count turns to a warning state above 85% of the limit and to an error state above 90%. When both units are disabled, the footer is hidden but the API still returns counts.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, counterExtension, CounterSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, counterExtension];
const counterSettings: CounterSettingsModel = {
    characters: { limit: 500, autoTrim: true },
    words: { limit: 100 }
};

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const submit = () => {
        const chars = editorRef.current?.ui.counter?.getCharacterCount() ?? 0;
        if (chars > 500) { alert('Too long'); return; }
        console.log(editorRef.current?.getHtml());
    };
    return (
        <>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} counterSettings={counterSettings} />
            <button onClick={submit}>Submit</button>
        </>
    );
}

export default App;
```

Show only the character count: `counterSettings={{ words: { enable: false } }}`.

---

## Full-Screen Mode

Expands the editor to fill the browser window. Content, selection and undo history are kept; the page behind does not scroll while active.

- Extension: `fullScreenExtension`
- Toolbar item: `FullScreen`
- Shortcut: Ctrl+Shift+F (`full-screen`) to enter, Esc to leave
- API: `editorRef.current.ui.fullScreen?.enter()`, `.exit()`, `.toggle()` (enter/exit do nothing if already in that state)
- Commands: `enterFullScreen`, `exitFullScreen`

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `fullScreenMode` | `'fullView' \| 'document'` (`FullScreenMode`) | `'fullView'` | `'fullView'`: content uses the full window width. `'document'`: content shown as a centered page. Can change while in full screen |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, fullScreenExtension, ToolbarSettingsModel,
    BeforeCommandExecuteEventArgs, RichTextEditorUIModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, fullScreenExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'FullScreen'] };
const keyBindings: RichTextEditorUIModel['keyBindings'] = { 'full-screen': 'ctrl+shift+g' };

// Do not allow full screen on narrow screens.
const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'enterFullScreen' && window.innerWidth < 600) {
        args.cancel = true;
    }
};

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    return (
        <>
            <button onClick={() => editorRef.current?.ui.fullScreen?.toggle()}>Expand</button>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                toolbarSettings={toolbarSettings}
                fullScreenMode="document"
                keyBindings={keyBindings}
                beforeCommandExecute={beforeCommandExecute}
            />
        </>
    );
}

export default App;
```

The full-screen shortcut does nothing while the editor is disabled or read-only.

---

## Resizable Editor

Shows a resize handle so users can drag the editor to a new size.

- Extension: `resizeExtension`
- No toolbar item

### resizeSettings (`ResizeSettingsModel`)

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `direction` | `'vertical' \| 'horizontal' \| 'both'` (`ResizeDirection`) | `'vertical'` | Axes the user can resize |
| `minWidth` | `number \| string` | `null` | Minimum width (px number or CSS length) |
| `maxWidth` | `number \| string` | `null` | Maximum width |
| `minHeight` | `number \| string` | `null` | Minimum height |
| `maxHeight` | `number \| string` | `null` | Maximum height |

### Resize events

| Event | Args type | Fields | Notes |
| --- | --- | --- | --- |
| `resizeStart` | `ResizeStartEventArgs` | `element`, `width`, `height`, `cancel` | Set `cancel = true` to stop the resize |
| `resizing` | `ResizingEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` | Fires continuously while dragging |
| `resizeStop` | `ResizeStopEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` | After the drag ends |

`width` / `height` are the current pixel size; `original*` the size when the resize began. The same events are also raised when the user resizes an image or video in the content; check `args.element` if you only care about the editor.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, resizeExtension, ResizeSettingsModel, ResizeStopEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, resizeExtension];
const resizeSettings: ResizeSettingsModel = {
    direction: 'both', minHeight: 200, maxHeight: 800, minWidth: 400, maxWidth: '100%'
};
const savedHeight: string | null = localStorage.getItem('editorHeight');

const resizeStop = (args: ResizeStopEventArgs) => {
    localStorage.setItem('editorHeight', String(args.height));
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            resizeSettings={resizeSettings}
            height={savedHeight ? Number(savedHeight) : 300}
            resizeStop={resizeStop}
        />
    );
}

export default App;
```

---

## Import and Export

- Extension: `importExportExtension`
- Toolbar items:

| Format | Import item | Export item | Server needed |
| --- | --- | --- | --- |
| Word | `ImportWord` | `ExportWord` | Yes (`serviceUrl`) |
| PDF | not supported | `ExportPDF` | Yes (`serviceUrl`) |
| HTML | `ImportHTML` (`.html`, `.htm`) | `ExportHTML` | No (browser) |
| Markdown | `ImportMarkdown` (`.md`, needs `markdownExtension`) | `ExportMarkdown` | No (browser) |
| All formats in one dropdown | `Import` | `Export` | |

Word import accepts `.doc, .docx, .rtf, .dot, .dotx, .docm, .dotm`.

Note: the UG says imported content is "loaded"; the source inserts imported HTML/Markdown/Word content at the current selection (through `insertContent`). To replace the whole document, select all first, or load the file yourself and assign `value`.

### importExportSettings (`ImportExportSettingsModel`)

| Sub-setting | Model | Properties (default) |
| --- | --- | --- |
| `importWord` | `ImportWordSettingsModel` | `serviceUrl` (`null`) |
| `exportWord` | `ExportWordSettingsModel` | `serviceUrl` (`null`), `fileName` (`'Sample.docx'`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `exportPDF` | `ExportPDFSettingsModel` | `serviceUrl` (`null`), `fileName` (`'Sample.pdf'`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `exportHTML` | `ExportHTMLSettingsModel` | `fileName` (`'Sample.html'`), `stylesheets` (`null`), `inlineCss` (`null`) |
| `exportMarkdown` | `ExportMarkdownSettingsModel` | `fileName` (`'Sample.md'`) |

- `stylesheets`: CSS sources (CSS text, a local path or a CDN URL) written into the `style` attribute of each exported element, in order; later entries override earlier ones. `null` uses the built-in content styles.
- `inlineCss`: CSS text applied after all `stylesheets`.
- The file extension is appended to `fileName` if missing.
- Without a `serviceUrl`, Word import / Word and PDF export show a "not configured" message.

### Service contract (Word/PDF)

- Word import: the file is uploaded (multipart, ej2 Uploader) to `importWord.serviceUrl`. The response may be JSON `{ "html": "..." }` or `{ "content": "..." }`, or a raw HTML string.
- Word/PDF export: a `POST` with `Content-Type: application/json` and body `{ html: string, formData?: object[] }` to the `serviceUrl`; the returned file is downloaded as `fileName`.

### Events

| Event | Args | Use |
| --- | --- | --- |
| `wordImporting` | `FileUploadingEventArgs` (ej2 Uploader uploading args: `fileData`, `customFormData`, `currentRequest` (XMLHttpRequest), `cancel`) | Add auth headers to the Word upload, or set `cancel = true` |
| `documentExporting` | `ExportingEventArgs`: `name`, `exportType` (`'Word' \| 'PDF'`), `currentRequest?: { [key: string]: string }[]`, `customFormData?: { [key: string]: Object }[]` | Add request headers (`currentRequest`) and extra body data (`customFormData`) for Word/PDF export |
| `beforeCommandExecute` | `command` is one of `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown` | Cancel, or change `args.value.html` / `args.value.markdown` / `args.value.fileName` for exports |

`args.value` per command: `importWord` `{ file?: File }`; `importHtml` `{ file?: File; html?: string }`; `importMarkdown` `{ file?: File; markdown?: string }`; `exportWord` / `exportPdf` / `exportHtml` `{ html: string; fileName: string }`; `exportMarkdown` `{ markdown: string; fileName: string }`.

### Programmatic export

```tsx
editorRef.current?.ui.importExport?.exportPdf();
editorRef.current?.ui.importExport?.exportWord();
editorRef.current?.ui.importExport?.exportHtml();
editorRef.current?.ui.importExport?.exportMarkdown();
```

There is no programmatic import method on `ui.importExport`; imports are user-initiated through the toolbar items (they open a file picker). To import from code, read the file yourself and assign `value` or call `commands().insertContent().content(html).apply()`.

### Full example with authentication

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, importExportExtension, markdownExtension,
    ImportExportSettingsModel, ToolbarSettingsModel, ExportingEventArgs, FileUploadingEventArgs,
    BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, importExportExtension, markdownExtension];
const importExportSettings: ImportExportSettingsModel = {
    importWord: { serviceUrl: 'https://example.com/api/document/import' },
    exportWord: { serviceUrl: 'https://example.com/api/document/exportword', fileName: 'Report.docx' },
    exportPDF: { serviceUrl: 'https://example.com/api/document/exportpdf', fileName: 'Report.pdf' },
    exportHTML: { fileName: 'Article', inlineCss: 'body { font-family: Georgia; }' }
};
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Import', 'Export'] };

const getToken = (): string => sessionStorage.getItem('token') || '';

const wordImporting = (args: FileUploadingEventArgs) => {
    args.currentRequest.setRequestHeader('Authorization', 'Bearer ' + getToken());
};

const documentExporting = (args: ExportingEventArgs) => {
    args.currentRequest = [{ Authorization: 'Bearer ' + getToken() }];
    args.customFormData = [{ userId: 'u1' }];
};

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'exportHtml') {
        args.value.fileName = 'Article-' + new Date().toISOString().slice(0, 10) + '.html';
    }
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            importExportSettings={importExportSettings}
            toolbarSettings={toolbarSettings}
            wordImporting={wordImporting}
            documentExporting={documentExporting}
            beforeCommandExecute={beforeCommandExecute}
        />
    );
}

export default App;
```

---

## Combined Example

A "document editor" setup with all tools, using `standardExtension` (which contains every extension in this file):

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel, CounterSettingsModel,
    ResizeSettingsModel, ImportExportSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'Formats', 'BulletFormatList',
        'NumberFormatList', '|', 'FindReplace', 'SourceCode', 'Print', 'Import', 'Export', '|', 'FullScreen']
};
const counterSettings: CounterSettingsModel = { characters: { limit: 20000 } };
const resizeSettings: ResizeSettingsModel = { direction: 'vertical', minHeight: 300, maxHeight: 1200 };
const importExportSettings: ImportExportSettingsModel = {
    exportPDF: { serviceUrl: '/api/document/exportpdf' },
    exportWord: { serviceUrl: '/api/document/exportword' },
    importWord: { serviceUrl: '/api/document/import' }
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            toolbarSettings={toolbarSettings}
            counterSettings={counterSettings}
            resizeSettings={resizeSettings}
            importExportSettings={importExportSettings}
            fullScreenMode="document"
            height={500}
        />
    );
}

export default App;
```

---

## Common Use Cases

- **Distraction-free writing**: `fullScreenExtension` + `fullScreenMode="document"` + a "Focus mode" button calling `ui.fullScreen?.enter()`.
- **Tweet / SMS length limit**: `counterExtension` with `counterSettings={{ characters: { limit: 280 }, words: { enable: false } }}`; check `ui.counter?.getCharacterCount()` before submit.
- **Developer power users edit raw HTML**: `sourceCodeExtension` + `valueFormat="html"` + `SourceCode` item; validate edits in `beforeCommandExecute` for `hideSourceCode`.
- **Export to PDF with server auth**: `exportPDF.serviceUrl` + `documentExporting` setting `args.currentRequest = [{ Authorization: ... }]`.
- **Branded HTML export**: `exportHTML.stylesheets` / `inlineCss`, and rename via `beforeCommandExecute` (`exportHtml`).
- **Print only non-empty documents**: cancel `print` in `beforeCommandExecute` when `getText().trim() === ''`.
- **Remember editor height**: `resizeExtension` + save `args.height` in `resizeStop`, restore via `height`.
- **Keep Ctrl+F for the browser's own find**: clear it with `keyBindings={{ find: '' }}` (see editor-configuration reference).

---

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Toolbar item does not appear; console warns `toolbar item "X" was ignored because the "..." extension is not loaded` | Load the matching extension (or `standardExtension`) |
| Extension loaded but no button | Extensions do not add toolbar items; add the item string to `toolbarSettings.items` |
| `ui.fullScreen` / `ui.sourceCode` / `ui.counter` / `ui.importExport` is `undefined` | Extension not loaded |
| `ui.print()` throws | `printExtension` not loaded, or editor not yet rendered |
| Word import / Word / PDF export shows "not configured" | Set the `serviceUrl` in `importExportSettings` |
| `ImportMarkdown` / `ExportMarkdown` does nothing useful | Load `markdownExtension` |
| Imported file is inserted in the middle of existing text | Imports insert at the current selection; select all or assign `value` to replace |
| Ctrl+Shift+F opens find instead of full screen (or vice versa) | Conflicting custom `keyBindings`; give each action a unique key |
| `resizeStop` fires when resizing an image | Same events are used for media resize; filter by `args.element` |
| Changing `keyBindings` at runtime is unreliable | There is no runtime handler for `keyBindings`; most shortcuts are registered when the editor renders. Set them up front (remount with a React `key` to change) |
