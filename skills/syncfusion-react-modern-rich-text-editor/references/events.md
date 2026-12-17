# Events

Every public event of the React Modern Rich Text Editor (`RichTextEditorUIComponent`), its argument type, every argument field, whether it can be cancelled, and when it fires. Events are set as props on the component (component-level events) or as functions inside a settings object (settings-level events, such as `toolbarSettings.itemClicked`).

> Command hooks are `beforeCommandExecute` / `commandExecuted`. There are no action hooks, `toolbarClick`, `imageUploading`, `beforeImageUpload`, `afterImageDelete` or `beforeQuickToolbarOpen` in this component. Command hooks are `beforeCommandExecute` / `commandExecuted`; uploads use `beforeFileUpload` / `fileUploading` / `fileUploadSuccess` / `fileUploadFailed` / `fileRemoving` for image, video and audio alike (branch on `args.source`).

## Table of Contents
- [Wiring events in React](#wiring-events-in-react)
- [Quick reference](#quick-reference)
- [Command lifecycle: beforeCommandExecute and commandExecuted](#command-lifecycle-beforecommandexecute-and-commandexecuted)
- [Command names reported in the event args](#command-names-reported-in-the-event-args)
- [beforeKeyAction](#beforekeyaction)
- [Lifecycle events: created, destroyed](#lifecycle-events-created-destroyed)
- [Focus events: focus, blur](#focus-events-focus-blur)
- [Content events: change, selectionChanged](#content-events-change-selectionchanged)
- [Dialog events](#dialog-events)
- [File upload events](#file-upload-events)
- [Paste cleanup events](#paste-cleanup-events)
- [Import and export events](#import-and-export-events)
- [Resize events](#resize-events)
- [Sidebar events](#sidebar-events)
- [AI Assist events](#ai-assist-events)
- [Format painter events](#format-painter-events)
- [Settings-level events](#settings-level-events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

---

## Wiring events in React

All event-arg types are exported from `@syncfusion/ej2-react-richtexteditor-ui` (it re-exports `@syncfusion/ej2-richtexteditor-ui`).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension,
    BeforeCommandExecuteEventArgs, CommandExecutedEventArgs, ChangeEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

// Handlers that do not need component state: define them outside the component.
const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs): void => {
    if (args.command === 'bold' && args.source === 'keyboard') {
        args.cancel = true;                     // stop Ctrl+B only
    }
};

const commandExecuted = (args: CommandExecutedEventArgs): void => {
    console.log(args.command, args.status, args.documentChanged);
};

const extensions = [standardExtension];

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [saved, setSaved] = React.useState<string>('');

    // Handlers that need state or the ref: memoize them.
    const change = React.useCallback((args: ChangeEventArgs): void => {
        setSaved(args.value as string);          // valueFormat="html" -> string
    }, []);

    return (
        <RichTextEditorUIComponent
            ref={editorRef}
            extensions={extensions}
            valueFormat="html"
            beforeCommandExecute={beforeCommandExecute}
            commandExecuted={commandExecuted}
            change={change}
        />
    );
}

export default App;
```

Rules:
- Set an `args` field (`args.cancel = true`, `args.value = ...`) synchronously inside the handler. Only `beforeCommandExecute` for editor-handled (workflow) commands waits for a returned promise (see below).
- Settings-level events live inside the settings object (`toolbarSettings={{ items, itemClicked }}`). Type the object with its model (`ToolbarSettingsModel`, `SlashCommandSettingsModel`, ...) and the handler args are inferred.
- Keep settings objects and extension arrays stable (outside the component or `useMemo`) so re-renders do not push new objects into the editor.

---

## Quick reference

Component-level events (props on `RichTextEditorUIComponent`). Cancelable = the args have a `cancel` field the editor honours.

| Event | Args type | Cancelable | Fires |
|---|---|---|---|
| `created` | `Object` | No | Editor rendered and ready |
| `destroyed` | `Object` | No | After `destroy()` / unmount cleanup |
| `focus` | `FocusEventArgs` | No | Focus enters editable area or toolbar |
| `blur` | `BlurEventArgs` | No | Focus leaves the editor shell |
| `beforeCommandExecute` | `BeforeCommandExecuteEventArgs` | Yes | Before every command, from any source |
| `commandExecuted` | `CommandExecutedEventArgs` | No | After every command that ran (not after a cancelled one) |
| `beforeKeyAction` | `BeforeKeyActionEventArgs` | Yes | Before Enter, Backspace or Delete is handled |
| `change` | `ChangeEventArgs` | No | `saveInterval` ms after the last edit, or on blur |
| `selectionChanged` | `SelectionChangedEventArgs` | No | Every selection update, including caret moves |
| `beforeDialogOpen` | `BeforeDialogOpenEventArgs` | Yes | Before an editor dialog opens |
| `beforeDialogClose` | `BeforeDialogCloseEventArgs` | Yes | Before an editor dialog closes |
| `fileSelected` | `FileSelectedEventArgs` | Yes (Uploader args) | Files picked in an image / video / audio dialog |
| `beforeFileUpload` | `BeforeFileUploadEventArgs` | Yes | Before a file is posted to `uploadUrl` |
| `fileUploading` | `FileUploadingEventArgs` | Yes | Just before the upload request is sent |
| `fileUploadSuccess` | `FileUploadSuccessEventArgs` | No | Server accepted the file |
| `fileUploadFailed` | `FileUploadFailedEventArgs` | No | Validation, configuration or server failure |
| `fileRemoving` | `FileRemovingEventArgs` | Yes | Before an uploaded file is removed (Blob revoke or `removeUrl` POST) |
| `beforeFileDrop` | `BeforeFileDropEventArgs` | Declared | Declared on the component, not raised by the current source (see Note) |
| `wordImporting` | `FileUploadingEventArgs` | Yes | Word file is uploading for import |
| `documentExporting` | `ExportingEventArgs` | No | Before a Word / PDF export request is sent |
| `beforePasteCleanup` | `PasteCleanupArgs` | No (replace `value`) | Before pasted content is cleaned |
| `afterPasteCleanup` | `PasteCleanupArgs` | No (replace `value`) | After cleanup, before insertion |
| `resizeStart` | `ResizeStartEventArgs` | Yes | Resize of the editor, an image or a video starts |
| `resizing` | `ResizingEventArgs` | No | Continuously while resizing |
| `resizeStop` | `ResizeStopEventArgs` | No | Resize finished |
| `beforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | Yes | Before the sidebar opens |
| `beforeSidebarClose` | `BeforeSidebarCloseEventArgs` | Yes | Before the sidebar closes |
| `beforeAIPromptSend` | `AIPromptSendEventArgs` | Yes | Before an AI prompt is sent |
| `aiResponseError` | `AIResponseErrorEventArgs` | No | An AI response failed |
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | No | Format painter mode changes |
| `formatPainted` | `FormatPaintedEventArgs` | No | After a copied format was applied (attempted) |

Settings-level events:

| Settings | Event | Args type | Cancelable | Extension |
|---|---|---|---|---|
| `toolbarSettings` | `itemClicked` | `ToolbarItemClickedEventArgs` (not exported, infer from `ToolbarSettingsModel`) | No | any |
| `toolbarSettings` | `updatedToolbarStatus` | `UpdatedToolbarStatusEventArgs` | No | any |
| `slashCommandSettings` | `itemSelect` | `SlashCommandItemSelectArgs` | Yes | `slashCommandExtension` |
| `emojiSettings` | `itemSelect` | `EmojiItemSelectEventArgs` | Yes | `emojiExtension` |
| `codeBlockSettings` | `languageChange` | `CodeBlockLanguageChangeEventArgs` | No | `codeBlockExtension` |
| `mentionSettings` | `filtering`, `mentionSelecting`, `mentionInserted`, `mentionClick` | `MentionFilteringEventArgs`, `MentionSelectingEventArgs`, `MentionInsertedEventArgs`, `MentionClickEventArgs` | `filtering`, `mentionSelecting` | `mentionExtension` |
| `commentSettings` | `commentChange`, `beforeCommentDelete`, `commentSyncStateChange` | `CommentChangeEventArgs`, `BeforeCommentDeleteEventArgs`, `CommentSyncStateChangeEventArgs` | `beforeCommentDelete` | `commentsExtension` |
| `trackChangesSettings` | `changeRecorded`, `changeResolving`, `changeResolved` | `TrackChangeRecordedEventArgs`, `TrackChangeResolvingEventArgs`, `TrackChangeResolvedEventArgs` | `changeResolving` | `trackChangesExtension` |
| `versionHistorySettings` | `created`, `restoring`, `restored`, `updated`, `deleted`, `operationFailed` | `VersionCreatedEventArgs`, `VersionRestoringEventArgs`, `VersionRestoredEventArgs`, `VersionUpdatedEventArgs`, `VersionDeletedEventArgs`, `VersionOperationFailedEventArgs` | `restoring` | `versionHistoryExtension` |

---

## Command lifecycle: beforeCommandExecute and commandExecuted

Every editor action (toolbar, quick toolbar, keyboard shortcut, slash command, context menu, sidebar, dialog, `commands()` API, markdown-style input rule) runs through one command pipeline and raises:

1. `beforeCommandExecute` once, before the command runs. Set `args.cancel = true` to stop it.
2. `commandExecuted` once, after the command ran, with `status` and `documentChanged`. Not raised for a command cancelled in step 1.

`editorRef.current.commands().x().apply()` returns a `Promise<CommandExecutedEventArgs>` with the same fields; it never rejects.

### BeforeCommandExecuteEventArgs

| Field | Type | Writable | Description |
|---|---|---|---|
| `name` | `'beforeCommandExecute'` | No | Event name |
| `commandId` | `string` | No | Unique id (`cmd-<n>`), shared with the matching `commandExecuted` |
| `command` | `CommandName` | No | Command about to run (see the list below). Narrowing on it narrows `value` |
| `value` | `CommandValueMap[command]` | Yes (workflow commands only, see below) | Command payload, for example `{ color: '#ff0000' }` for `fontColor` |
| `source` | `CommandSource` | No | `'toolbar' \| 'quickToolbar' \| 'keyboard' \| 'slashCommand' \| 'contextMenu' \| 'sidebar' \| 'dialog' \| 'api' \| 'inputRule'` |
| `isInteracted` | `boolean` | No | `false` only when `source === 'api'` (the `commands()` API) |
| `originalEvent` | `MouseEvent \| KeyboardEvent` (optional) | No | DOM event that started the command, when there is one |
| `context` | `Object` (optional) | No | Extra read-only data. `deleteComment` / `deleteCommentThread` carry `{ thread, deleteReason: 'user' }` |
| `cancel` | `boolean` | Yes | Set `true` to stop the command |

### CommandExecutedEventArgs

| Field | Type | Description |
|---|---|---|
| `name` | `'commandExecuted'` | Event name |
| `commandId` | `string` | Same id as the matching `beforeCommandExecute` |
| `command` | `CommandName` | Command that ran |
| `value` | `CommandValueMap[command]` | Value the command actually used |
| `source` | `CommandSource` | Where it came from |
| `isInteracted` | `boolean` | `false` for the `commands()` API |
| `status` | `'success' \| 'noop' \| 'cancelled' \| 'aborted' \| 'failed'` | Outcome |
| `documentChanged` | `boolean` | `true` when the document changed during the command |
| `reason` | `string` (optional) | Abort or failure message. `'unknown'` for an unknown command, `'disabled'` when the editor is disabled or read-only |
| `context` | `Object` (optional) | Same as in `beforeCommandExecute` |

### Two kinds of commands

| Kind | Commands | Cancel | Change `args.value` | Async handler (return a promise) |
|---|---|---|---|---|
| Headless-backed (document edits) | bold, lists, headings, link, `imageInsert`, table actions, ... | Yes, synchronously | No effect | Not awaited |
| Workflow (editor-handled) | `print`, `importWord`, `importHtml`, `importMarkdown`, `exportWord`, `exportPdf`, `exportHtml`, `exportMarkdown`, `showSourceCode`, `hideSourceCode`, `enterFullScreen`, `exitFullScreen`, `restoreVersion`, `insertAIContent`, and `table` (opens the Insert Table dialog) | Yes | Yes | Yes, the pipeline waits for it |

Status rules (from `src/controller/command-pipeline.ts`):
- `cancelled`: the `commands()` promise resolves with it, but no `commandExecuted` is raised.
- `noop`: the command ran but did not change anything (or no underlying command started; then no event is raised).
- `aborted`: an exception after `beforeCommandExecute` was raised; a paired `commandExecuted` is raised.
- `failed`: unknown/unavailable command (`reason: 'unknown'`), disabled or read-only editor (`reason: 'disabled'`), or a workflow handler error. No event for the first two.
- One user action may run several internal commands; only one `beforeCommandExecute` / `commandExecuted` pair is raised for it.
- Undo history is not affected by the pipeline: one undo step per document command as before.

### Input rules

Markdown-style typing shortcuts (auto-format input rules for marks, headings, quotes, lists and horizontal rules) are reported with `source: 'inputRule'` and the matching command (`bold`, `italic`, `underline`, `strikethrough`, `inlineCode`, `heading1`-`heading4`, `blockQuote`, `bulletList`, `numberedList`, `horizontalRule`); any other rule is reported as `autoFormat` with `value.rule`. Cancelling keeps the typed text. Turn rules off with `interactionSettings: { enableAutoFormat: false }`.

### Example: guard, rewrite and audit commands

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, printExtension, importExportExtension,
    BeforeCommandExecuteEventArgs, CommandExecutedEventArgs, ImportExportSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension, printExtension, importExportExtension];

const importExportSettings: ImportExportSettingsModel = {
    exportPDF: { serviceUrl: 'https://example.com/api/export/pdf' }
};

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const beforeCommandExecute = React.useCallback((args: BeforeCommandExecuteEventArgs) => {
        switch (args.command) {
            case 'imageInsert':
                // Block images inserted from code only.
                if (args.source === 'api') { args.cancel = true; }
                break;
            case 'link':
                // value is narrowed to the link payload
                if (args.value.operation === 'insert' && args.value.href?.startsWith('javascript:')) {
                    args.cancel = true;
                }
                break;
            case 'exportPdf':
                // Workflow command: the value can be changed.
                args.value.fileName = 'report-' + Date.now() + '.pdf';
                break;
            case 'print':
                // Do not print an empty document.
                if (editorRef.current!.getText().trim() === '') { args.cancel = true; }
                break;
        }
    }, []);

    const commandExecuted = React.useCallback((args: CommandExecutedEventArgs) => {
        if (args.documentChanged) {
            console.log(`[${args.commandId}] ${args.command} via ${args.source}: ${args.status}`);
        }
    }, []);

    return (
        <RichTextEditorUIComponent
            ref={editorRef}
            extensions={extensions}
            importExportSettings={importExportSettings}
            beforeCommandExecute={beforeCommandExecute}
            commandExecuted={commandExecuted}
        />
    );
}

export default App;
```

### Example: async confirmation for a workflow command

```tsx
const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs): void | Promise<void> => {
    if (args.command === 'restoreVersion') {
        // The pipeline waits for this promise (workflow commands only).
        return fetch('/api/can-restore').then((r) => r.json()).then((ok: boolean) => {
            if (!ok) { args.cancel = true; }
        });
    }
};
```

Do not return a promise to gate a headless-backed command (bold, link, `imageInsert`, ...): the cancel is read synchronously, so set `args.cancel` before returning.

---

## Command names reported in the event args

`CommandName` is the union of every key below. The builder method you call in `commands()` is not always the reported name (for example `commands().fontSize()` reports `setFontSize`); see the mapping table in [methods-and-commands.md](methods-and-commands.md).

| Area | Command names (`args.command`) | `args.value` |
|---|---|---|
| Marks | `bold`, `italic`, `underline`, `strikethrough`, `subscript`, `superscript`, `inlineCode`, `uppercase`, `lowercase` | `undefined` |
| History | `undo`, `redo` | `undefined` |
| Blocks | `paragraph`, `heading1`, `heading2`, `heading3`, `heading4`, `blockQuote`, `horizontalRule`, `indent`, `outdent` | `undefined` |
| Collapsible | `collapsible` | `{ triggerType: 'paragraph' \| 'heading', level?: 1 \| 2 \| 3 \| 4 }` |
| Code block | `codeBlock` | `{ language: string }` |
| | `codeBlockLanguage` | `{ language: string }` (language dropdown of a block) |
| | `codeBlockCopy` | `{}` |
| Callout | `callout` | `{ callout: 'info' \| 'warning' \| 'error' \| 'success' \| 'note' }` |
| Fonts and colors | `fontColor`, `backgroundColor` | `{ color: string }` |
| | `setFontSize` | `{ size: string }` (`''` clears) |
| | `setFontFamily` | `{ family: string }` (`''` clears) |
| | `setLineHeight` | `{ lineHeight: string }` (`'Default'` or `''` clears) |
| Alignment | `setTextAlign` | `{ align: 'left' \| 'center' \| 'right' \| 'justify' }` |
| Lists | `numberedList`, `bulletList` | `{ listType?: ListStyleType, keepMarks?: boolean }` |
| | `setListStyle` | `{ listType: ListStyleType }` |
| | `checklist` | `undefined` (raised by `commands().toggleTaskList()` and the `Checklist` item) |
| Format tools | `clearFormat`, `formatPainter`, `pasteFormat`, `stopFormatPainter`, `clearCopiedFormat` | `undefined` |
| | `copyFormat` | `{ mode?: 'once' \| 'sticky' \| 'none' }` |
| Link | `link` | `{ operation: 'insert' \| 'edit' \| 'remove' \| 'open' \| 'copy', url?, href?, text?, displayText?, title?, target?, rel? }` |
| Content | `insertContent` | `{ content: string \| object }` |
| Table | `table` | `undefined` (opens the Insert Table dialog; workflow) |
| | `insertTable` | `{ rows: number, columns: number, withHeaderRow?: boolean }` |
| | `insertRowBefore`, `insertRowAfter`, `deleteRow`, `insertColumnBefore`, `insertColumnAfter`, `deleteColumn`, `toggleHeaderRow`, `toggleHeaderColumn`, `deleteTable` | `undefined` |
| | `tableCellBackground` | `{ color: string }` |
| | `setTableCellVerticalAlign` | `{ attribute: 'verticalAlign', value: 'top' \| 'middle' \| 'bottom' }` |
| | `setTableCellHorizontalAlign` | `{ attribute, value: 'left' \| 'center' \| 'right' \| 'justify' }` |
| | `toggleTableStyle` | `{ style: 'dashedBorders' \| 'alternateRows' }` |
| | `mergeCells` | `{ direction?: 'top' \| 'right' \| 'bottom' \| 'left' }` |
| | `splitCell` | `{ direction?: 'horizontal' \| 'vertical' }` |
| | `tableCellProperties` | `Record<string, string \| null>` |
| | `setTableProperties` | `{ attributes: { [key: string]: string \| null }, paddingSteps?: string[] }` |
| Image | `imageInsert` | `{ src, alt?, title?, width?, height?, display?: 'inline' \| 'block', attributes? }` |
| | `imageUpdate`, `altText`, `replaceImage` | `{ target?, src?, alt?, title?, width?, height?, display?, attributes? }` |
| | `caption`, `alignImage`, `displayImage`, `inlineImage`, `breakImage`, `wrapTextImage`, `removeImage` | toggles / quick-toolbar actions |
| | `setAlignImage` | `{ attribute: 'alignImage', value: 'left' \| 'center' \| 'right' }` |
| | `setWrapTextImage` | `{ attribute: 'wrapTextImage', value: 'left' \| 'right' }` |
| | `dimensionImage` | `{ width?: number \| null, height?: number \| null }` |
| Video | `videoInsert` | `{ src, sourceType?, title?, display?, width?, height?, controls?, autoplay?, loop?, muted? }` |
| | `videoUpdate`, `replaceVideo` | `{ src?, title? }` |
| | `captionVideo`, `alignVideo`, `displayVideo`, `inlineVideo`, `breakVideo`, `wrapTextVideo`, `removeVideo` | quick-toolbar actions |
| | `setAlignVideo`, `setWrapTextVideo`, `dimensionVideo` | as for image |
| | `playbackVideo` | `{ controls?, autoplay?, loop?, muted?, start?: number \| null }` |
| Audio | `audioInsert` | `{ src, title?, display?: 'block' \| 'inline', autoplay?, loop?, muted? }` |
| | `audioUpdate`, `replaceAudio` | `{ src?, title? }` |
| | `captionAudio`, `alignAudio`, `displayAudio`, `inlineAudio`, `breakAudio`, `wrapTextAudio`, `removeAudio`, `setAlignAudio`, `setWrapTextAudio` | quick-toolbar actions |
| | `playbackAudio` | `{ autoplay?, loop?, muted?, preload?: 'none' \| 'metadata' \| 'auto', start?: number \| null }` |
| Comments | `addComment` | `{ content: { format: 'text' \| 'html', value: string } }` |
| | `replyComment` | `{ threadId, content }` |
| | `editComment` | `{ threadId, messageId, content }` |
| | `deleteComment` | `{ threadId, messageId }` |
| | `deleteCommentThread`, `resolveComment`, `reopenComment` | `{ threadId }` |
| Track changes | `trackChanges`, `enableTrackChanges`, `disableTrackChanges`, `acceptAllTrackedChanges`, `rejectAllTrackedChanges` | `undefined` |
| | `acceptTrackedChanges`, `rejectTrackedChanges` | `{ ids: string[] }` |
| Workflow | `print`, `showSourceCode`, `enterFullScreen`, `exitFullScreen` | `undefined` |
| | `hideSourceCode` | `{ source: string }` |
| | `importWord` | `{ file?: File }` |
| | `importHtml` | `{ file?: File, html?: string }` |
| | `importMarkdown` | `{ file?: File, markdown?: string }` |
| | `exportWord`, `exportPdf`, `exportHtml` | `{ html: string, fileName: string }` |
| | `exportMarkdown` | `{ markdown: string, fileName: string }` |
| | `restoreVersion` | `{ versionId: string }` |
| | `insertAIContent` | `{ content: string, mode: 'Insert' \| 'Replace', messageId: string }` |
| | `autoFormat` | `{ rule: string }` (input rules without a dedicated command) |

Note: `beforeAIContentInsert` does not exist; use `beforeCommandExecute` with `args.command === 'insertAIContent'`.

---

## beforeKeyAction

Fires before the editor handles Enter, Backspace or Delete (not during IME composition). Setting `cancel` makes the editor call `preventDefault`, stop propagation and skip all its own handling of the key.

| Field | Type | Description |
|---|---|---|
| `name` | `'beforeKeyAction'` | Event name |
| `key` | `'Enter' \| 'Backspace' \| 'Delete'` | Pressed key |
| `originalEvent` | `KeyboardEvent` | DOM keyboard event |
| `cancel` | `boolean` | Set `true` to skip all editor handling |

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, BeforeKeyActionEventArgs } from '@syncfusion/ej2-react-richtexteditor-ui';

function ChatBox({ onSend }: { onSend: (html: string) => void }) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const beforeKeyAction = React.useCallback((args: BeforeKeyActionEventArgs) => {
        // Enter sends, Shift+Enter makes a new paragraph.
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            args.cancel = true;
            onSend(editorRef.current!.getHtml());
            editorRef.current!.value = '';      // valueFormat="html"
        }
    }, [onSend]);

    return <RichTextEditorUIComponent ref={editorRef} valueFormat="html" beforeKeyAction={beforeKeyAction} />;
}

export default ChatBox;
```

Other shortcuts (Ctrl+B, Ctrl+K, ...) are commands: intercept them in `beforeCommandExecute` with `args.source === 'keyboard'`, or remap them with the `keyBindings` property.

---

## Lifecycle events: created, destroyed

| Event | Args | Fires |
|---|---|---|
| `created` | `Object` | Once, after all modules are initialized and the editor is ready. Safe place to call methods on the ref |
| `destroyed` | `Object` | After all resources are released (`destroy()` or React unmount) |

```tsx
<RichTextEditorUIComponent
    ref={editorRef}
    created={() => editorRef.current!.focusIn()}
    destroyed={() => console.log('editor destroyed')}
/>
```

---

## Focus events: focus, blur

| Field | Type | Description |
|---|---|---|
| `name` | `'focus'` / `'blur'` | Event name |
| `isInteracted` | `boolean` | Always `false` in the current source; use `source` instead |
| `event` | `FocusEvent` | DOM focus event (an empty object when raised by a method) |
| `source` | `'Event' \| 'Method'` | `'Event'` for user focus changes, `'Method'` for `focusIn()` / `focusOut()` |

`focus` fires when focus enters the editable area or toolbar; `blur` fires when focus leaves the whole editor shell (moving between toolbar and content does not raise it). A pending `change` notification is flushed on blur.

---

## Content events: change, selectionChanged

### change (`ChangeEventArgs`)

Fires `saveInterval` ms (default `10000`) after the latest edit, coalescing edits in that window; blur flushes a pending notification immediately without a duplicate. It is not raised by `save()`.

| Field | Type | Description |
|---|---|---|
| `name` | `'change'` | Event name |
| `value` | `string \| EditorDocument` | Current value in `valueFormat` (HTML string, Markdown string or `EditorDocument` JSON). Same as `editor.value` at that moment |
| `action` | `DocumentChangeAction` | `'Insertion' \| 'Deletion' \| 'Moved' \| 'Replaced' \| 'Update' \| 'Unknown'` |
| `affectedNodes` | `EditorNode[]` | Headless nodes touched by the change |

### selectionChanged (`SelectionChangedEventArgs`)

Fires for every selection update, including caret-only moves.

| Field | Type | Description |
|---|---|---|
| `name` | `'selectionChanged'` | Event name |
| `from` / `to` | `number` | Flat document offsets of the selection |
| `empty` | `boolean` | Collapsed selection |
| `text` | `string` | Selected text (`''` when collapsed) |
| `selection` | `Selection` | Headless model selection (check its type for node, cell, block, all selections) |
| `docChanged` | `boolean` | The same transaction also changed the document |

```tsx
const selectionChanged = (args: SelectionChangedEventArgs): void => {
    if (!args.empty) { console.log(`Selected "${args.text}" (${args.from}-${args.to})`); }
};
```

---

## Dialog events

`beforeDialogOpen` (`BeforeDialogOpenEventArgs`) and `beforeDialogClose` (`BeforeDialogCloseEventArgs`) extend the `@syncfusion/ej2-popups` Dialog `BeforeOpenEventArgs` / `BeforeCloseEventArgs` (so they include the Dialog fields such as `cancel` and `element`) plus:

| Field | Type | Description |
|---|---|---|
| `source` | `string` (optional) | Feature that owns the dialog. Values in the source: `'Link'`, `'Image'`, `'Video'`, `'Audio'`, `'Table'`, `'TableProperties'`, `'FindReplace'`, `'VersionHistory'` |
| `cancel` | `boolean` | Set `true` to keep the dialog closed (open) / open (close) |

```tsx
const beforeDialogOpen = (args: BeforeDialogOpenEventArgs): void => {
    if (args.source === 'Image' && !currentUser.canUpload) { args.cancel = true; }
};
```

Close a dialog from code with `editorRef.current.closeDialog(DialogType.InsertImage)` ([methods-and-commands.md](methods-and-commands.md)).

---

## File upload events

Raised for image, video and audio. `args.source` is `'Image'`, `'Video'` or `'Audio'`. The args extend the `@syncfusion/ej2-inputs` Uploader event args.

| Event | Main fields | Cancel effect |
|---|---|---|
| `fileSelected` | `filesData`, `event`, `cancel`, `isModified`, `modifiedFilesData`, `source` (Uploader `SelectedEventArgs`) | Stops the selection (dialog path) |
| `beforeFileUpload` | `filesData`, `customFormData`, `currentRequest`, `cancel`, `source` | Dialog path: no upload. Drop/paste image path: image is kept local (Blob/Base64) with no request |
| `fileUploading` | `fileData`, `customFormData`, `currentRequest`, `cancel`, `source` | Upload aborted |
| `fileUploadSuccess` | `e`, `file` (`name`, `rawFile`, `size`, `status`, `statusCode`, `type`, `fileSource`, ...), `operation: 'upload'`, `response`, `statusText`, `source` | - |
| `fileUploadFailed` | `e`, `file`, `operation`, `response`, `statusText`, `source` (also raised for validation errors: wrong type, `maxFileSize`, missing `imageUrl`) | - |
| `fileRemoving` | `name: 'fileRemoving'`, `src?`, `cancel?`, `source` | Keeps the file: skips `URL.revokeObjectURL` (Blob) and the `removeUrl` POST |
| `beforeFileDrop` | `name: 'beforeFileDrop'`, `files: FileList`, `cancel?`, `source?` | Declared only |

Note: `beforeFileDrop` is declared on the component (`@Event`) but no code in `src` raises it. Use `beforeCommandExecute` with `args.command === 'imageInsert'` to block dropped/pasted images, or validate through `imageSettings.allowedTypes` / `maxFileSize`.

Upload paths:
- Dialog uploads (image, video, audio) use the Syncfusion Uploader: `currentRequest` is an opened `XMLHttpRequest` in `fileUploading`, so `setRequestHeader` works there.
- Dropped/pasted images with `imageSettings.uploadUrl` use the editor's own XHR: `beforeFileUpload` and `fileUploading` are raised before `xhr.open()`. Calling `setRequestHeader` there throws. Use `customFormData` (appended to the multipart body) or guard on `readyState`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ImageSettingsModel,
    FileUploadingEventArgs, FileUploadSuccessEventArgs, FileUploadFailedEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const imageSettings: ImageSettingsModel = {
    uploadUrl: 'https://example.com/api/images/upload',
    allowedTypes: ['.png'],
    maxFileSize: 2 * 1024 * 1024
};

const fileUploading = (args: FileUploadingEventArgs): void => {
    args.customFormData = [{ folder: 'articles' }];
    const xhr = args.currentRequest as XMLHttpRequest;
    if (xhr && xhr.readyState === XMLHttpRequest.OPENED) {
        xhr.setRequestHeader('Authorization', 'Bearer ' + sessionStorage.getItem('token'));
    }
};

const fileUploadSuccess = (args: FileUploadSuccessEventArgs): void => console.log('uploaded', args.file);
const fileUploadFailed = (args: FileUploadFailedEventArgs): void => console.warn(args.source, args.statusText);

const extensions = [standardExtension];

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            imageSettings={imageSettings}
            fileUploading={fileUploading}
            fileUploadSuccess={fileUploadSuccess}
            fileUploadFailed={fileUploadFailed}
        />
    );
}

export default App;
```

---

## Paste cleanup events

Requires `pasteCleanupExtension` (in `standardExtension`). Both use `PasteCleanupArgs` (`source: 'PasteCleanup'`).

| Field | Type | Available in | Description |
|---|---|---|---|
| `value` | `string` | both | Before: clipboard content. After: content that will be inserted. Assign to replace |
| `pasteSource` | `string` (optional) | after | Origin, such as `word`, `excel`, `googleDocs`, `browser`, `plainText` |
| `mode` | `string` (optional) | both | `keepFormat`, `cleanFormat` or `plainText` |
| `images` | `PastedImageInfo[]` (optional) | after | `{ kind: 'hosted' \| 'local' \| 'unresolved' \| 'rejected', src, action: 'kept' \| 'preview' \| 'uploadQueued' \| 'removed', reason? }` |
| `filesData` | `File[] \| null` (optional) | after | Local image files that will be uploaded or saved |
| `source` | `string` (optional) | both | `'PasteCleanup'` |

```tsx
const afterPasteCleanup = (args: PasteCleanupArgs): void => {
    args.value = args.value.replace(/<span[^>]*data-tracking[^>]*>.*?<\/span>/g, '');
};
```

There is no `cancel`; to drop a paste, set `args.value = ''`.

---

## Import and export events

Requires `importExportExtension`.

| Event | Args | Fields | Fires |
|---|---|---|---|
| `wordImporting` | `FileUploadingEventArgs` | `fileData`, `customFormData`, `currentRequest`, `cancel`, ... (Uploader `UploadingEventArgs`) | While the Word file uploads to `importExportSettings.importWord.serviceUrl` |
| `documentExporting` | `ExportingEventArgs` | `name: 'documentExporting'`, `exportType: 'Word' \| 'PDF'`, `currentRequest?: { [key: string]: string }[]` (extra HTTP headers), `customFormData?: { [key: string]: Object }[]` (sent as `formData` in the JSON body) | Before the Word/PDF export request is sent |

```tsx
const documentExporting = (args: ExportingEventArgs): void => {
    args.currentRequest = [{ Authorization: 'Bearer ' + token }];
    args.customFormData = [{ userId: 'u1' }];
};
```

To change the exported HTML or file name, use `beforeCommandExecute` on `exportWord` / `exportPdf` / `exportHtml` (`args.value.html`, `args.value.fileName`) or `exportMarkdown` (`args.value.markdown`).

---

## Resize events

Raised while the editor (requires `resizeExtension`), an image or a video is resized.

| Event | Args | Fields |
|---|---|---|
| `resizeStart` | `ResizeStartEventArgs` | `element: HTMLElement`, `width`, `height`, `cancel` |
| `resizing` | `ResizingEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |
| `resizeStop` | `ResizeStopEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |

```tsx
const resizeStart = (args: ResizeStartEventArgs): void => {
    if (args.element.tagName === 'IMG' && isLocked) { args.cancel = true; }
};
```

---

## Sidebar events

| Event | Args | Fields |
|---|---|---|
| `beforeSidebarOpen` | `BeforeSidebarOpenEventArgs` | `panelId: string`, `mode: 'Push' \| 'Over' \| 'Floating' \| 'Auto'`, `cancel` |
| `beforeSidebarClose` | `BeforeSidebarCloseEventArgs` | `panelId`, `mode`, `cancel` |

Built-in panel ids: `'aiAssist'`, `'comments'`, `'trackChanges'`, `'versionHistory'`. Note: the arg interfaces are tagged `@hidden` in source but are exported and used by the UG samples.

---

## AI Assist events

Requires `aiAssistExtension` (in `standardExtension`).

`beforeAIPromptSend` (`AIPromptSendEventArgs`): raised before a prompt from the AI Chat sidebar, a quick action or `executeAIPrompt()` is sent.

| Field | Type | Description |
|---|---|---|
| `prompt` | `string` | Prompt text |
| `context` | `AIPromptContext` | `{ type: 'Selection' \| 'Document' \| 'None', content: string }`. Change `content`, or set `type` to `'None'` to send no editor content |
| `skill` | `string` | Id of the skill used, or `''` |
| `connectors` | `string[]` | Ids of the connectors turned on |
| `quickAction` | `string` | Id of the quick action, or `''` when typed |
| `cancel` | `boolean` | Set `true` to keep the prompt from being sent |

`aiResponseError` (`AIResponseErrorEventArgs`): `messageId`, `prompt`, `error` (message), `code` (provider code such as `rate_limited`).

```tsx
const beforeAIPromptSend = (args: AIPromptSendEventArgs): void => {
    // Redact e-mail addresses before they leave the browser.
    args.context.content = args.context.content.replace(/\S+@\S+/g, '[email]');
};
```

AI content insertion is the `insertAIContent` command (cancel or edit `args.value.content` in `beforeCommandExecute`).

---

## Format painter events

Requires `formatPainterExtension` (in `standardExtension`).

| Event | Args | Fields |
|---|---|---|
| `formatPainterStateChange` | `FormatPainterStateChangeEventArgs` | `name`, `previousMode`, `mode` (`'idle' \| 'once' \| 'sticky'`), `hasCopiedFormat: boolean` |
| `formatPainted` | `FormatPaintedEventArgs` | `name`, `ranges: { from, to }[]`, `marks: string[]`, `blockApplied: boolean`, `mode` |

`formatPainted` reports the attempt; a rejected or empty paste can still raise it.

---

## Settings-level events

### toolbarSettings.itemClicked

Args (`ToolbarItemClickedEventArgs`, not exported; infer it from `ToolbarSettingsModel`):

| Field | Type | Description |
|---|---|---|
| `item` | `ToolbarItemModel` (optional) | Normalized item: `id` (built-in name such as `'Bold'`, or a custom item's `id`/`actionId`), `source` (original item), `controlType`, `command?`, `toolbarItem`, `shortcut?`, `value?` |
| `event` | `Event` (optional) | Original click event |
| `dataIndex` | `number` (optional) | Declared; not set by the toolbar |

Fires for every main-toolbar click (built-in and custom items). It is not cancelable; to stop a built-in action use `beforeCommandExecute` with `source === 'toolbar'`.

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const toolbarSettings: ToolbarSettingsModel = React.useMemo(() => ({
        items: ['Bold', 'Italic', '|',
            { actionId: 'insertSignature', tooltipText: 'Insert signature', prefixIcon: 'e-icons e-signature' }],
        itemClicked: (args) => {
            if (args.item && args.item.id === 'insertSignature') {
                editorRef.current!.commands().insertContent().content('<p>Best regards,<br>Support</p>').apply();
            }
        }
    }), []);
    return <RichTextEditorUIComponent ref={editorRef} toolbarSettings={toolbarSettings} />;
}

export default App;
```

### toolbarSettings.updatedToolbarStatus (`UpdatedToolbarStatusEventArgs`)

Raised after the toolbar state is synchronized with the selection. Use it to drive an external toolbar.

| Field | Shape |
|---|---|
| `name` | `'updatedToolbarStatus'` |
| `activeMarks` | `{ bold, italic, underline, strikethrough, superscript, subscript, inlineCode }` (booleans) |
| `blockFormats` | `{ paragraph, heading: string \| null, codeBlock, blockQuote, orderedList, bulletList, alignLeft, alignCenter, alignRight, alignJustify, calloutInfo, calloutWarning, calloutError, calloutSuccess, calloutNote, checklist }` |
| `styles` | `{ fontColor, backgroundColor, fontSize, fontFamily, lineHeight }` (`string \| null`) |

```tsx
const [isBold, setIsBold] = React.useState(false);
const toolbarSettings: ToolbarSettingsModel = React.useMemo(() => ({
    updatedToolbarStatus: (args: UpdatedToolbarStatusEventArgs) => setIsBold(args.activeMarks.bold)
}), []);
```

### slashCommandSettings.itemSelect (`SlashCommandItemSelectArgs`)

| Field | Type | Description |
|---|---|---|
| `isInteracted` | `boolean` | User interaction |
| `item` | `HTMLLIElement` | Selected list element |
| `itemData` | `ISlashCommandItem` | `{ text, command, iconCss, description?, type }` |
| `originalEvent` | `MouseEvent \| KeyboardEvent \| TouchEvent` | DOM event |
| `cancel` | `boolean` (optional) | Set `true` to prevent the default command |

Custom items run nothing by themselves; handle them here (for example `commands().insertContent()`).

### emojiSettings.itemSelect (`EmojiItemSelectEventArgs`)

`item: EmojiItemModel` (the selected emoji / special character data, for example `item.value`), `cancel: boolean` (prevents insertion and the Recent update; the palette or `:` colon session stays open), plus `name`.

### codeBlockSettings.languageChange (`CodeBlockLanguageChangeEventArgs`)

Raised once after a code block's language changed (dropdown, API, undo/redo). Not cancelable; cancel `codeBlockLanguage` in `beforeCommandExecute` instead.

| Field | Type | Description |
|---|---|---|
| `language` | `string` | New language |
| `previousLanguage` | `string` | Previous language (`null` when none) |
| `code` | `string` | Plain text of the block |
| `codeBlock` | `HTMLElement` | Element wrapping the block (use it for syntax highlighting) |
| `isInteracted` | `boolean` (optional) | `true` for dropdown selection |

### mentionSettings events

| Event | Fields |
|---|---|
| `filtering` (`MentionFilteringEventArgs`) | `text` (query after the mention char), `signal: AbortSignal \| null` (pass to `fetch`), `updateData(dataSource)` (supply results), `cancel?` (keep current suggestions). Debounced by `filteringDelay`; when not handled, `dataSource` is filtered locally |
| `mentionSelecting` (`MentionSelectingEventArgs`) | `itemData`, `id`, `label`, `kind` (editable), `cancel?` |
| `mentionInserted` (`MentionInsertedEventArgs`) | `id`, `label`, `kind`, `origin: 'user'`. Only for local inserts from the popup (not load, paste, undo, remote) |
| `mentionClick` (`MentionClickEventArgs`) | `id`, `label`, `kind`, `element: HTMLElement`, `originalEvent: MouseEvent \| KeyboardEvent` |

```tsx
const mentionSettings: MentionSettingsModel = {
    filtering: (args: MentionFilteringEventArgs) => {
        fetch('/api/users?q=' + encodeURIComponent(args.text), { signal: args.signal ?? undefined })
            .then((r) => r.json())
            .then((users) => args.updateData(users))
            .catch(() => { /* aborted by a newer query */ });
    }
};
```

### commentSettings events

| Event | Fields |
|---|---|
| `commentChange` (`CommentChangeEventArgs`) | `action: CommentAction` (for example `threadCreated`, `replyCreated`, `threadResolved`), `threadId?`, `messageId?`, `threads: readonly StoredThread[]` (newest first), `activeThreadId: string \| null`, `changes: readonly CommentChange[]`, `name?` |
| `beforeCommentDelete` (`BeforeCommentDeleteEventArgs`) | `threadId`, `thread?`, `deleteReason: CommentDeleteReason`, `cancel`, `name?`. Raised only for the orphan policy (`orphanPolicy: 'delete'`); user deletes go through `beforeCommandExecute` (`deleteComment` / `deleteCommentThread`, `args.context.deleteReason === 'user'`) |
| `commentSyncStateChange` (`CommentSyncStateChangeEventArgs`) | `status`, `previousState`, `currentState` (`CommentSyncStatus`), `reason: CommentSyncReason`, `threadId?`, `error?`, `name?` |

### trackChangesSettings events

| Event | Fields |
|---|---|
| `changeRecorded` (`TrackChangeRecordedEventArgs`) | `changes: TrackedChangeView[]`, `author: string`. Local edits only |
| `changeResolving` (`TrackChangeResolvingEventArgs`) | `ids`, `all: boolean`, `action: 'accept' \| 'reject'`, `changes`, `isInteracted`, `cancel` |
| `changeResolved` (`TrackChangeResolvedEventArgs`) | `action`, `resolvedIds`, `failures: { id, reason }[]`, `droppedIds`, `isInteracted` (`false` for peer decisions) |

`TrackedChangeView`: `id`, `type` (`'insert' \| 'delete' \| 'replace' \| 'mark' \| 'attribute' \| 'structure'`), `author` (`{ id, name, color, avatarUrl?, unavailable? }`), `capturedAt`, `description`, `text?`, `originalText?`, `from`, `to`, `canAccept`, `canReject`, `operation`.

### versionHistorySettings events

| Event | Fields |
|---|---|
| `created` (`VersionCreatedEventArgs`) | `version: VersionView`, `origin: 'local' \| 'peer' \| 'storage'`, `isInteracted` |
| `restoring` (`VersionRestoringEventArgs`) | `id`, `version: VersionView \| null`, `isInteracted`, `cancel` |
| `restored` (`VersionRestoredEventArgs`) | `version`, `backup?: VersionView`, `isInteracted` |
| `updated` (`VersionUpdatedEventArgs`) | `version`, `changes: ('name' \| 'pinned')[]`, `origin`, `isInteracted` |
| `deleted` (`VersionDeletedEventArgs`) | `ids`, `reason: 'user' \| 'retention'`, `origin`, `isInteracted` |
| `operationFailed` (`VersionOperationFailedEventArgs`) | `operation` (`'init' \| 'load' \| 'create' \| 'rename' \| 'protect' \| 'delete' \| 'prune' \| 'restore' \| 'import' \| 'export' \| 'view' \| 'autoSnapshot'`), `error: { name, message }`, `willRetry`, `id?` |

`VersionView`: `id`, `name`, `createdAt`, `updatedAt`, `createdBy?`, `source` (`'manual' \| 'auto' \| 'safety' \| 'backup' \| 'import'`), `pinned`, `canRestore`, `canRename`, `pending?`.

Note: `versionHistorySettings.created` is a different event from the component-level `created`.

---

## Common use cases

| Requirement | Event and pattern |
|---|---|
| Autosave every few seconds | `saveInterval={3000}` + `change` handler posts `args.value` |
| Save only when something actually changed | `commandExecuted` with `args.documentChanged` (commands only) or `change` (all edits incl. typing) |
| Disable a shortcut but keep the toolbar button | `beforeCommandExecute`: `args.command === 'bold' && args.source === 'keyboard'` -> cancel |
| Read-only for some features | Cancel by `args.command` in `beforeCommandExecute` (for example `deleteTable`, `removeImage`) |
| Tell user actions from code | `args.isInteracted` (false only for `commands()`), `args.source` |
| Chat input: Enter sends | `beforeKeyAction` with `key === 'Enter'` -> cancel and send |
| Custom export file name | `beforeCommandExecute` on `exportPdf` / `exportWord` / `exportHtml` / `exportMarkdown`: set `args.value.fileName` |
| Auth header on export | `documentExporting`: `args.currentRequest = [{ Authorization: ... }]` |
| Restrict uploads to PNG under 2 MB | `imageSettings.allowedTypes: ['.png']`, `maxFileSize: 2097152`; show the message in `fileUploadFailed` |
| Prevent a dialog | `beforeDialogOpen` with `args.source` -> cancel |
| External formatting bar in sync | `toolbarSettings.updatedToolbarStatus` -> React state |
| Custom slash item | `slashCommandSettings.itemSelect` on `args.itemData.command` |
| Strip tracking markup on paste | `afterPasteCleanup`: rewrite `args.value` |
| Redact data sent to AI | `beforeAIPromptSend`: edit `args.context.content` |
| Highlight code blocks | `codeBlockSettings.languageChange`: highlight `args.codeBlock` |
| Notify mentioned users | `mentionSettings.mentionInserted` (validate on the server) |

---

## Pitfalls and troubleshooting

- `toolbarClick`, `imageUploadSuccess`, `beforeImageUpload` etc. do not exist; React silently ignores unknown props, so the handler never runs.
- Changing `args.value` in `beforeCommandExecute` only works for workflow commands (print, import/export, source code, full screen, `restoreVersion`, `insertAIContent`). For document commands, cancel and run your own `commands()` call instead.
- `commandExecuted` is not raised for cancelled commands; the `commands()` promise still resolves with `status: 'cancelled'`.
- A command whose extension is not loaded does nothing (no event, or `status: 'failed'` / `'noop'`). Check `extensions` first.
- `change` is debounced by `saveInterval` (default 10 s). For immediate value reads call `getHtml()` / `getDocument()` / `getMarkdown()`, or `save()` to sync `value`.
- `focus` / `blur` `isInteracted` is always `false`; use `args.source` (`'Event'` vs `'Method'`).
- For dropped/pasted images (headless XHR path) do not call `currentRequest.setRequestHeader` in `beforeFileUpload` / `fileUploading` without checking `readyState`; use `customFormData`.
- `beforeFileDrop` is declared but never raised by the current source.
- Settings-level events defined inline in JSX create a new settings object every render; memoize the settings object.
- `toolbarSettings.itemClicked` is not cancelable and also fires for built-in items.
