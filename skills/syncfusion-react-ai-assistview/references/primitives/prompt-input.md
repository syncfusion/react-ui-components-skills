# Prompt Input (React)

## Overview

Standalone prompt editor/composer with attachments, context chips, toolbar items, dictation, send/stop and status. Usable without the AI AssistView.

React component / class: `PromptInputPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new PromptInputPrimitive(options, hostElement)` (or `new PromptInputPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `value` | `string` | `''` |
| `placeholder` | `string` | `''` |
| `mode` | `PromptInputMode (Single, Multi, Auto)` | `'Auto'` |
| `minRows` | `number` | `1` |
| `maxRows` | `number` | `8` |
| `maxLength` | `number` | `null` |
| `showCounter` | `boolean` | `true` |
| `ariaLabel` | `string` | `''` |
| `status` | `PromptInputStatus (Ready, Submitted, Streaming, Error)` | `'Ready'` |
| `errorText` | `string` | `''` |
| `showStop` | `boolean` | `true` |
| `submitOnEnter` | `boolean` | `true` |
| `clearOnSend` | `boolean` | `true` |
| `trimOnSend` | `boolean` | `true` |
| `allowEmptySend` | `boolean` | `false` |
| `payloadData` | `Object` | `null` |
| `allowAttachments` | `boolean` | `true` |
| `allowedTypes` | `string` | `''` |
| `maxAttachments` | `number` | `10` |
| `maxFileSize` | `number` | `20971520` |
| `dropTarget` | `string` | `'Self'` |
| `showDropzone` | `boolean` | `false` |
| `allowDictation` | `boolean` | `true` |
| `disabled` | `boolean` | `false` |
| `readonly` | `boolean` | `false` |
| `attachments` | `PromptInputAttachment[] (id, name, type, size, status, progress, url, previewUrl, errorText)` | `[]` |
| `contextItems` | `PromptInputContextItem[] (id, kind, label, value, iconCss, removable, persistent)` | `[]` |
| `toolbarItems` | `PromptInputToolbarItem[] (id, text, iconCss, tooltip, align, toggle, pressed, disabled)` | `[]` |
| `dictationSettings` | `PromptInputDictationSettings (lang, provider)` | `{}` |
| `fileIconCss` | `{ [ext]: string }` | `null` |
| `attachIconCss, micIconCss, sendIconCss, stopIconCss, removeIconCss, dropIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `valueChange` | `PromptInputValueEventArgs` | value, previousValue, isInteracted |
| `beforeSend` | `PromptInputSendEventArgs` | payload, cancel |
| `beforeStop` | `PromptInputStopEventArgs` | status, cancel |
| `attachmentAdd` | `PromptInputAttachmentEventArgs` | attachment, file, cancel |
| `attachmentRemove` | `PromptInputAttachmentEventArgs` | attachment, file, cancel |
| `attachmentPreview` | `PromptInputAttachmentEventArgs` | attachment, file, cancel |
| `attachmentRejected` | `PromptInputAttachmentRejectedEventArgs` | file, reason (Count/Type/Size), message |
| `contextRemove` | `PromptInputContextEventArgs` | item, cancel |
| `toolbarItemClick` | `PromptInputToolbarEventArgs` | item, cancel |
| `dictationStart` | `PromptInputDictationEventArgs` | cancel |
| `dictationEnd` | `PromptInputDictationEventArgs` | transcript, cancelled, error |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `send` | Sends; returns boolean (false if cancelled). |
| `stop` | Stops the response in progress. |
| `clear` | Clears text. |
| `focusInput` | Focuses the editor. |
| `addFiles` | (files: File[] \| FileList) adds attachments. |
| `updateAttachment` | (id, changes) updates one. |
| `removeAttachment` | (id) removes one. |
| `getPayload` | Returns text, attachments, context. |
| `startDictation` | Starts dictation. |
| `stopDictation` | (insert = true) stops; inserts transcript if true. |
| `destroy` | Removes the primitive. |

## Templates

`headerTemplate`, `footerTemplate`, `toolsTemplate`, `actionsTemplate`, `attachmentTemplate`, `contextItemTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { PromptInputPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        const prompt: any = new PromptInputPrimitive({
            placeholder: 'Ask about this quarter', allowAttachments: true, maxAttachments: 5, showCounter: true, maxLength: 400,
            toolbarItems: [{ id: 'web', text: 'Search', iconCss: 'e-icons e-search', tooltip: 'Search the web', toggle: true }],
            beforeSend: (args: any) => { console.log(args.payload.text); },
            beforeStop: () => { /* abort your request */ }
        });
        prompt.appendTo(hostRef.current);
        return () => prompt.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- Enter sends (`submitOnEnter`); text is trimmed and cleared after send.
- Empty sends are ignored unless `allowEmptySend`.
- `status` is app-owned; the stop button shows while `Submitted`/`Streaming` if `showStop`.

## Edge cases

- `beforeSend` with `cancel = true` keeps the text; `send()` then returns `false`.
- Files over `maxFileSize`, over `maxAttachments` or not in `allowedTypes` fire `attachmentRejected`.
- Dictation needs browser speech support or a `dictationSettings.provider`.

## Restrictions

- Not the AI AssistView prompt input; it is separate.
- No JSX component in source.

## Best practices

- Update `status` from your request lifecycle.
- Upload via `attachmentAdd` then `updateAttachment` for progress.
- Destroy on unmount.

## UG vs source

- UG omits many properties (mode, minRows, maxRows, status, submitOnEnter, disabled, readonly, templates); source has them.
- UG `dictationSettings` default `{}` matches source.
