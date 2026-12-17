# Methods and Commands

How to control the React Modern Rich Text Editor from code: the React ref pattern, every public method of `RichTextEditorUI`, the complete `commands()` builder API (every chain method, its setters, payload and the extension it needs), the `editor.ui` feature APIs, selection, dialogs and toolbar updates.

> There is no `executeCommand()`, `getContent()`, `getSelection()`, `showDialog()`, `insertImage()` or `Inject` in this component. Run commands with `editorRef.current.commands().<cmd>()...apply()`.

## Table of Contents
- [React ref pattern](#react-ref-pattern)
- [Method reference](#method-reference)
- [commands(): the command builder](#commands-the-command-builder)
- [Builder reference by feature](#builder-reference-by-feature)
- [Builder method to reported command name](#builder-method-to-reported-command-name)
- [What has no commands() builder](#what-has-no-commands-builder)
- [editor.ui feature APIs](#editorui-feature-apis)
- [Content: getHtml, getDocument, getText, getMarkdown, save, reset, value](#content-gethtml-getdocument-gettext-getmarkdown-save-reset-value)
- [Focus and selection: focusIn, focusOut, selectRange](#focus-and-selection-focusin-focusout-selectrange)
- [Dialogs: closeDialog and DialogType](#dialogs-closedialog-and-dialogtype)
- [Toolbar: updateToolbarItems](#toolbar-updatetoolbaritems)
- [AI: executeAIPrompt](#ai-executeaiprompt)
- [destroy and inherited methods](#destroy-and-inherited-methods)
- [Common recipes](#common-recipes)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

---

## React ref pattern

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, standardExtension } from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const makeBold = (): void => {
        // apply() returns Promise<CommandExecutedEventArgs> and never rejects
        editorRef.current?.commands().bold().apply();
    };

    return (
        <>
            <button onMouseDown={(e) => e.preventDefault()} onClick={makeBold}>Bold</button>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} />
        </>
    );
}

export default App;
```

- `editorRef.current` is the component instance; all methods below are called on it. It is `null` before mount and after unmount, so use `?.` or check it.
- Call methods after the editor is created (event handlers, effects that run after mount, or the `created` event).
- `onMouseDown={(e) => e.preventDefault()}` on external buttons keeps the editor selection, so the command applies to the selected text.

---

## Method reference

Public methods and members of `RichTextEditorUI` (members tagged `@private` / `@hidden` in source are omitted).

| Member | Signature | Description |
|---|---|---|
| `commands()` | `commands(): CommandExecutor` | Returns a new chainable command builder. See below |
| `ui` | `ui: EditorUi` | Feature APIs: `print()`, `sourceCode`, `fullScreen`, `importExport`, `trackChanges`, `versionHistory`, `comment`, `counter` |
| `getHtml()` | `(): string` | Content as HTML (`''` if not mounted) |
| `getDocument()` | `(): EditorDocument \| null` | Content as an `EditorDocument` JSON object |
| `getText()` | `(): string` | Plain text |
| `getMarkdown()` | `(): string` | Markdown. Requires `markdownExtension` (otherwise `''`) |
| `save()` | `(): void` | Writes the current content into `value` (in `valueFormat`) without raising `change` |
| `reset()` | `(): void` | Restores the initial `value` (empty document when no initial value) |
| `focusIn()` | `(): void` | Focuses the editable element and raises `focus` (`source: 'Method'`) |
| `focusOut()` | `(): void` | Blurs the editable element, flushes a pending `change`, raises `blur` |
| `selectRange(range)` | `(range: Range): void` | Selects a DOM `Range` inside the editable element |
| `closeDialog(type)` | `(type: DialogType): void` | Closes the Insert Link / Image / Audio / Video / Table dialog |
| `updateToolbarItems(updates)` | `(updates: ToolbarItemUpdate[]): void` | Add, remove, show, hide, enable, disable toolbar items without re-rendering |
| `executeAIPrompt(prompt, context?)` | `(prompt: string, context?: AIPromptContextType): void` | Opens the AI Chat sidebar and sends a prompt. Requires `aiAssistExtension` |
| `destroy()` | `(): void` | Destroys the editor (React does this on unmount) |
| `value` | property | Read the last saved value or assign a new one to replace the document |

Inherited Syncfusion `Component` members such as `dataBind()`, `refresh()`, `setProperties()`, `addEventListener()` / `removeEventListener()` and `appendTo()` are also available; in React, prefer props.

Not public: `uploadFile()`, `getCssClass()`, `getToolbarElement()`, `getLoadedExtensionNames()`, `triggerUpdatedToolbarStatus()`, `openImageDialog` and the `*Module` fields are `@private` / `@hidden`. Do not use them.

---

## commands(): the command builder

```ts
editorRef.current!.commands().<command>()[.<setter>(...)...].apply(): Promise<CommandExecutedEventArgs>
```

- Every call to `commands()` returns a fresh `CommandExecutor`; every chain ends with `.apply()`.
- `apply()` raises `beforeCommandExecute` / `commandExecuted` with `source: 'api'` and `isInteracted: false`, and resolves with `{ command, status, documentChanged, reason?, ... }`. It never rejects: check `status` (`'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'`).
- The command applies to the current selection. If focus moved to another element, restore the selection first (keep it with `preventDefault` on mousedown, or use `selectRange()`).
- The extension that provides the command must be loaded; otherwise nothing happens (`status` is not `'success'`). A preset does not change the toolbar, but it does make the commands available.

```tsx
const result = await editorRef.current!.commands().heading2().apply();
if (result.status !== 'success') {
    console.warn('heading2 did not apply:', result.status, result.reason);
}
```

---

## Builder reference by feature

Extension column: the extension handle that must be in `extensions`. (B) = included in `basicExtension` (the default when `extensions` is empty), (S) = included in `standardExtension`, core = always available.

### Text marks (toggles)

| Chain | Extension | Payload |
|---|---|---|
| `bold().apply()` | `boldExtension` (B) | none |
| `italic().apply()` | `italicExtension` (B) | none |
| `underline().apply()` | `underlineExtension` (B) | none |
| `strikethrough().apply()` | `strikeThroughExtension` (B) | none |
| `inlineCode().apply()` | `inlineCodeExtension` (B) | none |
| `subscript().apply()` | `subscriptExtension` (S) | none |
| `superscript().apply()` | `superscriptExtension` (S) | none |
| `uppercase().apply()` | `toUpperCaseExtension` (S) | none |
| `lowercase().apply()` | `toLowerCaseExtension` (S) | none |

### History

| Chain | Extension | Payload |
|---|---|---|
| `undo().apply()` | core | none |
| `redo().apply()` | core | none |

### Fonts, colors, line height

| Chain | Setter | Extension | Payload sent |
|---|---|---|---|
| `fontName().family('Arial').apply()` | `family(fontName: string)`; `''` clears | `fontFamilyExtension` (S) | `{ family }` |
| `fontSize().size('18px').apply()` | `size(sizeValue: string)`; `''` clears | `fontSizeExtension` (S) | `{ size }` |
| `fontColor().color('#1D4ED8').apply()` | `color(colorValue: string)` | `fontColorExtension` (S) | `{ color }` |
| `backgroundColor().color('#FFF7C7').apply()` | `color(colorValue: string)` | `backgroundColorExtension` (S) | `{ color }` |
| `lineHeight().lineHeight('1.5').apply()` | `lineHeight(value: string)`; unitless, `'Default'` clears | `lineHeightExtension` (S) | `{ lineHeight }` |

### Blocks

| Chain | Setter | Extension |
|---|---|---|
| `paragraph().apply()` | - | `formatsExtension` (B) |
| `heading1()` ... `heading4()` `.apply()` | - | `formatsExtension` (B) |
| `blockQuote().apply()` | - | `quoteExtension` (B) |
| `horizontalRule().apply()` | - | `horizontalRuleExtension` (B) |
| `codeBlock().language('typescript').apply()` | `language(lang: string)`; `''` = plain code block | `codeBlockExtension` (S) |
| `callout().callout('warning').apply()` | `callout(variant: 'info' \| 'warning' \| 'error' \| 'success' \| 'note')`; default `'info'` | `calloutExtension` (S) |
| `collapsible().triggerType('heading').level(2).apply()` | `triggerType('paragraph' \| 'heading')` (default `'paragraph'`), `level(1 \| 2 \| 3 \| 4)` | `collapsibleExtension` (S) |
| `setTextAlign().align('center').apply()` | `align('left' \| 'center' \| 'right' \| 'justify')`; default `'left'` | `alignmentExtension` (S) |
| `indent().apply()` / `outdent().apply()` | - | `indentOutdentExtension` (S) |

### Lists

| Chain | Setter | Extension |
|---|---|---|
| `numberedList().apply()` | `options({ listType?, keepMarks? })` | `listExtension` (B) |
| `bulletList().apply()` | `options({ listType?, keepMarks? })` | `listExtension` (B) |
| `setListStyle().listType('lower-roman').apply()` | `listType(styleType: string)` | `listExtension` (B) |
| `toggleTaskList().apply()` | - | `checklistExtension` (S) |

`listType` values (`ListStyleType`): numbered `'none' | 'decimal' | 'lower-alpha' | 'lower-greek' | 'upper-roman' | 'lower-roman' | 'upper-alpha'`; bullet `'none' | 'disc' | 'circle' | 'square'`; plus `'task'`.

```ts
editor.commands().numberedList().options({ listType: 'upper-alpha' }).apply();
editor.commands().bulletList().options({ listType: 'square', keepMarks: true }).apply();
```

### Formatting tools

| Chain | Setter / argument | Extension |
|---|---|---|
| `clearFormat().apply()` | - (reads `clearFormatSettings`) | `clearFormatExtension` (S) |
| `copyFormat(mode?).apply()` | argument `'once' \| 'sticky' \| 'none'`, default `'once'` | `formatPainterExtension` (S) |
| `pasteFormat().apply()` | - | `formatPainterExtension` (S) |
| `stopFormatPainter().apply()` | - (keeps the copied format) | `formatPainterExtension` (S) |
| `clearCopiedFormat().apply()` | - (discards the copied format) | `formatPainterExtension` (S) |

### Link

`link()` returns a `LinkCommandBuilder`. Default operation is `'insert'`.

| Setter | Signature | Notes |
|---|---|---|
| `url` | `url(urlValue: string)` | Sets both `href` and `url` |
| `href` | `href(hrefValue: string)` | |
| `text` | `text(textValue: string)` | Visible text |
| `displayText` | `displayText(displayValue: string)` | Alias-like field for display text |
| `title` | `title(titleValue: string \| null)` | Tooltip |
| `target` | `target('_blank' \| '_self' \| string \| null)` | |
| `operation` | `operation('insert' \| 'edit' \| 'remove' \| 'open' \| 'copy')` | `'edit'` updates the link at the selection, `'remove'` unlinks |

Extension: `linkExtension` (B). There is no `rel()` setter (the payload type has `rel`, the builder does not set it).

```ts
editor.commands().link().url('https://example.com').text('Example').target('_blank').apply();
editor.commands().link().operation('edit').url('https://example.org').apply();
editor.commands().link().operation('remove').apply();
```

### Table

`table()` returns a `TableCommandBuilder`. Call exactly one configuring method, then `apply()` (the last one wins). Extension: `tableExtension` (S).

| Method | Payload / command | Notes |
|---|---|---|
| `insertTable(payload)` | `insertTable` `{ rows: number, columns: number, withHeaderRow?: boolean }` | Inserts at the selection |
| `insertRowBefore()` / `insertRowAfter()` | `insertRowBefore` / `insertRowAfter` | Selection must be in a table |
| `deleteRow()` | `deleteRow` | |
| `insertColumnLeft()` / `insertColumnRight()` | `insertColumnBefore` / `insertColumnAfter` | |
| `deleteColumn()` | `deleteColumn` | |
| `toggleHeaderRow()` / `toggleHeaderColumn()` | same names | |
| `cellBackground(color: string)` | `tableCellBackground` `{ color }` | Selected cells |
| `verticalAlign('top' \| 'middle' \| 'bottom')` | `setTableCellVerticalAlign` | Selected cells |
| `horizontalAlign('left' \| 'center' \| 'right' \| 'justify')` | `setTableCellHorizontalAlign` | Selected cells |
| `remove()` | `deleteTable` | Deletes the table at the selection |

```ts
editor.commands().table().insertTable({ rows: 3, columns: 4, withHeaderRow: true }).apply();
editor.commands().table().insertRowAfter().apply();
editor.commands().table().cellBackground('#F1F5F9').apply();
```

Not available as builder methods: merge/split cells, table styles (dashed borders, alternate rows), table/cell properties dialogs. They exist as commands (`mergeCells`, `splitCell`, `toggleTableStyle`, `tableCellProperties`, `setTableProperties`) raised by the table quick toolbar only.

### Image

`image()` returns an `ImageCommandBuilder`. Extension: `imageExtension` (S). Default command if nothing is configured is `imageInsert` with no payload, so always configure.

| Method | Command / payload |
|---|---|
| `insertImage(payload: ImageInsertCommand)` | `imageInsert` `{ src: string, alt?, title?, width?: number, height?: number, display?: 'inline' \| 'block', attributes?: Record<string, string> }` |
| `updateImage(payload: ImageUpdateCommand)` | `imageUpdate` `{ target?: { src?, id? }, src?, alt?, title?, width?: number \| null, height?: number \| null, display?, attributes? }` (`null` clears a dimension) |
| `altText(alt: string)` | `altText` |
| `caption()` | `caption` (toggle) |
| `align('left' \| 'center' \| 'right' \| 'none')` | `alignImage` |
| `display('block' \| 'inline')` | `displayImage` |
| `wrapText('left' \| 'right' \| 'none')` | `wrapTextImage` |
| `dimension(width?: number \| null, height?: number \| null)` | `dimensionImage` |
| `replace(src: string)` | `replaceImage` |
| `remove()` | `removeImage` |

Selection-based methods (all except `insertImage`, and `updateImage` with `target`) act on the selected image.

```ts
editor.commands().image().insertImage({ src: 'https://cdn.example.com/logo.png', alt: 'Logo', width: 200, display: 'block' }).apply();
editor.commands().image().updateImage({ target: { src: 'https://cdn.example.com/logo.png' }, alt: 'Company logo' }).apply();
```

### Video

`video()` returns a `VideoCommandBuilder`. Extension: `videoExtension` (S). Note: the builder class and its methods are tagged `@hidden` in source (the `video()` entry on `commands()` is public and listed in the UG); treat the API as less stable than image.

| Method | Command / payload |
|---|---|
| `insertVideo(payload)` | `videoInsert` `{ src, sourceType?, title?, display?: 'inline' \| 'block', width?, height?, controls?, autoplay?, loop?, muted? }` |
| `updateVideo(payload)` | `videoUpdate` `{ src?, title? }` |
| `caption()`, `align(...)`, `display(...)`, `wrapText(...)`, `dimension(w?, h?)`, `replace(src)`, `remove()` | `captionVideo`, `alignVideo`, `displayVideo`, `wrapTextVideo`, `dimensionVideo`, `replaceVideo`, `removeVideo` |
| `playback(options)` | `playbackVideo` `{ controls?, autoplay?, loop?, muted?, start?: number \| null }` (one history step) |

### Audio

`audio()` returns an `AudioCommandBuilder` (also `@hidden` in source). Extension: `audioExtension` (S).

| Method | Command / payload |
|---|---|
| `insertAudio(payload)` | `audioInsert` `{ src, title?, display?: 'block' \| 'inline', autoplay?, loop?, muted? }` |
| `updateAudio(payload)` | `audioUpdate` `{ src?, title? }` |
| `caption()`, `align(...)`, `display(...)`, `wrapText(...)`, `replace(src)`, `remove()` | `captionAudio`, `alignAudio`, `displayAudio`, `wrapTextAudio`, `replaceAudio`, `removeAudio` |
| `playback(options)` | `playbackAudio` `{ autoplay?, loop?, muted?, preload?: 'none' \| 'metadata' \| 'auto', start?: number \| null }` |

There is no `dimension()` for audio.

### Insert content

| Chain | Setter | Extension |
|---|---|---|
| `insertContent().content(html).apply()` | `content(content: string \| object)`: an HTML string or a JSON node/document object | core |

Inserts at the selection (replacing selected content). The HTML is parsed with the editor schema and `allowedCssProperties`; markup the loaded extensions cannot represent is dropped.

```ts
editor.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
```

---

## Builder method to reported command name

`args.command` in `beforeCommandExecute` / `commandExecuted` (and `result.command`):

| Builder | Reported command |
|---|---|
| `fontSize().size()` | `setFontSize` |
| `fontName().family()` | `setFontFamily` |
| `lineHeight().lineHeight()` | `setLineHeight` |
| `toggleTaskList()` | `checklist` |
| `setTextAlign()`, `setListStyle()` | same name |
| `table().insertTable()` / `insertColumnLeft()` / `insertColumnRight()` / `remove()` / `cellBackground()` / `verticalAlign()` / `horizontalAlign()` | `insertTable` / `insertColumnBefore` / `insertColumnAfter` / `deleteTable` / `tableCellBackground` / `setTableCellVerticalAlign` / `setTableCellHorizontalAlign` |
| `image().insertImage()` / `updateImage()` / `align()` / `display()` / `wrapText()` / `dimension()` / `replace()` / `remove()` | `imageInsert` / `imageUpdate` / `alignImage` / `displayImage` / `wrapTextImage` / `dimensionImage` / `replaceImage` / `removeImage` |
| `video().insertVideo()` ... `remove()` | `videoInsert`, `videoUpdate`, `captionVideo`, `alignVideo`, `displayVideo`, `wrapTextVideo`, `dimensionVideo`, `replaceVideo`, `playbackVideo`, `removeVideo` |
| `audio().insertAudio()` ... `remove()` | `audioInsert`, `audioUpdate`, `captionAudio`, `alignAudio`, `displayAudio`, `wrapTextAudio`, `replaceAudio`, `playbackAudio`, `removeAudio` |
| everything else | same name as the builder method |

---

## What has no commands() builder

| Need | Use instead |
|---|---|
| Print | `editorRef.current.ui.print()` (`printExtension`) |
| Source code view | `ui.sourceCode.show() / hide() / toggle()` (`sourceCodeExtension`) |
| Full screen | `ui.fullScreen.enter() / exit() / toggle()` (`fullScreenExtension`) |
| Export | `ui.importExport.exportPdf() / exportWord() / exportHtml() / exportMarkdown()` (`importExportExtension`) |
| Import Word / HTML / Markdown | Toolbar items `ImportWord`, `ImportHTML`, `ImportMarkdown` (no public method); or set `value` yourself |
| Comments | `ui.comment.*` (`commentsExtension`) |
| Track changes | `ui.trackChanges.*` (`trackChangesExtension`) |
| Version history | `ui.versionHistory.*` (`versionHistoryExtension`) |
| Word / character count | `ui.counter.getWordCount() / getCharacterCount()` (`counterExtension`) |
| AI prompt | `executeAIPrompt()` (`aiAssistExtension`) |
| Open the Insert Link / Image / Table dialog | No public method; the toolbar item or its keyboard binding opens it |
| Find and replace, emoji picker, mention | UI only (toolbar items / typing); no builder |
| Merge / split cells, table styles | Table quick toolbar only |

---

## editor.ui feature APIs

Each getter returns `undefined` when its extension is not loaded, so use optional chaining.

| API | Members | Extension |
|---|---|---|
| `ui.print()` | Prints the content. Throws `Error` if the editor is not initialized or `printExtension` is not loaded | `printExtension` (S) |
| `ui.sourceCode` | `show()`, `hide()`, `toggle()` | `sourceCodeExtension` (S) |
| `ui.fullScreen` | `enter()`, `exit()`, `toggle()` | `fullScreenExtension` (S) |
| `ui.importExport` | `exportPdf()`, `exportWord()` (post to `importExportSettings.exportPDF/exportWord.serviceUrl`, download the result), `exportHtml()`, `exportMarkdown()` (local download) | `importExportExtension` (S) |
| `ui.counter` | `getCharacterCount(): number`, `getWordCount(): number` | `counterExtension` (S) |
| `ui.comment` | `getThreads(status?)`, `addThread(content)`, `reply(threadId, content)`, `editMessage(threadId, messageId, content)`, `deleteMessage(threadId, messageId)`, `resolve(threadId)`, `reopen(threadId)`, `selectThread(threadId, setSelection = true)`, `unselectThread()`; `content` is `{ format: 'text' \| 'html', value: string }` | `commentsExtension` |
| `ui.trackChanges` | `enableTrackChanges()`, `disableTrackChanges()`, `getTrackedChanges(filter?)`, `acceptTrackedChanges(ids)`, `rejectTrackedChanges(ids)`, `acceptAllTrackedChanges()`, `rejectAllTrackedChanges()`, `acceptSelectedTrackedChanges()`, `rejectSelectedTrackedChanges()`, `showChangesPanel()`, `hideChangesPanel()` | `trackChangesExtension` |
| `ui.versionHistory` | `showPanel()`, `hidePanel()`, `togglePanel()`, `createVersion({ name? })`, `getVersions(query?)`, `viewVersion(id)`, `closeVersionView()`, `getVersionHtml(id)`, `restoreVersion(id)`, `renameVersion(id, name)`, `setVersionPinned(id, pinned)`, `deleteVersions(ids)`, `pruneVersions()`, `exportVersion(id)`, `importVersion(data)`, `refresh()` (most return promises) | `versionHistoryExtension` |

`commentsExtension`, `trackChangesExtension`, `versionHistoryExtension` and `collaborationExtension` are not in any preset; add them explicitly. Details: [collaboration.md](collaboration.md).

```tsx
<button onClick={() => editorRef.current?.ui.fullScreen?.toggle()}>Full screen</button>
<button onClick={() => editorRef.current?.ui.importExport?.exportPdf()}>PDF</button>
<span>{editorRef.current?.ui.counter?.getWordCount() ?? 0} words</span>
```

---

## Content: getHtml, getDocument, getText, getMarkdown, save, reset, value

| Member | Returns | Notes |
|---|---|---|
| `getHtml()` | `string` | Always current, regardless of `valueFormat` |
| `getDocument()` | `EditorDocument \| null` | JSON document |
| `getText()` | `string` | Plain text (for empty checks, previews) |
| `getMarkdown()` | `string` | Needs `markdownExtension` (S) |
| `value` | `string \| EditorDocument` | Updated when `change` fires or after `save()`; may lag behind typing |
| `save()` | `void` | Syncs `value` now, no `change` event |
| `reset()` | `void` | Restores the initial value (also used by form reset when `enableFormSupport` is on) |

Set content programmatically: assign `value` in the configured `valueFormat` (replaces the whole document), or keep it in React state and pass it as a prop.

```tsx
editorRef.current!.value = '<p>Loaded from server</p>';   // valueFormat="html"
```

See [editor-value.md](editor-value.md) for formats and the `change` event.

---

## Focus and selection: focusIn, focusOut, selectRange

```tsx
// Select the first paragraph and make it bold.
const editor = editorRef.current!;
const paragraph = editor.element.querySelector('p');
if (paragraph) {
    const range = document.createRange();
    range.selectNodeContents(paragraph);
    editor.selectRange(range);
    editor.commands().bold().apply();
}
```

- `selectRange(range: Range)` maps a DOM range inside the editable area to an editor selection. Ranges outside the editor are ignored.
- `focusIn()` focuses the editor and raises `focus` with `source: 'Method'`; `focusOut()` blurs it, flushes a pending `change`, and raises `blur`.
- To read the selection, use the `selectionChanged` event (`from`, `to`, `text`, `empty`); there is no `getSelection()` method.

---

## Dialogs: closeDialog and DialogType

```tsx
import { DialogType } from '@syncfusion/ej2-react-richtexteditor-ui';

editorRef.current!.closeDialog(DialogType.InsertImage);
```

`DialogType` enum values: `InsertLink`, `InsertImage`, `InsertAudio`, `InsertVideo`, `InsertTable` (string values equal the names). There is no public method to open these dialogs. Prevent opening with `beforeDialogOpen` (`args.source`), see [events.md](events.md).

---

## Toolbar: updateToolbarItems

`updateToolbarItems(updates: ToolbarItemUpdate[])` changes the toolbar without re-rendering the editor.

| `action` | Fields | Effect |
|---|---|---|
| `'add'` | `index: number`, `item: ToolbarItem` | Inserts a built-in name or custom item at `index` |
| `'remove'` | `index: number`, `itemId: string` | Removes the item |
| `'show'` / `'hide'` | `itemId: string` | Shows / hides |
| `'enable'` / `'disable'` | `itemId: string` | Enables / disables |

`itemId` is the built-in item name (for example `'Bold'`) or the `id` / `actionId` of a custom item. An added item still needs its extension loaded.

```tsx
editorRef.current!.updateToolbarItems([
    { action: 'add', index: 0, item: 'Table' },
    { action: 'disable', itemId: 'Bold' },
    { action: 'hide', itemId: 'Italic' }
]);
```

See [toolbar.md](toolbar.md).

---

## AI: executeAIPrompt

```ts
editorRef.current!.executeAIPrompt('Summarize this document in three bullet points', 'Document');
```

`context`: `'Auto'` (default: selection when text is selected, otherwise the document), `'Selection'`, `'Document'`, `'None'`. Raises `beforeAIPromptSend`. No effect without `aiAssistExtension` and `aiAssistSettings.provider`. See [ai-assist.md](ai-assist.md).

---

## destroy and inherited methods

- `destroy()` removes the editor and releases listeners; `destroyed` fires afterwards. React calls it on unmount, so you normally never call it.
- After `destroy()`, `reset()` and other calls return without effect; `ui.print()` throws.

---

## Common recipes

### Insert content at the cursor from an external button

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, standardExtension } from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const insertPlaceholder = (name: string): void => {
        editorRef.current?.commands().insertContent().content(`<span>{{${name}}}</span>`).apply();
    };
    return (
        <>
            {['firstName', 'orderId'].map((n) => (
                <button key={n} onMouseDown={(e) => e.preventDefault()} onClick={() => insertPlaceholder(n)}>{n}</button>
            ))}
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} />
        </>
    );
}

export default App;
```

### Set content programmatically (load a document)

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, standardExtension } from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];

function Article({ id }: { id: string }) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    React.useEffect(() => {
        fetch(`/api/articles/${id}`).then((r) => r.text()).then((html) => {
            if (editorRef.current) { editorRef.current.value = html; }   // replaces the document
        });
    }, [id]);
    return <RichTextEditorUIComponent ref={editorRef} extensions={extensions} valueFormat="html" />;
}

export default Article;
```

### Toggle bold from an external button with active state

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel, UpdatedToolbarStatusEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [bold, setBold] = React.useState(false);
    const toolbarSettings: ToolbarSettingsModel = React.useMemo(() => ({
        enable: false,                                   // external toolbar only
        updatedToolbarStatus: (args: UpdatedToolbarStatusEventArgs) => setBold(args.activeMarks.bold)
    }), []);
    return (
        <>
            <button aria-pressed={bold} onMouseDown={(e) => e.preventDefault()}
                onClick={() => editorRef.current?.commands().bold().apply()}>B</button>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} toolbarSettings={toolbarSettings} />
        </>
    );
}

export default App;
```

Note: whether `updatedToolbarStatus` still fires with `toolbarSettings.enable: false` was not verified in source; if it does not, keep the toolbar enabled and hide it with CSS, or track state via `selectionChanged`.

### Export HTML on save

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, standardExtension } from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];

function Editor() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [saving, setSaving] = React.useState(false);

    const onSave = async (): Promise<void> => {
        const editor = editorRef.current;
        if (!editor) { return; }
        setSaving(true);
        await fetch('/api/doc', {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ html: editor.getHtml(), text: editor.getText() })
        });
        editor.save();                                  // sync value without raising change
        setSaving(false);
    };

    return (
        <>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} valueFormat="html" />
            <button disabled={saving} onClick={onSave}>Save</button>
        </>
    );
}

export default Editor;
```

Need a downloadable file instead? `editorRef.current?.ui.importExport?.exportHtml()` (needs `importExportExtension`; file name from `importExportSettings.exportHTML.fileName`).

### Apply several formats in sequence

```ts
const editor = editorRef.current!;
await editor.commands().heading2().apply();
await editor.commands().setTextAlign().align('center').apply();
await editor.commands().fontColor().color('#0F766E').apply();
```

### Insert a table, then style the current cell

```ts
await editor.commands().table().insertTable({ rows: 2, columns: 2, withHeaderRow: true }).apply();
await editor.commands().table().cellBackground('#E0F2FE').apply();
```

### Count words before submit

```ts
const words = editorRef.current?.ui.counter?.getWordCount() ?? editorRef.current!.getText().split(/\s+/).filter(Boolean).length;
```

---

## Pitfalls and troubleshooting

- Forgot `.apply()`: the builder only configures; nothing runs until `apply()`.
- Command does nothing: its extension is not in `extensions`, the editor is `readOnly` / disabled (`status: 'failed'`, `reason: 'disabled'`), or the selection was lost (an external button stole focus; add `onMouseDown={e => e.preventDefault()}`).
- `commands().fontSize().size(18)` is wrong: values are strings (`'18px'`).
- `commands().checklist()` and `commands().fontFamily()` do not exist; use `toggleTaskList()` and `fontName().family()`.
- `table()` / `image()` without a configuring method dispatches `insertTable` / `imageInsert` with no payload; always call a method such as `insertTable({...})`.
- `ui.fullScreen`, `ui.importExport`, etc. are `undefined` without their extension; `ui.print()` throws without `printExtension`.
- `value` may be stale between `change` events; read `getHtml()` / `getDocument()` for current content.
- `getMarkdown()` returns `''` without `markdownExtension`.
- Do not call `destroy()` manually in React; unmount the component instead.
