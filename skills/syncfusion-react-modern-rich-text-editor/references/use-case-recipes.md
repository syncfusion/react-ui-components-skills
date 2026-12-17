# Use-Case Recipes for the React Modern Rich Text Editor

Complete, copy-ready React + TypeScript components for the editor configurations people build most often. Each recipe lists the extensions it needs, the toolbar / slash items it uses, the full component, a short "Why this config" list and "Variations". Combine recipes freely: every feature is an extension handle plus its settings object.

## Table of Contents
- [Ground rules for every recipe](#ground-rules-for-every-recipe)
- [1. Minimal comment / chat input](#1-minimal-comment--chat-input)
- [2. Blog / CMS article editor](#2-blog--cms-article-editor)
- [3. Email composer](#3-email-composer)
- [4. Notes / knowledge-base app (Markdown, auto-save)](#4-notes--knowledge-base-app-markdown-auto-save)
- [5. Full document editor](#5-full-document-editor)
- [6. Collaborative review editor (comments, track changes, version history)](#6-collaborative-review-editor-comments-track-changes-version-history)
- [7. Real-time collaborative editor with Yjs](#7-real-time-collaborative-editor-with-yjs)
- [8. AI writing assistant editor](#8-ai-writing-assistant-editor)
- [9. Read-only viewer / edit-preview toggle](#9-read-only-viewer--edit-preview-toggle)
- [10. Form field with validation and reset](#10-form-field-with-validation-and-reset)
- [11. Custom toolbar button, custom slash item, custom command](#11-custom-toolbar-button-custom-slash-item-custom-command)
- [12. Restricted / locked-down editor](#12-restricted--locked-down-editor)
- [13. Localized RTL editor (Arabic)](#13-localized-rtl-editor-arabic)
- [14. Editor inside a modal or tab](#14-editor-inside-a-modal-or-tab)
- [15. Migrating a classic RichTextEditorComponent screen](#15-migrating-a-classic-richtexteditorcomponent-screen)
- [Quick decision table](#quick-decision-table)

## Ground rules for every recipe

- Package: `@syncfusion/ej2-react-richtexteditor-ui` (component `RichTextEditorUIComponent`). Theme, once per app:
  `@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';`
- Features load through `extensions`. Omitting `extensions` (or `[]`) loads `basicExtension` only (bold, italic, underline, strikethrough, formats/headings, quote, link, lists, inline code, horizontal rule; undo/redo is always on). When you pass `extensions`, list **everything** you need - e.g. `[basicExtension, imageExtension]`.
- `standardExtension` = basic + emoji, AI Assist, subscript, superscript, font color, background color, alignment, image, video, audio, table, clear format, lower/upper case, font family, font size, line height, code block, callout, checklist, collapsible, indent/outdent, markdown, slash command, import/export, paste cleanup, counter, resize, source code, full screen, print, find & replace, format painter, mention. **Not** included: `commentsExtension`, `trackChangesExtension`, `versionHistoryExtension`, `collaborationExtension`.
- A preset does **not** change the toolbar. The default toolbar is `Undo, Redo | Bold, Italic, Underline, Strikethrough | Formats, Quote | NumberFormatList, BulletFormatList | Link | HorizontalLine, InlineCode`. Add every other item to `toolbarSettings.items` yourself. An item whose extension is not loaded is dropped with a console warning.
- `valueFormat` defaults to `'json'`. Set `valueFormat="html"` or `"markdown"` (markdown needs `markdownExtension`) whenever you pass or read string content through `value` / `change`.
- `change` fires after `saveInterval` ms of inactivity (default `10000`) or on blur. To read the latest content at any moment use `getHtml()`, `getText()`, `getMarkdown()` or `getDocument()` on the ref - they include edits that have not raised `change` yet.
- Imperative API: `const editorRef = React.useRef<RichTextEditorUIComponent>(null);` then `editorRef.current?.commands().bold().apply()`, `editorRef.current?.ui.print()`, etc. `apply()` returns a `Promise<CommandExecutedEventArgs>`.
- Define settings objects and extension arrays **outside** the component (or memoize them). Treat the editor as **uncontrolled**: pass an initial `value`, then read content through the ref or `change`. Writing `value` back on every change replaces the whole document (and the caret).
- Command hooks are `beforeCommandExecute` / `commandExecuted`.
- `extensions` is read when the editor is created; it is not handled as a runtime property change. To switch feature sets, remount the component (e.g. change its React `key`).

---

## 1. Minimal comment / chat input

**Extensions:** `boldExtension`, `italicExtension`, `linkExtension`, `emojiExtension`, `mentionExtension`, `counterExtension`
**Toolbar:** hidden (`toolbarSettings.enable: false`); text quick toolbar `['Bold', 'Italic', '|', 'Link', 'EmojiPicker']` appears on selection.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, boldExtension, italicExtension, linkExtension, emojiExtension,
    mentionExtension, counterExtension, EditorExtension, BeforeKeyActionEventArgs,
    ToolbarSettingsModel, MentionSettingsModel, CounterSettingsModel, RichTextEditorUIModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [
    boldExtension, italicExtension, linkExtension, emojiExtension, mentionExtension, counterExtension
];

const toolbarSettings: ToolbarSettingsModel = { enable: false };

const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    text: ['Bold', 'Italic', '|', 'Link', 'EmojiPicker']
};

const mentionSettings: MentionSettingsModel = {
    dataSource: [
        { id: 'u1', name: 'Selma Rose' },
        { id: 'u2', name: 'Maria Garcia' },
        { id: 'u3', name: 'Robert Chen' }
    ],
    fields: { text: 'name', value: 'id' }
};

// 500-character hard limit, word counter hidden.
const counterSettings: CounterSettingsModel = {
    characters: { enable: true, limit: 500, autoTrim: true },
    words: { enable: false }
};

interface ChatInputProps { onSend: (html: string, text: string) => void; }

export default function ChatInput({ onSend }: ChatInputProps) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const send = React.useCallback((): void => {
        const editor = editorRef.current;
        if (!editor) { return; }
        const text: string = editor.getText().trim();
        if (!text) { return; }
        onSend(editor.getHtml(), text);
        editor.reset();          // restores the initial (empty) value
        editor.focusIn();
    }, [onSend]);

    // Enter sends, Shift+Enter keeps the default (new line).
    const beforeKeyAction = React.useCallback((args: BeforeKeyActionEventArgs): void => {
        if (args.key === 'Enter' && !args.originalEvent.shiftKey) {
            args.cancel = true;
            send();
        }
    }, [send]);

    return (
        <div className="chat-input">
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                placeholder="Write a message. Type @ to mention someone."
                height={120}
                toolbarSettings={toolbarSettings}
                quickToolbarSettings={quickToolbarSettings}
                mentionSettings={mentionSettings}
                counterSettings={counterSettings}
                beforeKeyAction={beforeKeyAction}
            />
            <button type="button" onClick={send}>Send</button>
        </div>
    );
}
```

**Why this config**
- Loading individual extensions (no preset) keeps headings, lists, quotes and inline code out of chat messages - their keyboard shortcuts and input rules are not even registered.
- `beforeKeyAction` fires for `'Enter' | 'Backspace' | 'Delete'` and is cancelable; `args.originalEvent` is the `KeyboardEvent`, so modifiers decide send vs. new line.
- `reset()` restores the value the editor was created with (empty here), so it doubles as "clear after send".
- `counterSettings.characters.limit` + `autoTrim` enforces the length limit in the editor; validate again on the server.
- `getText()` gives plain text for empty-message checks and notifications; `getHtml()` gives the message body.

**Variations**
- Ctrl/Cmd+Enter to send instead: `if (args.key === 'Enter' && (args.originalEvent.ctrlKey || args.originalEvent.metaKey))`.
- Visible mini toolbar at the bottom: `toolbarSettings = { items: ['Bold', 'Italic', 'Link', 'EmojiPicker'], position: 'Bottom' }`.
- Read mention IDs for notifications with `mentionSettings.mentionInserted`; use `mentionChar` to change the trigger.
- Note: if a mention or emoji popup is open, verify in your app that Enter selects the popup item before your send logic runs (not covered by the docs).

---

## 2. Blog / CMS article editor

**Extensions:** `standardExtension` (images, tables, code blocks, callouts, slash commands, paste cleanup are all in it).
**Toolbar:** `Formats, Bold, Italic, Underline, InlineCode, Link, NumberFormatList, BulletFormatList, Quote, CodeBlock, Callout, Image, Table, HorizontalLine`.
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Blockquote, Table, Image, Info, Warning, Note`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, EditorExtension, ToolbarSettingsModel,
    ImageSettingsModel, CodeBlockSettingsModel, SlashCommandSettingsModel, FileUploadingEventArgs,
    FileUploadFailedEventArgs, ChangeEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [standardExtension];

const toolbarSettings: ToolbarSettingsModel = {
    type: 'Expanded',
    items: [
        'Undo', 'Redo', '|', 'Formats', '|', 'Bold', 'Italic', 'Underline', 'InlineCode', '|',
        'Link', '|', 'NumberFormatList', 'BulletFormatList', '|',
        'Quote', 'CodeBlock', 'Callout', '|', 'Image', 'Table', 'HorizontalLine'
    ]
};

const imageSettings: ImageSettingsModel = {
    uploadUrl: '/api/images/upload',      // POST target
    removeUrl: '/api/images/remove',      // called when an uploaded image is removed/replaced
    imageUrl: '/uploads/',                // base URL used to build src from the returned file name
    allowedTypes: ['.png', '.jpg', '.jpeg', '.webp'],
    maxFileSize: 5 * 1024 * 1024,
    display: 'break'
};

const codeBlockSettings: CodeBlockSettingsModel = {
    defaultLanguage: 'typescript',
    languages: [
        { language: 'plaintext', label: 'Plain text' },
        { language: 'typescript', label: 'TypeScript' },
        { language: 'bash', label: 'Bash' },
        { language: 'json', label: 'JSON' }
    ]
};

const slashCommandSettings: SlashCommandSettingsModel = {
    items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3', 'BulletList', 'NumberedList',
        'Blockquote', 'Table', 'Image', 'Info', 'Warning', 'Note']
};

function getToken(): string { return sessionStorage.getItem('token') || ''; }

interface ArticleEditorProps { articleId: string; initialHtml: string; }

export default function ArticleEditor({ articleId, initialHtml }: ArticleEditorProps) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [dirty, setDirty] = React.useState(false);
    const [saving, setSaving] = React.useState(false);

    const fileUploading = React.useCallback((args: FileUploadingEventArgs): void => {
        args.currentRequest.setRequestHeader('Authorization', 'Bearer ' + getToken());
    }, []);

    const fileUploadFailed = React.useCallback((args: FileUploadFailedEventArgs): void => {
        console.error(args.source + ' upload failed');
    }, []);

    const change = React.useCallback((_args: ChangeEventArgs): void => setDirty(true), []);

    const save = async (): Promise<void> => {
        const html: string = editorRef.current?.getHtml() ?? '';
        setSaving(true);
        try {
            await fetch('/api/articles/' + articleId, {
                method: 'PUT',
                headers: { 'Content-Type': 'application/json', Authorization: 'Bearer ' + getToken() },
                body: JSON.stringify({ html })
            });
            setDirty(false);
        } finally {
            setSaving(false);
        }
    };

    return (
        <div>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                value={initialHtml}
                height={600}
                placeholder="Start writing, or type / for blocks"
                saveInterval={1500}
                toolbarSettings={toolbarSettings}
                imageSettings={imageSettings}
                codeBlockSettings={codeBlockSettings}
                slashCommandSettings={slashCommandSettings}
                fileUploading={fileUploading}
                fileUploadFailed={fileUploadFailed}
                change={change}
            />
            <button type="button" onClick={save} disabled={saving}>
                {saving ? 'Saving...' : dirty ? 'Save' : 'Saved'}
            </button>
        </div>
    );
}
```

**Why this config**
- `standardExtension` already loads image, table, code block, callout, slash command and paste cleanup; only the toolbar and slash lists decide what users see.
- `valueFormat="html"` is required because `value` is an HTML string (the default is `'json'`).
- With `uploadUrl` set, images are POSTed to the server; `imageUrl` + the returned file name becomes the image `src`. Without `uploadUrl`, images are kept as Blob URLs (lost on reload) - never ship that for a CMS.
- `fileUploading` exposes `args.currentRequest` (the `XMLHttpRequest`) for auth headers; `beforeFileUpload` can cancel.
- Save reads `getHtml()` directly, so unsaved edits inside the `saveInterval` window are included. Sanitize HTML on the server before publishing.

**Variations**
- Store the structured document instead: `valueFormat="json"` and save `getDocument()`.
- Prevent losing work: call `editorRef.current?.getHtml()` in a `beforeunload` handler when `dirty`.
- Restrict callout variants in the toolbar: use `'CalloutInfo'`, `'CalloutWarning'`, `'CalloutNote'` instead of `'Callout'`.
- Insert a block programmatically: `editorRef.current?.commands().callout().callout('warning').apply()`.

---

## 3. Email composer

**Extensions:** `basicExtension`, `fontFamilyExtension`, `fontSizeExtension`, `fontColorExtension`, `backgroundColorExtension`, `alignmentExtension`, `imageExtension`, `pasteCleanupExtension`
**Toolbar:** `FontName, FontSize, FontColor, BackgroundColor | Bold, Italic, Underline | Alignment | NumberFormatList, BulletFormatList | Link, Image | custom "insertSignature"`

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, fontFamilyExtension, fontSizeExtension, fontColorExtension,
    backgroundColorExtension, alignmentExtension, imageExtension, pasteCleanupExtension, EditorExtension,
    ToolbarSettingsModel, ImageSettingsModel, PasteCleanupSettingsModel, RichTextEditorUIModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [
    basicExtension, fontFamilyExtension, fontSizeExtension, fontColorExtension, backgroundColorExtension,
    alignmentExtension, imageExtension, pasteCleanupExtension
];

// Email-safe font list.
const fontFamily: RichTextEditorUIModel['fontFamily'] = {
    items: [
        { text: 'Default', value: 'Default' },
        { text: 'Arial', value: 'Arial' },
        { text: 'Georgia', value: 'Georgia' },
        { text: 'Tahoma', value: 'Tahoma' },
        { text: 'Verdana', value: 'Verdana' }
    ]
};

const imageSettings: ImageSettingsModel = {
    saveFormat: 'Base64',                  // embed images as data URIs (no upload server)
    allowedTypes: ['.png', '.jpg', '.jpeg', '.gif'],
    maxFileSize: 1024 * 1024
};

// Keep formatting from Word/Outlook but drop scripts and embeds.
const pasteCleanupSettings: PasteCleanupSettingsModel = {
    keepFormat: true,
    deniedTags: ['script', 'iframe', 'object', 'embed']
};

const SIGNATURE_HTML: string = '<p>Best regards,<br>Alex Morgan<br>Customer Success</p>';

export default function EmailComposer() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [to, setTo] = React.useState('');
    const [subject, setSubject] = React.useState('');

    const toolbarSettings: ToolbarSettingsModel = React.useMemo(() => ({
        items: [
            'FontName', 'FontSize', 'FontColor', 'BackgroundColor', '|',
            'Bold', 'Italic', 'Underline', '|', 'Alignment', '|',
            'NumberFormatList', 'BulletFormatList', '|', 'Link', 'Image', '|',
            { actionId: 'insertSignature', tooltipText: 'Insert signature', text: 'Signature' }
        ],
        itemClicked: (args) => {
            if (args.item && args.item.id === 'insertSignature') {
                editorRef.current?.commands().insertContent().content(SIGNATURE_HTML).apply();
            }
        }
    }), []);

    const send = async (): Promise<void> => {
        const editor = editorRef.current;
        if (!editor || !editor.getText().trim()) { return; }
        await fetch('/api/mail/send', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ to, subject, html: editor.getHtml(), text: editor.getText() })
        });
    };

    return (
        <div className="composer">
            <input placeholder="To" value={to} onChange={(e) => setTo(e.target.value)} />
            <input placeholder="Subject" value={subject} onChange={(e) => setSubject(e.target.value)} />
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                value={'<p></p>' + SIGNATURE_HTML}
                height={400}
                toolbarSettings={toolbarSettings}
                fontFamily={fontFamily}
                imageSettings={imageSettings}
                pasteCleanupSettings={pasteCleanupSettings}
            />
            <button type="button" onClick={send}>Send</button>
        </div>
    );
}
```

**Why this config**
- `insertContent().content(html).apply()` inserts HTML at the cursor; it is the API for signatures, templates and snippets.
- Custom toolbar items are objects with `actionId`; the editor uses `actionId` as the item `id` when you don't set one, so `toolbarSettings.itemClicked` matches on `args.item.id`.
- `imageSettings.saveFormat: 'Base64'` embeds images without a server (default is `'Blob'`, which produces object URLs that are useless in an email).
- Send both `getHtml()` and `getText()` so the mail service can build a multipart (HTML + plain text) message.
- `toolbarSettings` is memoized because `itemClicked` closes over the ref.

**Variations**
- Inline styles for email clients: `ui.importExport.getHtmlWithInlineStyles()` exists in source but is marked `@private` and is not in the UG; treat it as unsupported and inline CSS on the server instead.
- Templates dropdown: add several custom items (`actionId: 'tplWelcome'`, `'tplFollowUp'`) and switch on `args.item.id`.
- Limit colors: `fontColor` / `backgroundColor` properties configure the color picker (see the font-and-color reference).
- Reply mode: set `value` to `'<p></p><blockquote>' + originalHtml + '</blockquote>'`.

---

## 4. Notes / knowledge-base app (Markdown, auto-save)

**Extensions:** `basicExtension`, `checklistExtension`, `collapsibleExtension`, `markdownExtension`, `slashCommandExtension`, `emojiExtension`
**Toolbar:** `Formats, Bold, Italic, InlineCode, Link, BulletFormatList, NumberFormatList, Checklist, Collapsible, Quote, HorizontalLine`
**Slash items:** `Paragraph, Heading 1-3, BulletList, NumberedList, Checklist, Blockquote, Collapsible Paragraph, Collapsible Heading 2, Emoji`

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, checklistExtension, collapsibleExtension, markdownExtension,
    slashCommandExtension, emojiExtension, EditorExtension, ToolbarSettingsModel, SlashCommandSettingsModel,
    ChangeEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [
    basicExtension, checklistExtension, collapsibleExtension, markdownExtension, slashCommandExtension, emojiExtension
];

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'InlineCode', 'Link', '|',
        'BulletFormatList', 'NumberFormatList', 'Checklist', '|', 'Collapsible', 'Quote', 'HorizontalLine']
};

const slashCommandSettings: SlashCommandSettingsModel = {
    items: ['Paragraph', 'Heading 1', 'Heading 2', 'Heading 3', 'BulletList', 'NumberedList', 'Checklist',
        'Blockquote', 'Collapsible Paragraph', 'Collapsible Heading 2', 'Emoji']
};

const listSettings = { checklistType: 'Circle' as const };

interface NoteEditorProps { noteId: string; }

export default function NoteEditor({ noteId }: NoteEditorProps) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const storageKey: string = 'note:' + noteId;
    // Read once per mount; the editor is uncontrolled afterwards.
    const [initial] = React.useState<string>(() => localStorage.getItem(storageKey) ?? '# Untitled\n\n');
    const [savedAt, setSavedAt] = React.useState<Date | null>(null);

    const change = React.useCallback((args: ChangeEventArgs): void => {
        localStorage.setItem(storageKey, args.value as string);   // markdown string
        setSavedAt(new Date());
    }, [storageKey]);

    // Flush edits still inside the saveInterval window when the tab closes.
    React.useEffect(() => {
        const flush = (): void => {
            const md: string | undefined = editorRef.current?.getMarkdown();
            if (md !== undefined) { localStorage.setItem(storageKey, md); }
        };
        window.addEventListener('beforeunload', flush);
        return () => { flush(); window.removeEventListener('beforeunload', flush); };
    }, [storageKey]);

    return (
        <div>
            <RichTextEditorUIComponent
                key={noteId}                      // new note => new editor instance
                ref={editorRef}
                extensions={extensions}
                valueFormat="markdown"
                value={initial}
                saveInterval={1000}
                height="calc(100vh - 80px)"
                placeholder="Type / for commands"
                toolbarSettings={toolbarSettings}
                slashCommandSettings={slashCommandSettings}
                listSettings={listSettings}
                change={change}
            />
            <small>{savedAt ? 'Saved ' + savedAt.toLocaleTimeString() : 'Not saved yet'}</small>
        </div>
    );
}
```

**Why this config**
- `valueFormat="markdown"` requires `markdownExtension`; `change` then delivers `args.value` as a Markdown string and `getMarkdown()` returns the same.
- `saveInterval={1000}` makes `change` fire one second after typing stops (default is 10 s); blur flushes immediately; `beforeunload` covers the rest.
- Slash items only appear when their extension is loaded: `Checklist` needs `checklistExtension`, `Collapsible ...` needs `collapsibleExtension`, `Emoji` needs `emojiExtension`.
- `key={noteId}` remounts the editor when switching notes, so each note gets its own initial value and undo history.

**Variations**
- Note: Markdown has no standard syntax for collapsible blocks; confirm in your app that collapsible sections round-trip through `getMarkdown()` before relying on it. If not, store `getDocument()` JSON instead (`valueFormat="json"`), which keeps every node.
- Server sync: debounce a `fetch` in `change` instead of (or besides) localStorage.
- Built-in persistence instead of manual code: `enablePersistence={true}` with a stable `id` keeps the value across reloads.
- Add tables / code blocks: append `tableExtension`, `codeBlockExtension` and their `Table` / `CodeBlock` items.

---

## 5. Full document editor

**Extensions:** `standardExtension` (covers everything below, including print, find & replace, source code, full screen, counter, import/export).
**Toolbar:** MultiRow with every major group, plus `ImportWord`, `ExportWord`, `ExportPDF`, `Print`, `FindReplace`, `SourceCode`, `FullScreen`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, EditorExtension, ToolbarSettingsModel,
    ImportExportSettingsModel, ImageSettingsModel, ExportingEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [standardExtension];

const toolbarSettings: ToolbarSettingsModel = {
    type: 'MultiRow',
    items: [
        'Undo', 'Redo', '|', 'Formats', 'FontName', 'FontSize', 'LineHeight', '|',
        'Bold', 'Italic', 'Underline', 'Strikethrough', 'Subscript', 'Superscript', 'InlineCode', '|',
        'FontColor', 'BackgroundColor', 'FormatPainter', 'ClearFormat', '|',
        'Alignment', 'Indent', 'Outdent', '|', 'NumberFormatList', 'BulletFormatList', 'Checklist', '|',
        'Link', 'Image', 'Video', 'Audio', 'Table', '|', 'CodeBlock', 'Quote', 'Callout', 'HorizontalLine', '|',
        'ImportWord', 'ExportWord', 'ExportPDF', 'Print', '|', 'FindReplace', 'SourceCode', 'FullScreen'
    ]
};

const importExportSettings: ImportExportSettingsModel = {
    importWord: { serviceUrl: 'https://example.com/api/document/import' },
    exportWord: { serviceUrl: 'https://example.com/api/document/exportword', fileName: 'Report.docx' },
    exportPDF: { serviceUrl: 'https://example.com/api/document/exportpdf', fileName: 'Report.pdf' }
};

const imageSettings: ImageSettingsModel = { uploadUrl: '/api/images/upload', imageUrl: '/uploads/' };

const documentExporting = (args: ExportingEventArgs): void => {
    // Word / PDF export request: add an auth header.
    args.currentRequest = [{ Authorization: 'Bearer ' + (sessionStorage.getItem('token') || '') }];
};

export default function DocumentEditor() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [counts, setCounts] = React.useState('');

    const showCounts = (): void => {
        const counter = editorRef.current?.ui.counter;
        if (counter) { setCounts(counter.getWordCount() + ' words, ' + counter.getCharacterCount() + ' characters'); }
    };

    return (
        <div>
            <div className="app-actions">
                <button onClick={() => editorRef.current?.ui.importExport?.exportPdf()}>Download PDF</button>
                <button onClick={() => editorRef.current?.ui.print()}>Print</button>
                <button onClick={() => editorRef.current?.ui.fullScreen?.toggle()}>Full screen</button>
                <button onClick={() => editorRef.current?.ui.sourceCode?.toggle()}>HTML source</button>
                <button onClick={showCounts}>Count</button> <span>{counts}</span>
            </div>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                value="<h1>Quarterly report</h1><p>Start typing...</p>"
                height={720}
                fullScreenMode="document"
                toolbarSettings={toolbarSettings}
                importExportSettings={importExportSettings}
                imageSettings={imageSettings}
                documentExporting={documentExporting}
            />
        </div>
    );
}
```

**Why this config**
- `type: 'MultiRow'` wraps a long toolbar instead of hiding items in an overflow menu (`'Auto'` is the default; `'Expanded'` and `'Scrollable'` are the others).
- Word import and Word/PDF export need conversion services (`importExportSettings.*.serviceUrl`); HTML/Markdown import/export (`ImportHTML`, `ExportHTML`, `ImportMarkdown`, `ExportMarkdown`) run in the browser. Use `Import` / `Export` for a single dropdown each.
- `editorRef.current.ui.*` getters (`importExport`, `fullScreen`, `sourceCode`, `counter`) return `undefined` when their extension isn't loaded - use `?.`. `ui.print()` throws if `printExtension` isn't loaded.
- `counterExtension` (in the standard preset) shows word/character counts in the footer automatically.
- `fullScreenMode`: `'fullView'` or `'document'`.

**Variations**
- Cancel or log Word import: `wordImporting` (set `args.cancel = true`); add form fields to exports with `args.customFormData`.
- Paged look: combine with `cssClass` and your own CSS for the content area.
- Smaller bundle: replace `standardExtension` with the exact list (`basicExtension, tableExtension, imageExtension, importExportExtension, printExtension, findReplaceExtension, sourceCodeExtension, fullScreenExtension, counterExtension, ...`).
- Find & replace programmatically is not exposed as a command; use the `FindReplace` toolbar item (shortcut configurable via `keyBindings`).

---

## 6. Collaborative review editor (comments, track changes, version history)

**Extensions:** `standardExtension`, `commentsExtension`, `trackChangesExtension`, `versionHistoryExtension` (the three review extensions are opt-in).
**Toolbar:** `AddComment`, `ViewComments`, `TrackChanges`, `VersionHistory`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, commentsExtension, trackChangesExtension,
    versionHistoryExtension, IndexedDbCommentProvider, IndexedDbVersionHistoryStorage, EditorExtension,
    ToolbarSettingsModel, CommentSettingsModel, TrackChangesSettingsModel, VersionHistorySettingsModel,
    MentionSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [
    standardExtension, commentsExtension, trackChangesExtension, versionHistoryExtension
];

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'Underline', '|', 'BulletFormatList',
        'NumberFormatList', 'Link', 'Table', '|', 'AddComment', 'ViewComments', 'TrackChanges', 'VersionHistory']
};

interface AppUser { id: string; name: string; color: string; role: 'author' | 'reviewer'; }
interface ReviewEditorProps { documentId: string; user: AppUser; team: AppUser[]; initialHtml: string; }

export default function ReviewEditor({ documentId, user, team, initialHtml }: ReviewEditorProps) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    // One identity, passed to every review feature. Memoized: these are read when the editor is created.
    const commentSettings: CommentSettingsModel = React.useMemo(() => ({
        user: { id: user.id, name: user.name },
        documentId,
        provider: new IndexedDbCommentProvider('review-app'),   // replace with a server CommentProvider in production
        canPerform: (action, actor) => action === 'create' || actor.id === user.id || user.role === 'reviewer',
        commentChange: (args) => console.log('comment', args.action, args.threadId)
    }), [documentId, user]);

    const trackChangesSettings: TrackChangesSettingsModel = React.useMemo(() => ({
        user: { id: user.id, name: user.name, color: user.color },
        canResolve: () => user.role === 'reviewer',
        changeResolved: (args) => console.log(args.action, args.resolvedIds)
    }), [user]);

    const versionHistorySettings: VersionHistorySettingsModel = React.useMemo(() => ({
        storage: new IndexedDbVersionHistoryStorage('review-app'),
        documentId,
        user: { id: user.id, name: user.name },
        autoSnapshot: { enable: true, debounceMs: 5000 },
        retention: { enable: true, maxCount: 100 },
        canPerform: (action) => action !== 'delete' || user.role === 'reviewer'
    }), [documentId, user]);

    // Author names / avatars in comments and changes can also come from the mention data source.
    const mentionSettings: MentionSettingsModel = React.useMemo(() => ({
        dataSource: team.map((m) => ({ id: m.id, name: m.name, color: m.color })),
        fields: { text: 'name', value: 'id', color: 'color' }
    }), [team]);

    const created = React.useCallback((): void => {
        // Authors start in suggesting mode.
        if (user.role === 'author') { editorRef.current?.ui.trackChanges?.enableTrackChanges(); }
    }, [user.role]);

    return (
        <div>
            <div className="review-actions">
                <button onClick={() => editorRef.current?.ui.trackChanges?.acceptAllTrackedChanges()}>Accept all</button>
                <button onClick={() => editorRef.current?.ui.trackChanges?.rejectAllTrackedChanges()}>Discard all</button>
                <button onClick={() => editorRef.current?.ui.versionHistory?.createVersion({ name: 'Review round' })}>
                    Save version
                </button>
            </div>
            <RichTextEditorUIComponent
                key={documentId + ':' + user.id}
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                value={initialHtml}
                height={700}
                toolbarSettings={toolbarSettings}
                commentSettings={commentSettings}
                trackChangesSettings={trackChangesSettings}
                versionHistorySettings={versionHistorySettings}
                mentionSettings={mentionSettings}
                created={created}
            />
        </div>
    );
}
```

**Why this config**
- Comments, track changes and version history are never part of a preset; add each extension and its toolbar item(s).
- Each feature has its own `user` (`commentSettings.user`, `trackChangesSettings.user`, `versionHistorySettings.user`); use the same stable app user ID everywhere. Comment changes are refused when `commentSettings.user` is not set.
- `commentSettings.canPerform(action, actor)` (`'create' | 'edit' | 'delete' | 'resolve' | 'reopen'`), `trackChangesSettings.canResolve(change, action)` and `versionHistorySettings.canPerform(action)` implement roles.
- Track changes starts off; users toggle it from the `TrackChanges` menu (Ctrl+Shift+Y) or you call `ui.trackChanges.enableTrackChanges()` (here in `created`).
- `IndexedDbCommentProvider` / `IndexedDbVersionHistoryStorage` keep data in one browser profile only. For multi-user review implement a `CommentProvider` against your server and use `RemoteVersionHistoryStorage`.

**Variations**
- Programmatic comments: `editorRef.current?.ui.comment?.addThread({ format: 'text', value: 'Please check this figure.' })` (selection is the anchor), `resolve(threadId)`, `getThreads('open')`.
- Read-only reviewers who may still comment: not covered by docs - comment changes are refused when the editor is read-only, so keep `readOnly` off and use `canPerform` / `beforeCommandExecute` instead.
- Changes panel: `ui.trackChanges.showChangesPanel()`; versions panel: `ui.versionHistory.showPanel()`.
- Live co-editing: add recipe 7 (`collaborationExtension`); then use `RemoteVersionHistoryStorage` (browser-only storage is rejected in collaborative mode).

---

## 7. Real-time collaborative editor with Yjs

**Extensions:** `standardExtension`, `collaborationExtension` (opt-in). Requires `npm install yjs y-websocket` (Yjs `>=13.5.38 <14`) and a y-websocket (or other provider) server.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, collaborationExtension, EditorExtension,
    CollaborationSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

const extensions: EditorExtension[] = [standardExtension, collaborationExtension];

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'Underline', '|',
        'BulletFormatList', 'NumberFormatList', 'Checklist', '|', 'Link', 'Image', 'Table']
};

interface CollabEditorProps { room: string; user: { id: string; name: string; color: string }; }

export default function CollabEditor({ room, user }: CollabEditorProps) {
    const [settings, setSettings] = React.useState<CollaborationSettingsModel | null>(null);

    // Create the Yjs doc + provider per room; destroy them on unmount/room change (StrictMode safe).
    React.useEffect(() => {
        const doc: Y.Doc = new Y.Doc();
        const provider: WebsocketProvider = new WebsocketProvider('wss://example.com/collab', room, doc);
        setSettings({
            yjs: Y,
            fragment: doc.getXmlFragment('prosemirror'),   // same name on every client
            awareness: provider.awareness,
            cursor: { user: { id: user.id, name: user.name, color: user.color } },
            avatarPosition: 'Right',
            maxVisibleUsers: 4,
            synced: new Promise<void>((resolve) => provider.once('sync', () => resolve()))
        });
        return () => {
            setSettings(null);
            provider.destroy();
            doc.destroy();
        };
    }, [room, user.id, user.name, user.color]);

    if (!settings) { return <div>Connecting...</div>; }

    return (
        <RichTextEditorUIComponent
            key={room}
            extensions={extensions}
            collaborationSettings={settings}
            toolbarSettings={toolbarSettings}
            height={600}
        />
    );
}
```

**Why this config**
- `collaborationSettings` must exist when the editor is created, so the editor renders only after the Yjs doc/provider are ready; `key={room}` gives each room a fresh instance.
- Do **not** pass `value` - the shared Yjs fragment is the source of truth. Persist content on the Yjs server side.
- `awareness` + `cursor.user` drive remote cursors and the collaborators bar (`avatarPosition`: `'Left' | 'Center' | 'Right'`; `maxVisibleUsers` default 3).
- Every client must load the **same extensions**, server URL, room name and `fragment` name; a client with fewer extensions becomes read-only and stops syncing.
- Undo/redo only affect the local user's edits.

**Variations**
- Shared comments: add `commentsExtension`, set `collaborationSettings.comments: true` and **don't** set `commentSettings.provider` (a provider takes precedence and disables Yjs sharing). `synced` must resolve before comments can change.
- Track changes: add `trackChangesExtension`; pending changes sync with the content, nothing else to configure.
- Version history: add `versionHistoryExtension` with `new OfflineQueueVersionHistoryStorage({ remote: new RemoteVersionHistoryStorage({ baseUrl: '/api/history' }) })` (browser-only storage fails with `operationFailed`, `operation: 'init'`).
- Two copies of Yjs in the bundle cause "fragment comes from another Yjs copy" - dedupe `yjs` in your bundler.

---

## 8. AI writing assistant editor

**Extensions:** `basicExtension`, `aiAssistExtension` (also part of `standardExtension`). Provider classes come from `@syncfusion/ej2-interactive-chat`.
**Toolbar:** `AIAssist` (chat panel in the sidebar), `AIQuickActions` (menu of one-click prompts).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, aiAssistExtension, EditorExtension, AIAssistSettingsModel,
    ToolbarSettingsModel, AIPromptSendEventArgs, AIResponseErrorEventArgs, BeforeCommandExecuteEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';
import { AgentOpenAIProvider } from '@syncfusion/ej2-interactive-chat';

const extensions: EditorExtension[] = [basicExtension, aiAssistExtension];

// The URL is YOUR backend route; it adds the API key and forwards to the AI service. Never ship keys to the browser.
const aiAssistSettings: AIAssistSettingsModel = {
    provider: new AgentOpenAIProvider({ url: '/api/ai/chat' }),
    models: [{ id: 'gpt-4o', name: 'GPT-4o' }, { id: 'gpt-4o-mini', name: 'GPT-4o mini' }],
    selectedModel: 'gpt-4o-mini',
    promptPlaceholder: 'Ask AI to write, rewrite or summarize...',
    promptSuggestions: ['Summarize this document', 'Suggest a title', 'Fix grammar and spelling'],
    quickActions: [
        { id: 'improve', text: 'Improve writing', prompt: 'Improve the writing of the text', context: 'Selection' },
        { id: 'tone', text: 'Change tone', items: [
            { id: 'formal', text: 'Formal', prompt: 'Rewrite the text in a formal tone', context: 'Selection' },
            { id: 'friendly', text: 'Friendly', prompt: 'Rewrite the text in a friendly tone', context: 'Selection' }
        ] },
        { separator: true },
        { id: 'summary', text: 'Summarize document', prompt: 'Summarize this document', context: 'Document' }
    ],
    attachmentSettings: { enable: false }
};

const toolbarSettings: ToolbarSettingsModel = {
    items: ['AIQuickActions', 'AIAssist', '|', 'Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', '|',
        'BulletFormatList', 'NumberFormatList', 'Link']
};

const beforeAIPromptSend = (args: AIPromptSendEventArgs): void => {
    if (args.context.content.length > 20000) { args.cancel = true; }   // guard token cost
};

const aiResponseError = (args: AIResponseErrorEventArgs): void => {
    console.error('AI error', args.code, args.error);
};

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs): void => {
    if (args.command === 'insertAIContent') {
        console.log('Inserting AI response, mode:', args.value.mode);   // 'Insert' | 'Replace'
    }
};

export default function AIEditor() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    return (
        <div>
            <button onClick={() => editorRef.current?.executeAIPrompt('Fix grammar and spelling', 'Selection')}>
                Fix grammar
            </button>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                value="<p>Draft your text here, select it and pick an AI action.</p>"
                height={560}
                aiAssistSettings={aiAssistSettings}
                toolbarSettings={toolbarSettings}
                beforeAIPromptSend={beforeAIPromptSend}
                aiResponseError={aiResponseError}
                beforeCommandExecute={beforeCommandExecute}
            />
        </div>
    );
}
```

**Why this config**
- `aiAssistSettings.provider` is required; without it prompts fail. Point it at your own server route that holds the API key (backend proxy).
- Quick actions use `context`: `'Selection' | 'Document' | 'None' | 'Auto'`; `items` makes a submenu, `{ separator: true }` a divider.
- `executeAIPrompt(prompt, context?)` opens AI Chat and sends a prompt from your own UI (context defaults to `'Auto'`).
- Inserting a response is a normal command (`'insertAIContent'`) - inspect or cancel it in `beforeCommandExecute`; it is undoable.
- `beforeAIPromptSend` (cancelable; `prompt`, `context`, `skill`, `connectors`, `quickAction`) is the place for quotas and PII checks.

**Variations**
- Fully custom backend protocol: pass a `CallbackTransport` subclass from `@syncfusion/ej2-interactive-chat` as `provider`; its callback receives `(req: RunRequest, sink: RunSink)` and streams with `sink.started(id)`, `sink.text(chunk)`, `sink.finish('complete')`, honoring `sink.cancelled` / `sink.onCancel` (pattern from the product demo; see the interactive-chat docs for the full contract).
- Store chat history on your server: `persistenceAdapter` (default stores in local storage; `LocalPersistence` from interactive-chat takes a key).
- Hide history / enable dictation: `enableHistory: false`, `enableSpeechToText: true`.
- Using `standardExtension`? AI Assist is already loaded - still set `aiAssistSettings.provider` and add the two toolbar items.

---

## 9. Read-only viewer / edit-preview toggle

**Extensions:** whatever the content needs to render (content with tables needs `tableExtension`, etc.). Use the same set as the authoring editor, typically `standardExtension`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, EditorExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [standardExtension];

const editToolbar: ToolbarSettingsModel = {
    enable: true,
    items: ['Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', 'Underline', '|', 'Link', 'Image', 'Table']
};
const viewToolbar: ToolbarSettingsModel = { ...editToolbar, enable: false };

export default function ArticleViewer({ html }: { html: string }) {
    const [editing, setEditing] = React.useState(false);
    return (
        <div>
            <button onClick={() => setEditing((e) => !e)}>{editing ? 'Preview' : 'Edit'}</button>
            <RichTextEditorUIComponent
                extensions={extensions}
                valueFormat="html"
                value={html}
                readOnly={!editing}
                toolbarSettings={editing ? editToolbar : viewToolbar}
                cssClass={editing ? '' : 'article-preview'}
            />
        </div>
    );
}
```

**Why this config**
- `readOnly` keeps content selectable/copyable but not editable, and disables toolbar items; it can be toggled at runtime.
- Hiding the toolbar (`toolbarSettings.enable: false`) gives a clean viewer; toggling both props switches modes without remounting, so content and undo history stay.
- `enabled={false}` is different: it disables the whole component (greyed out, not focusable) - use it for "form field disabled", not for previews.
- Load the same extensions as the authoring side; content nodes whose extension isn't loaded are not kept.

**Variations**
- Static rendering without an editor instance: render saved `getHtml()` output into a `div` with `dangerouslySetInnerHTML` after sanitizing it (e.g. DOMPurify) and include the theme's content CSS - cheaper for long lists.
- Pure viewer with no chrome and no quick toolbars: also set `quickToolbarSettings={{ enable: false }}`.
- Read-only for some users, comment-only for others: see recipe 6.

---

## 10. Form field with validation and reset

**Extensions:** `basicExtension`, `counterExtension` (for the length rule).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, counterExtension, EditorExtension, CounterSettingsModel,
    ToolbarSettingsModel, ChangeEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [basicExtension, counterExtension];
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'Underline', '|', 'BulletFormatList', 'NumberFormatList', '|', 'Link']
};
const counterSettings: CounterSettingsModel = { characters: { limit: 2000 }, words: { enable: false } };

export default function FeedbackForm() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [title, setTitle] = React.useState('');
    const [error, setError] = React.useState<string | null>(null);
    const [touched, setTouched] = React.useState(false);

    const validate = (): string | null => {
        const text: string = editorRef.current?.getText().trim() ?? '';
        if (!text) { return 'Description is required.'; }
        if (text.length < 20) { return 'Please write at least 20 characters.'; }
        return null;
    };

    const onSubmit = async (e: React.FormEvent<HTMLFormElement>): Promise<void> => {
        e.preventDefault();
        setTouched(true);
        const message: string | null = validate();
        setError(message);
        if (message) { editorRef.current?.focusIn(); return; }
        await fetch('/api/feedback', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ title, description: editorRef.current!.getHtml() })
        });
        onReset();
    };

    const onReset = (): void => {
        setTitle('');
        setError(null);
        setTouched(false);
        editorRef.current?.reset();        // back to the initial value
    };

    const change = React.useCallback((_args: ChangeEventArgs): void => {
        if (touched) { setError(validate()); }
    }, [touched]);

    return (
        <form onSubmit={onSubmit} onReset={onReset} noValidate>
            <label>Title <input value={title} onChange={(e) => setTitle(e.target.value)} required /></label>
            <label id="desc-label">Description</label>
            <RichTextEditorUIComponent
                ref={editorRef}
                extensions={extensions}
                valueFormat="html"
                saveInterval={500}
                height={250}
                placeholder="Describe the issue"
                htmlAttributes={{ 'aria-labelledby': 'desc-label', 'aria-invalid': String(!!error) }}
                cssClass={error ? 'e-error' : ''}
                toolbarSettings={toolbarSettings}
                counterSettings={counterSettings}
                change={change}
                blur={() => { setTouched(true); setError(validate()); }}
            />
            {error && <div role="alert" className="field-error">{error}</div>}
            <button type="submit">Submit</button>
            <button type="reset">Reset</button>
        </form>
    );
}
```

**Why this config**
- Validate with `getText().trim()`: `getHtml()` of an "empty" editor still contains an empty paragraph.
- Read content at submit time via the ref; it includes edits not yet reported by `change`.
- `reset()` restores the value the editor was created with (or clears it when none was given) - wire it to the form's reset.
- `blur` flushes pending `change` and is the natural "touched" moment.
- `cssClass` / `htmlAttributes` carry error styling and ARIA state.

**Variations**
- Native form POST (no JS submit): `enableFormSupport={true}` + `htmlAttributes={{ name: 'description' }}` renders a hidden `<textarea name="description">` kept in sync on each `change`, and binds the form's native `reset` to the editor. Use `valueFormat="html"` so the submitted value is HTML.
- react-hook-form: keep the editor uncontrolled and register it through `Controller` with `rules={{ validate: () => !!editorRef.current?.getText().trim() || 'Required' }}`, forwarding `change={(a) => field.onChange(a.value)}` and `blur={field.onBlur}`; on `reset()` of the form also call `editorRef.current?.reset()`. Do not feed `field.value` back into `value` on every change.
- Disable while submitting: `enabled={!submitting}` or `readOnly={submitting}`.

---

## 11. Custom toolbar button, custom slash item, custom command

**Extensions:** `standardExtension` (for slash commands) plus a custom extension defined with `editorDefineExtension`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, editorDefineExtension, EditorExtension, ExtensionDefinition,
    Command, CommandContext, ExtensionScope, ToolbarSettingsModel, SlashCommandSettingsModel,
    SlashCommandItemSelectArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const MEETING_TEMPLATE: string =
    '<h2>Meeting notes</h2><p><strong>Date:</strong> </p><h3>Attendees</h3><ul><li><p></p></li></ul>' +
    '<h3>Action items</h3><ul><li><p></p></li></ul>';

// A custom command with its own keyboard shortcut (Mod = Ctrl on Windows/Linux, Cmd on macOS).
const stampExtension: ExtensionDefinition = {
    name: 'timestamp',
    commands: (): Command[] => [{
        name: 'logTimestamp',
        canExecute: (context: CommandContext): boolean => !!context.document,
        execute: (): void => { console.log('Timestamp requested at', new Date().toISOString()); }
    }],
    keyboardShortcuts: function (this: ExtensionScope) {
        const scope: ExtensionScope = this;
        return {
            'Mod-Shift-y': (): boolean => {
                (scope.editor as any).execute('logTimestamp');
                return true;
            }
        };
    }
};

const extensions: EditorExtension[] = [standardExtension, editorDefineExtension(stampExtension)];

export default function TemplateEditor() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const insertTemplate = React.useCallback((): void => {
        editorRef.current?.commands().insertContent().content(MEETING_TEMPLATE).apply();
    }, []);

    const insertDate = React.useCallback((): void => {
        editorRef.current?.commands().insertContent().content(new Date().toLocaleDateString()).apply();
    }, []);

    const toolbarSettings: ToolbarSettingsModel = React.useMemo(() => ({
        items: [
            'Undo', 'Redo', '|', 'Formats', 'Bold', 'Italic', '|',
            { actionId: 'meetingTemplate', text: 'Template', tooltipText: 'Insert meeting template' },
            { actionId: 'insertDate', text: 'Date', tooltipText: 'Insert today\'s date' },
            { actionId: 'h2', text: 'H2', tooltipText: 'Heading 2' }
        ],
        itemClicked: (args) => {
            switch (args.item && args.item.id) {
            case 'meetingTemplate': insertTemplate(); break;
            case 'insertDate': insertDate(); break;
            case 'h2': editorRef.current?.commands().heading2().apply(); break;
            }
        }
    }), [insertTemplate, insertDate]);

    const slashCommandSettings: SlashCommandSettingsModel = React.useMemo(() => ({
        items: ['Paragraph', 'Heading 1', 'Heading 2', 'BulletList', 'Table',
            { text: 'Meeting notes', command: 'meetingTemplate', iconCss: 'e-icons e-description',
                type: 'Templates', description: 'Insert the meeting-notes template' },
            { text: 'Today', command: 'insertDate', iconCss: 'e-icons e-day', type: 'Templates',
                description: 'Insert today\'s date' }
        ],
        itemSelect: (args: SlashCommandItemSelectArgs) => {
            if (args.itemData.command === 'meetingTemplate') { insertTemplate(); }
            if (args.itemData.command === 'insertDate') { insertDate(); }
        }
    }), [insertTemplate, insertDate]);

    return (
        <RichTextEditorUIComponent
            ref={editorRef}
            extensions={extensions}
            valueFormat="html"
            toolbarSettings={toolbarSettings}
            slashCommandSettings={slashCommandSettings}
        />
    );
}
```

**Why this config**
- Custom toolbar items are `{ actionId, text?, tooltipText?, prefixIcon? }` (plus other ej2 toolbar `ItemModel` fields); the item id defaults to `actionId`; `toolbarSettings.itemClicked` reports clicks (it cannot cancel built-in items - use `beforeCommandExecute` for that).
- Custom slash items are `{ text, command, iconCss, type, description? }`; handle them in `slashCommandSettings.itemSelect` via `args.itemData.command` (`args.cancel` is available).
- `commands()` builders cover built-ins: `heading1()`-`heading4()`, `paragraph()`, `bold()`, `link().url(...).text(...)`, `fontColor().color('#d00')`, `setTextAlign().align('center')`, `table().insertTable({...})`, `insertContent().content(...)`, etc. Always end with `.apply()`.
- Custom commands, nodes, marks, input rules and shortcuts come from `editorDefineExtension(def)`; custom UI (DOM widgets) from `editorDefineUIExtension(...)`.

**Variations**
- Custom items in quick toolbars: add the same `{ actionId, ... }` objects to `quickToolbarSettings.text`, `link`, `image`, `table`, `video`, `audio`. Note: the docs show how to add them but not a click event for quick-toolbar custom items; verify the click wiring in your version (`toolbarSettings.itemClicked` is raised by the main toolbar renderer).
- Enable/disable a custom item at runtime: `editorRef.current?.updateToolbarItems([{ action: 'disable', itemId: 'meetingTemplate' }])` (`'add' | 'remove' | 'show' | 'hide' | 'enable' | 'disable'`).
- Reflect formatting state on your own buttons: `toolbarSettings.updatedToolbarStatus` gives `activeMarks`, `blockFormats`, `styles`.
- Rebind built-in shortcuts: `keyBindings` property (see keyboard-shortcuts reference).

---

## 12. Restricted / locked-down editor

**Extensions (allow-list):** `boldExtension`, `italicExtension`, `underlineExtension`, `linkExtension`, `listExtension`, `pasteCleanupExtension` - nothing else is loaded, so nothing else can be created by shortcuts, input rules or paste.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, boldExtension, italicExtension, underlineExtension, linkExtension, listExtension,
    pasteCleanupExtension, EditorExtension, ToolbarSettingsModel, PasteCleanupSettingsModel, LinkSettingsModel,
    InteractionSettingsModel, BeforeCommandExecuteEventArgs, RichTextEditorUIModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [
    boldExtension, italicExtension, underlineExtension, linkExtension, listExtension, pasteCleanupExtension
];

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|', 'BulletList', 'NumberedList', '|', 'Link'],
    enableFloating: false
};

// Paste as plain text and strip dangerous tags/attributes.
const pasteCleanupSettings: PasteCleanupSettingsModel = {
    plainText: true,
    deniedTags: ['script', 'iframe', 'object', 'embed', 'style'],
    deniedAttrs: ['style', 'class', 'id', 'onclick', 'onerror']
};

// Only https and mailto links; https is prefixed when the user types "example.com".
const linkSettings: LinkSettingsModel = {
    allowedProtocols: ['https', 'mailto'],
    defaultProtocol: 'https',
    autoPrependProtocol: true,
    defaultTarget: '_blank'
};

// Keep only these inline CSS properties in value / insertContent / paste.
const allowedCssProperties: string[] = ['text-align'];

const interactionSettings: InteractionSettingsModel = { enableAutoFormat: false, enableTabKeyIndent: false };

const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = { link: ['Open', 'Edit', 'Remove'] };

// Last line of defense: block anything not on the allow-list, whatever its source.
const ALLOWED_COMMANDS: string[] = ['bold', 'italic', 'underline', 'link', 'bulletList', 'numberedList', 'undo', 'redo'];
const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs): void => {
    if (args.source !== 'api' && ALLOWED_COMMANDS.indexOf(args.command) === -1) {
        console.warn('Blocked command', args.command, 'from', args.source);
        args.cancel = true;
    }
};

export default function RestrictedEditor() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            valueFormat="html"
            toolbarSettings={toolbarSettings}
            quickToolbarSettings={quickToolbarSettings}
            pasteCleanupSettings={pasteCleanupSettings}
            linkSettings={linkSettings}
            allowedCssProperties={allowedCssProperties}
            interactionSettings={interactionSettings}
            beforeCommandExecute={beforeCommandExecute}
        />
    );
}
```

**Why this config**
- The extension list is the real allow-list: a feature whose extension isn't loaded has no toolbar item, no shortcut, no input rule, and its nodes are dropped from loaded/pasted content.
- `pasteCleanupSettings`: `plainText: true` pastes text only; `keepFormat: false` keeps structure but drops styling; `deniedTags` / `deniedAttrs` strip specific markup; `prompt: true` asks the user each time. Paste cleanup requires `pasteCleanupExtension`.
- `allowedCssProperties` replaces the default CSS allow-list for `value`, `insertContent()` and paste; `[]` keeps only `list-style-type` / `list-style`.
- `linkSettings.allowedProtocols` (default `['http', 'https', 'mailto', 'tel']`) rejects other schemes such as `javascript:`.
- `beforeCommandExecute` sees `command`, `source` (`'toolbar' | 'quickToolbar' | 'keyboard' | 'slashCommand' | 'contextMenu' | 'sidebar' | 'dialog' | 'api' | 'inputRule'`) and can cancel. Note: the exact command names above (`'bulletList'`, `'numberedList'`, `'link'`) should be confirmed by logging `args.command` in `commandExecuted` for your version.

**Variations**
- Restrict uploads: `imageSettings={{ allowedTypes: ['.png'], maxFileSize: 2 * 1024 * 1024, uploadUrl: '/api/upload' }}` (+ `imageExtension`), auth header in `fileUploading`.
- Block drag-and-drop files: `beforeFileDrop` with `args.cancel = true`.
- Disable a single keyboard shortcut: `keyBindings` (see keyboard-shortcuts reference) or cancel in `beforeCommandExecute` when `args.source === 'keyboard'`.
- Always sanitize again on the server; client restrictions are UX, not security.

---

## 13. Localized RTL editor (Arabic)

**Extensions:** any; here `basicExtension`. Uses `L10n` from `@syncfusion/ej2-base` (key `'richtexteditor-ui'`).

```tsx
import * as React from 'react';
import { L10n } from '@syncfusion/ej2-base';
import {
    RichTextEditorUIComponent, basicExtension, EditorExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

// Load once at app start-up. Keys you don't translate fall back to English.
L10n.load({
    'ar': {
        'richtexteditor-ui': {
            undo: 'تراجع',
            redo: 'إعادة',
            bold: 'غامق',
            italic: 'مائل',
            underline: 'تسطير',
            strikethrough: 'يتوسطه خط',
            formats: 'التنسيقات',
            paragraph: 'فقرة',
            blockquote: 'اقتباس',
            link: 'رابط',
            bulletList: 'قائمة نقطية',
            numberedList: 'قائمة مرقمة',
            openLink: 'فتح الرابط',
            editLink: 'تعديل الرابط',
            removeLink: 'إزالة الرابط',
            copyLink: 'نسخ الرابط'
        }
    }
});

const extensions: EditorExtension[] = [basicExtension];
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '|',
        'Formats', 'Quote', '|', 'BulletList', 'NumberedList', '|', 'Link']
};

export default function ArabicEditor() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            locale="ar"
            enableRtl={true}
            placeholder="اكتب هنا..."
            valueFormat="html"
            value="<p>مرحبا بكم في المحرر.</p>"
            toolbarSettings={toolbarSettings}
        />
    );
}
```

**Why this config**
- `enableRtl` mirrors the toolbar, popups and content direction; `locale` selects the translation set loaded with `L10n.load` under `'richtexteditor-ui'`.
- Locale keys are camelCase tooltip/label names (e.g. `undo`, `bold`, `formats`, `bulletList`, `openLink`); slash menu labels use keys like `slashCommandItemHeadingOneText`. See the globalization reference for the full key list.
- `locale` and `enableRtl` can change at runtime; the toolbar and quick toolbars update.
- `placeholder` is not localized automatically - pass the translated string.

**Variations**
- Language switcher: keep `locale`/`enableRtl` in React state (`locale={lang}` `enableRtl={lang === 'ar'}`).
- Mixed-direction content inside an LTR editor: keep `enableRtl={false}` and allow the `direction` CSS property (it is in the default `allowedCssProperties`).
- Load CLDR data separately if you also format dates/numbers with other Syncfusion components.

---

## 14. Editor inside a modal or tab

**Extensions:** `standardExtension` (any). Key settings: `dialogSettings`, `quickToolbarSettings.enableAppendToBody`, `toolbarSettings.enableFloating`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, EditorExtension, DialogSettingsModel, ToolbarSettingsModel,
    RichTextEditorUIModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [standardExtension];

// Editor dialogs (link, image, table, find & replace...) on <body>, above the app modal (z-index 1000 here).
const dialogSettings: DialogSettingsModel = { target: 'body', modalMode: 'Modal', zIndex: 2000 };
// Quick toolbars on <body> so the modal's overflow doesn't clip them.
const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = { enableAppendToBody: true };
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'Underline', '|', 'BulletFormatList', 'NumberFormatList', '|', 'Link', 'Image', 'Table'],
    enableFloating: false        // the toolbar should not stick to the page while the modal body scrolls
};

function EditNoteModal({ html, onSave, onClose }: { html: string; onSave: (h: string) => void; onClose: () => void }) {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    return (
        <div className="modal-backdrop" style={{ position: 'fixed', inset: 0, zIndex: 1000, background: 'rgba(0,0,0,.4)' }}>
            <div role="dialog" aria-modal="true" className="modal" style={{ maxHeight: '80vh', overflow: 'auto' }}>
                <RichTextEditorUIComponent
                    ref={editorRef}
                    extensions={extensions}
                    valueFormat="html"
                    value={html}
                    height={360}
                    dialogSettings={dialogSettings}
                    quickToolbarSettings={quickToolbarSettings}
                    toolbarSettings={toolbarSettings}
                    created={() => editorRef.current?.focusIn()}
                />
                <button onClick={() => onSave(editorRef.current?.getHtml() ?? '')}>Save</button>
                <button onClick={onClose}>Cancel</button>
            </div>
        </div>
    );
}

export default function Page() {
    const [open, setOpen] = React.useState(false);
    const [html, setHtml] = React.useState('<p>Hello</p>');
    return (
        <div>
            <div dangerouslySetInnerHTML={{ __html: html /* sanitize in real apps */ }} />
            <button onClick={() => setOpen(true)}>Edit</button>
            {open && (
                <EditNoteModal
                    html={html}
                    onSave={(h) => { setHtml(h); setOpen(false); }}
                    onClose={() => setOpen(false)}
                />
            )}
        </div>
    );
}
```

**Why this config**
- `dialogSettings.target`: `null` (default) keeps editor dialogs inside the editor, where a small or scrolling modal clips them; `'body'`, a CSS selector or an element moves them. `zIndex` (default `1005`) must exceed your modal's; `modalMode`: `'Auto' | 'Modal' | 'NonModal'`.
- `quickToolbarSettings.enableAppendToBody: true` mounts quick toolbars on `document.body` so `overflow: auto` containers don't clip them.
- Mount the editor when the modal opens (conditional render) and let unmount destroy it; read content through the ref before closing.
- No manual `refresh()` is needed when a hidden container becomes visible: the editor observes its own size (ResizeObserver) and recalculates toolbar overflow.

**Variations**
- Tabs: either render the editor only in the active tab (simplest; save content on tab change via `getHtml()`), or keep it mounted and hidden with CSS so content and undo history survive tab switches.
- Syncfusion `DialogComponent` as the modal: same settings; set the editor `dialogSettings.zIndex` above the dialog's z-index.
- Cancel the editor's own dialogs inside your modal: `beforeDialogOpen` (`args.source` names the feature, `args.cancel = true`); close one from code with `editorRef.current?.closeDialog(DialogType.InsertLink)`.
- Full screen from inside a modal: `fullScreenMode="fullView"` covers the viewport.

---

## 15. Migrating a classic RichTextEditorComponent screen

**Before** (classic `@syncfusion/ej2-react-richtexteditor`):

```tsx
import * as React from 'react';
import {
    RichTextEditorComponent, Inject, Toolbar, Link, Image, HtmlEditor, QuickToolbar, Table, Count
} from '@syncfusion/ej2-react-richtexteditor';

export default function OldEditor() {
    const rteRef = React.useRef<RichTextEditorComponent>(null);
    return (
        <RichTextEditorComponent
            ref={rteRef}
            value="<p>Sample content</p>"
            toolbarSettings={{ items: ['Bold', 'Italic', 'StrikeThrough', '|', 'OrderedList', 'UnorderedList',
                '|', 'CreateLink', 'Image', 'CreateTable', 'Blockquote'] }}
            insertImageSettings={{ saveUrl: '/api/upload', path: '/uploads/' }}
            showCharCount={true}
            maxLength={2000}
            beforeCommandExecute={(args) => console.log('begin', args.command)}
            commandExecuted={(args) => console.log('done', args.command)}
        >
            <Inject services={[Toolbar, Link, Image, HtmlEditor, QuickToolbar, Table, Count]} />
        </RichTextEditorComponent>
    );
}
// rteRef.current.executeCommand('bold');
```

**After** (modern `@syncfusion/ej2-react-richtexteditor-ui`):

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, imageExtension, tableExtension, counterExtension, EditorExtension,
    ToolbarSettingsModel, ImageSettingsModel, CounterSettingsModel, BeforeCommandExecuteEventArgs,
    CommandExecutedEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [basicExtension, imageExtension, tableExtension, counterExtension];
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'Strikethrough', '|', 'NumberedList', 'BulletList', '|', 'Link', 'Image', 'Table', 'Quote']
};
const imageSettings: ImageSettingsModel = { uploadUrl: '/api/upload', imageUrl: '/uploads/' };
const counterSettings: CounterSettingsModel = { characters: { limit: 2000 } };

export default function NewEditor() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    return (
        <RichTextEditorUIComponent
            ref={editorRef}
            extensions={extensions}
            valueFormat="html"
            value="<p>Sample content</p>"
            toolbarSettings={toolbarSettings}
            imageSettings={imageSettings}
            counterSettings={counterSettings}
            beforeCommandExecute={(args: BeforeCommandExecuteEventArgs) => console.log('begin', args.command, args.source)}
            commandExecuted={(args: CommandExecutedEventArgs) => console.log('done', args.command, args.status)}
        />
    );
}
// editorRef.current?.commands().bold().apply();
```

**Why this config / migration checklist**
- Package `@syncfusion/ej2-react-richtexteditor` -> `@syncfusion/ej2-react-richtexteditor-ui`; `RichTextEditorComponent` -> `RichTextEditorUIComponent`; theme path `styles/richtexteditor-ui/index.css`.
- `<Inject services={[...]}/>` -> `extensions={[...]}`; quick toolbars and HTML editing are built in (no `QuickToolbar`/`HtmlEditor` modules).
- Toolbar names: `StrikeThrough`->`Strikethrough`, `SubScript`->`Subscript`, `SuperScript`->`Superscript`, `CreateLink`->`Link`, `CreateTable`->`Table`, `Blockquote`->`Quote`, `Alignments`->`Alignment`, `OrderedList`->`NumberedList`, `UnorderedList`->`BulletList`.
- Properties: `insertImageSettings` -> `imageSettings` (`saveUrl`->`uploadUrl`, `path`->`imageUrl`); `showCharCount`/`maxLength` -> `counterExtension` + `counterSettings`; `slashMenuSettings` -> `slashCommandSettings`; `enableTabKey` -> `interactionSettings.enableTabKeyIndent`; Word/PDF import/export -> `importExportExtension` + `importExportSettings`.
- Events: `beforeCommandExecute` (cancel with `args.cancel`), `commandExecuted`; `change` now fires after `saveInterval` or on blur. Commands: `executeCommand('bold')` -> `commands().bold().apply()`.
- `valueFormat` defaults to `'json'` - set `"html"` to keep passing HTML strings. Content in the host element is not loaded. HTML the loaded extensions don't support is not kept.

**Variations / not available**
- Not part of the modern editor: iframe mode, inline (toolbar-less popup) editing mode, the Markdown editor *mode* (use `valueFormat="markdown"` + `markdownExtension`), File Manager, `quickToolbarSettings.showOnRightClick`.
- Table quick toolbar renames: `TableRows`->`Row`, `TableColumns`->`Column`, `BackgroundColor`->`CellBackgroundColor`, `Alignments`->`Align`, `TableCellVerticalAlign`->`VerticalAlign`, `TableRemove`->`Remove`, `TableEditProperties`->`TableProperties`, `TableCellProperties`->`CellProperties`; `TableHeader` became switches inside `Row`/`Column`.
- Want "everything like before"? Use `extensions={[standardExtension]}` and list the toolbar items you had.

---

## Quick decision table

| Requirement | Extension(s) | Toolbar / slash item | Setting / API |
| --- | --- | --- | --- |
| Images (server upload) | `imageExtension` | `Image` / slash `Image` | `imageSettings.uploadUrl`, `imageUrl`; `fileUploading` for headers |
| Images embedded | `imageExtension` | `Image` | `imageSettings.saveFormat: 'Base64'` |
| Tables | `tableExtension` | `Table` / slash `Table` | `tableSettings`; `commands().table().insertTable({...})` |
| Code blocks | `codeBlockExtension` | `CodeBlock` | `codeBlockSettings.languages`, `defaultLanguage` |
| Callouts | `calloutExtension` | `Callout`, `CalloutInfo`... / slash `Info`, `Warning`, `Error`, `Success`, `Note` | `commands().callout().callout('info')` |
| Checklists | `checklistExtension` | `Checklist` / slash `Checklist` | `listSettings.checklistType` |
| Collapsible | `collapsibleExtension` | `Collapsible` / slash `Collapsible ...` | `commands().collapsible()` |
| Slash menu | `slashCommandExtension` | type `/` | `slashCommandSettings.items`, `itemSelect` |
| Mentions | `mentionExtension` | type `@` | `mentionSettings.dataSource`, `fields` |
| Emoji | `emojiExtension` | `EmojiPicker` / slash `Emoji` | `emojiSettings` |
| Word/char count, limits | `counterExtension` | footer | `counterSettings.characters/words.limit` |
| Markdown value | `markdownExtension` | - | `valueFormat="markdown"`, `getMarkdown()` |
| Import/export | `importExportExtension` | `Import`, `Export`, `ImportWord`, `ExportPDF`... | `importExportSettings`; `ui.importExport.exportPdf()` |
| Print | `printExtension` | `Print` | `ui.print()` |
| Find & replace | `findReplaceExtension` | `FindReplace` | - |
| Source view | `sourceCodeExtension` | `SourceCode` | `ui.sourceCode.toggle()` |
| Full screen | `fullScreenExtension` | `FullScreen` | `fullScreenMode`; `ui.fullScreen.toggle()` |
| Paste control | `pasteCleanupExtension` | - | `pasteCleanupSettings` |
| Comments | `commentsExtension` (opt-in) | `AddComment`, `ViewComments` | `commentSettings.user`, `provider`; `ui.comment` |
| Track changes | `trackChangesExtension` (opt-in) | `TrackChanges` | `trackChangesSettings.user`; `ui.trackChanges` |
| Version history | `versionHistoryExtension` (opt-in) | `VersionHistory` | `versionHistorySettings.storage`; `ui.versionHistory` |
| Real-time co-editing | `collaborationExtension` (opt-in) | - | `collaborationSettings.yjs`, `fragment`, `awareness` |
| AI | `aiAssistExtension` | `AIAssist`, `AIQuickActions` | `aiAssistSettings.provider`; `executeAIPrompt()` |
| Enter-to-send | any | - | `beforeKeyAction` (`args.key === 'Enter'`, `args.cancel`) |
| Block/inspect commands | any | - | `beforeCommandExecute` / `commandExecuted` |
| Custom button | any | `{ actionId, ... }` | `toolbarSettings.itemClicked` |
| Read-only | any | - | `readOnly`, `toolbarSettings.enable: false` |
| Form post / reset | any | - | `enableFormSupport`, `htmlAttributes.name`, `reset()` |
| RTL / language | any | - | `enableRtl`, `locale` + `L10n.load({ xx: { 'richtexteditor-ui': {...} } })` |
| Modal / clipped popups | any | - | `dialogSettings.target`, `zIndex`; `quickToolbarSettings.enableAppendToBody` |
