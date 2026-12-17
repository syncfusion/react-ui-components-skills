# Toolbar and Quick Toolbar in React Modern Rich Text Editor

The main toolbar (`toolbarSettings`) and the contextual quick toolbars (`quickToolbarSettings`) of `RichTextEditorUIComponent`.
A toolbar item is shown only when the extension that owns it is loaded through the `extensions` prop; loading an extension
or preset never adds items to the toolbar by itself.

## Table of Contents
- [Toolbar settings](#toolbar-settings)
- [Built-in toolbar items and the extension each needs](#built-in-toolbar-items-and-the-extension-each-needs)
- [Item names from the classic editor that do not exist](#item-names-from-the-classic-editor-that-do-not-exist)
- [Configure toolbar items](#configure-toolbar-items)
- [Toolbar types](#toolbar-types)
- [Position, floating and hiding the toolbar](#position-floating-and-hiding-the-toolbar)
- [Dropdown item lists (Formats, FontName, FontSize, LineHeight)](#dropdown-item-lists-formats-fontname-fontsize-lineheight)
- [Custom toolbar items](#custom-toolbar-items)
- [Handle clicks with itemClicked](#handle-clicks-with-itemclicked)
- [Update toolbar items at runtime: updateToolbarItems()](#update-toolbar-items-at-runtime-updatetoolbaritems)
- [Track formatting state: updatedToolbarStatus](#track-formatting-state-updatedtoolbarstatus)
- [Quick toolbars](#quick-toolbars)
- [Keyboard access](#keyboard-access)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Toolbar settings

`toolbarSettings` (type `ToolbarSettingsModel`, exported from `@syncfusion/ej2-react-richtexteditor-ui`).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` | Renders the toolbar. `false` destroys the toolbar module (see pitfalls). |
| `items` | `ToolbarItem[]` | `['Undo', 'Redo', '\|', 'Bold', 'Italic', 'Underline', 'Strikethrough', '\|', 'Formats', 'Quote', '\|', 'NumberFormatList', 'BulletFormatList', '\|', 'Link', '\|', 'HorizontalLine', 'InlineCode']` | Items in order. `'\|'` is a separator. |
| `type` | `ToolbarType` = `'Auto' \| 'Expanded' \| 'MultiRow' \| 'Scrollable'` | `'Auto'` | Overflow behavior. |
| `position` | `ToolbarPosition` = `'Top' \| 'Bottom'` | `'Top'` | Toolbar above or below the content. |
| `enableFloating` | `boolean` | `true` | Keeps the toolbar visible (sticky) while its scroll parent scrolls. |
| `floatingOffset` | `number` | `0` | Pixels from the top of the viewport while floating (for fixed page headers). |
| `itemClicked` | event `(args: ToolbarItemClickedEventArgs) => void` | - | Raised for every main-toolbar and quick-toolbar item click. |
| `updatedToolbarStatus` | event `(args: UpdatedToolbarStatusEventArgs) => void` | - | Raised after the toolbar state is synced with the current selection. |

`ToolbarItem` is the union `BuiltInToolbarItem | BuiltInToolbarItemConfig | CustomToolbarItem | '|'`:

- Built-in by name: `'Bold'`.
- Built-in with overrides: `{ item: 'Bold', tooltipText: 'Strong' }` (any EJ2 Toolbar `ItemModel` field except `id`).
- Custom item: `{ actionId: 'save', prefixIcon: 'e-icons e-save', tooltipText: 'Save' }`.
- Separator: `'|'`.

The default `items` equal the toolbar items of `basicExtension`, which is what loads when `extensions` is omitted or `[]`.

## Built-in toolbar items and the extension each needs

Every string below is a member of `BuiltInToolbarItem` (`src/richtexteditor-ui/model/toolbar.types.ts`). The extension column comes
from `src/extensions/presets/extension-items.ts`. "basic" = in `basicExtension`; "standard" = in `standardExtension` (which also contains everything in basic).

| Item | Control | Extension handle | In preset |
| --- | --- | --- | --- |
| `Undo`, `Redo` | button | none (always available) | always |
| `Bold`, `Italic`, `Underline`, `Strikethrough` | button | `boldExtension`, `italicExtension`, `underlineExtension`, `strikeThroughExtension` | basic |
| `Subscript`, `Superscript` | button | `subscriptExtension`, `superscriptExtension` | standard |
| `UpperCase`, `LowerCase` | button | `toUpperCaseExtension`, `toLowerCaseExtension` | standard |
| `InlineCode` | button | `inlineCodeExtension` | basic |
| `HorizontalLine` | button | `horizontalRuleExtension` | basic |
| `Formats` | dropdown | `formatsExtension` | basic |
| `Paragraph`, `Heading 1`, `Heading 2`, `Heading 3`, `Heading 4` | button | `formatsExtension` | basic |
| `Quote` | button | `quoteExtension` | basic |
| `NumberedList`, `BulletList` | button | `listExtension` | basic |
| `NumberFormatList`, `BulletFormatList` | split button (list style options) | `listExtension` | basic |
| `Checklist` | button | `checklistExtension` | standard |
| `Link` | button | `linkExtension` | basic |
| `FontName` | dropdown | `fontFamilyExtension` | standard |
| `FontSize` | dropdown | `fontSizeExtension` | standard |
| `LineHeight` | dropdown | `lineHeightExtension` | standard |
| `FontColor`, `BackgroundColor` | color picker | `fontColorExtension`, `backgroundColorExtension` | standard |
| `Alignment` | dropdown | `alignmentExtension` | standard |
| `AlignLeft`, `AlignCenter`, `AlignRight`, `AlignJustify` | button | `alignmentExtension` | standard |
| `Indent`, `Outdent` | button | `indentOutdentExtension` | standard |
| `CodeBlock` | button | `codeBlockExtension` | standard |
| `Callout` | split button | `calloutExtension` | standard |
| `CalloutInfo`, `CalloutSuccess`, `CalloutWarning`, `CalloutError`, `CalloutNote` | button | `calloutExtension` | standard |
| `Collapsible` | dropdown | `collapsibleExtension` | standard |
| `ClearFormat` | button | `clearFormatExtension` | standard |
| `FormatPainter` | button | `formatPainterExtension` | standard |
| `Image` | button | `imageExtension` | standard |
| `Video` | button | `videoExtension` | standard |
| `Audio` | button | `audioExtension` | standard |
| `Table` | button | `tableExtension` | standard |
| `EmojiPicker` | button | `emojiExtension` | standard |
| `Import`, `Export` | dropdown | `importExportExtension` | standard |
| `ImportWord`, `ImportHTML`, `ImportMarkdown` | button | `importExportExtension` | standard |
| `ExportWord`, `ExportPDF`, `ExportHTML`, `ExportMarkdown` | button | `importExportExtension` | standard |
| `Print` | button | `printExtension` | standard |
| `SourceCode` | button | `sourceCodeExtension` | standard |
| `FullScreen` | button | `fullScreenExtension` | standard |
| `FindReplace` | button | `findReplaceExtension` | standard |
| `AIAssist` | button | `aiAssistExtension` (configure `aiAssistSettings`) | standard |
| `AIQuickActions` | dropdown | `aiAssistExtension` | standard |
| `AddComment`, `ViewComments` | button | `commentsExtension` | opt-in only |
| `TrackChanges` | dropdown | `trackChangesExtension` | opt-in only |
| `VersionHistory` | split button | `versionHistoryExtension` | opt-in only |

Note: `VersionHistory` has no entry in the item-to-extension map, so it is not dropped when `versionHistoryExtension` is missing;
it is rendered but has nothing to drive it. Always load `versionHistoryExtension` when you list it.

Comments, Track Changes, Version History and Collaboration are never in a preset: add `commentsExtension`, `trackChangesExtension`,
`versionHistoryExtension`, `collaborationExtension` to `extensions` yourself.

## Item names from the classic editor that do not exist

Agents trained on the classic `RichTextEditorComponent` often emit these names. They are not valid here:

| Classic name (invalid) | Modern name |
| --- | --- |
| `StrikeThrough` | `Strikethrough` |
| `CreateLink` | `Link` |
| `OrderedList` / `UnorderedList` | `NumberedList` / `BulletList` (or `NumberFormatList` / `BulletFormatList`) |
| `Alignments` | `Alignment` |
| `Blockquote` (toolbar) | `Quote` (`Blockquote` is only a slash command item) |
| `InsertCode` | `CodeBlock` |
| `CreateTable` | `Table` |
| `Audio`/`Video` via `Inject` | `Audio`/`Video` with `audioExtension`/`videoExtension` |
| `'-'` (horizontal separator) | not supported; only `'\|'` |
| `type: 'Expand'` / `'Popup'` | `'Expanded'`; `Popup` is not supported |

## Configure toolbar items

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Undo', 'Redo', '|', 'Bold', 'Italic', 'Underline', '|',
        'Formats', 'FontName', 'FontSize', '|', 'NumberFormatList', 'BulletFormatList', '|', 'Link', 'Image', 'Table']
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[standardExtension]}
            toolbarSettings={toolbarSettings}
        />
    );
}

export default App;
```

Smaller bundle: load only what the items need.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, tableExtension, imageExtension, fontColorExtension,
    ToolbarSettingsModel, EditorExtension
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions: EditorExtension[] = [basicExtension, tableExtension, imageExtension, fontColorExtension];

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', 'FontColor', '|', 'Formats', '|', 'Link', 'Image', 'Table', '|', 'Undo', 'Redo']
};

function App() {
    return <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings} />;
}

export default App;
```

Override a built-in item's look without changing its behavior:

```tsx
const toolbarSettings: ToolbarSettingsModel = {
    items: [{ item: 'Bold', tooltipText: 'Strong text' }, 'Italic', '|', { item: 'Link', text: 'Link', showTextOn: 'Both' }]
};
```

Every item id must be unique. A duplicate (for example `'Bold'` twice, or two custom items with the same `actionId`)
throws `ToolbarInitializationError` and rejects the whole items list.

## Toolbar types

| Type | Behavior |
| --- | --- |
| `'Auto'` (default) | Resolves to `'Expanded'` on desktop and `'Scrollable'` on touch devices. |
| `'Expanded'` | One row; overflow items move into a panel opened by the overflow button. |
| `'MultiRow'` | Wraps items onto as many rows as needed; everything stays visible. |
| `'Scrollable'` | One row that scrolls horizontally. |

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = {
    type: 'MultiRow',
    items: ['Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'FontName', 'FontSize', 'FontColor', 'BackgroundColor', '|',
        'Formats', 'Alignment', 'NumberFormatList', 'BulletFormatList', 'Indent', 'Outdent', '|',
        'Link', 'Image', 'Video', 'Table', '|', 'ClearFormat', 'SourceCode', 'FullScreen', '|', 'Undo', 'Redo']
};

function App() {
    return <RichTextEditorUIComponent extensions={[standardExtension]} toolbarSettings={toolbarSettings} />;
}

export default App;
```

`type` can be changed at runtime (pass a new `toolbarSettings` object); the toolbar re-renders. Invalid values are ignored with a console warning.

## Position, floating and hiding the toolbar

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

// Toolbar below the content (chat / comment box style)
const bottomToolbar: ToolbarSettingsModel = { position: 'Bottom', items: ['Bold', 'Italic', '|', 'Link'] };

// Sticky toolbar under a 64px fixed app header
const stickyToolbar: ToolbarSettingsModel = { enableFloating: true, floatingOffset: 64 };

// No toolbar; keyboard shortcuts, slash commands and the text/image quick toolbars still work
const noToolbar: ToolbarSettingsModel = { enable: false };

function App() {
    return (
        <>
            <RichTextEditorUIComponent toolbarSettings={bottomToolbar} />
            <RichTextEditorUIComponent toolbarSettings={stickyToolbar} height={400} />
            <RichTextEditorUIComponent toolbarSettings={noToolbar} />
        </>
    );
}

export default App;
```

Set `enableFloating: false` to stop the toolbar from sticking while the page scrolls.

## Dropdown item lists (Formats, FontName, FontSize, LineHeight)

These dropdowns are configured by top-level component props, not inside `toolbarSettings`.

| Prop | Sub-properties | Default items |
| --- | --- | --- |
| `format` (`FormatModel`) | `width: string` (null), `items: ToolbarSubItem[]` (`{ id, text, command }`) | Paragraph, Heading 1-4 |
| `fontFamily` | `width: string`, `items: FontFamilyItem[]` (`{ text, value, id?, command? }`) | Default, Arial, Helvetica, Times New Roman, Courier New |
| `fontSize` | `width: string`, `items: FontSizeItem[]` (`{ text, value }`, value with unit e.g. `'14px'`) | Default, 8, 10, 12, 14, 16, 18, 24 |
| `lineHeight` | `supportAllValues: boolean` (false), `items: LineHeightItem[]` | Default, 1, 1.15, 1.5, 2, 2.5, 3 |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = { items: ['FontName', 'FontSize', '|', 'Formats'] };
const fontFamily: RichTextEditorUIModel['fontFamily'] = {
    items: [
        { text: 'Default', value: 'Default' },
        { text: 'Inter', value: 'Inter, sans-serif' },
        { text: 'Georgia', value: 'Georgia, serif' }
    ]
};
const fontSize: RichTextEditorUIModel['fontSize'] = {
    items: [{ text: 'Default', value: 'Default' }, { text: '12', value: '12px' }, { text: '16', value: '16px' }, { text: '20', value: '20px' }]
};

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={[standardExtension]}
            toolbarSettings={toolbarSettings}
            fontFamily={fontFamily}
            fontSize={fontSize}
        />
    );
}

export default App;
```

## Custom toolbar items

A custom item is a `CustomToolbarItem`: an EJ2 Toolbar `ItemModel` plus a required `actionId`.

| Field | Type | Description |
| --- | --- | --- |
| `actionId` | `string` (required) | Identifies the item. Used as its `id` when `id` is not set. |
| `id` | `string` | Optional stable id; if set it is used instead of `actionId` for `itemId` lookups. |
| `text`, `prefixIcon`, `suffixIcon`, `tooltipText`, `cssClass`, `showTextOn`, `align`, `overflow`, `disabled`, `visible`, `width`, `htmlAttributes`, `template` | EJ2 `ItemModel` fields | Passed to the underlying EJ2 Toolbar as-is. |
| `windowsShortcutText`, `macShortcutText` | `string` | Declared in the type. Note: not read by the renderer in the current source; put the hint in `tooltipText`. |

The editor does not attach any behavior to a custom item. Handle the click in `toolbarSettings.itemClicked`.

`template` takes an EJ2 template (an HTML string or a CSS selector string), not JSX:

```tsx
const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', '|',
        { actionId: 'wordGoal', template: '<span class="word-goal">Goal: 500 words</span>' }]
};
```

## Handle clicks with itemClicked

Arguments (`ToolbarItemClickedEventArgs`; the interface is not exported, so let TypeScript infer it inside the settings object):

| Field | Type | Description |
| --- | --- | --- |
| `item` | normalized toolbar item | `item.id` is the rendered id: `<editor element id>_..._<actionId or built-in name>`. `item.source` holds the configured built-in name (for example `'Bold'`). |
| `event` | `Event` | The original click event. |
| `dataIndex` | `number` | Not used by the toolbar (header toolbar only). |

Because the rendered id carries a prefix, match with `endsWith('_' + actionId)` (or `indexOf`), not `===`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const isItem = (id: string | undefined, actionId: string): boolean =>
    !!id && (id === actionId || id.endsWith('_' + actionId));

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const toolbarSettings = React.useMemo<ToolbarSettingsModel>(() => ({
        items: ['Bold', 'Italic', '|',
            { actionId: 'insertSignature', tooltipText: 'Insert signature', prefixIcon: 'e-icons e-signature' },
            { actionId: 'save', text: 'Save', tooltipText: 'Save (Ctrl+S)', prefixIcon: 'e-icons e-save' }
        ],
        itemClicked: (args) => {
            const id: string | undefined = args.item && args.item.id;
            if (isItem(id, 'insertSignature')) {
                editorRef.current?.commands().insertContent().content('<p>Best regards,<br>The Support Team</p>').apply();
            } else if (isItem(id, 'save')) {
                const html: string | undefined = editorRef.current?.getHtml();
                console.log('Saving', html);
            }
        }
    }), []);

    return (
        <RichTextEditorUIComponent ref={editorRef} extensions={[standardExtension]} toolbarSettings={toolbarSettings} />
    );
}

export default App;
```

`itemClicked` only reports clicks; it cannot cancel a built-in action. To block a built-in action, cancel its command in the
component's `beforeCommandExecute` event.

## Update toolbar items at runtime: updateToolbarItems()

`editorRef.current.updateToolbarItems(updates: ToolbarItemUpdate[]): void`. `ToolbarItemUpdate` is a discriminated union (exported):

| `action` | Fields | Applied at runtime? |
| --- | --- | --- |
| `'add'` | `index: number`, `item: ToolbarItem` | Yes. Inserts at `index` (counting separators). |
| `'remove'` | `index: number`, `itemId: string` | Yes. Matches by `itemId`; `index` is required by the type but not used for lookup. |
| `'show'` | `itemId: string` | No - typed but ignored. |
| `'hide'` | `itemId: string` | No - typed but ignored. |
| `'enable'` | `itemId: string` | No - typed but ignored. |
| `'disable'` | `itemId: string` | No - typed but ignored. |

Note: the UG documents `show`, `hide`, `enable` and `disable`. In the source (`src/base/renderer/editor-toolbar.ts`, `updateItems`) only `add`
and `remove` are handled; the other actions fall through to `default: break` and do nothing. Use the workarounds below.

`itemId` is the built-in name (`'Bold'`) or the custom item's `id`/`actionId`. A batch whose `add` would create a duplicate id throws
`ToolbarInitializationError` and nothing in the batch is applied; an id removed earlier in the same batch may be re-added.
Nothing happens when `toolbarSettings.enable` is `false` (no toolbar module exists).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ToolbarSettingsModel, ToolbarItemUpdate
} from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', 'Underline', '|', 'Link'] };

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);

    const addTable = (): void => {
        const updates: ToolbarItemUpdate[] = [{ action: 'add', index: 0, item: 'Table' }];
        editorRef.current?.updateToolbarItems(updates);
    };

    const removeItalic = (): void => {
        editorRef.current?.updateToolbarItems([{ action: 'remove', index: -1, itemId: 'Italic' }]);
    };

    return (
        <>
            <button onClick={addTable}>Add Table button</button>
            <button onClick={removeItalic}>Remove Italic</button>
            <RichTextEditorUIComponent ref={editorRef} extensions={[standardExtension]} toolbarSettings={toolbarSettings} />
        </>
    );
}

export default App;
```

Workarounds for the unimplemented actions:

- Hide/show: `remove` the item, and later `add` it back at the same index.
- Disable/enable a custom item: in one batch, `remove` it and `add` it again with `disabled: true` (or `false`).
- Block a built-in action without changing the UI: cancel it in `beforeCommandExecute`.
- Alternatively, pass a new `toolbarSettings.items` array; the editor diffs old and new item ids and adds/removes items.
  Changing only a property (such as `disabled`) of an item whose id is unchanged produces no update.

```tsx
const setSaveDisabled = (disabled: boolean): void => {
    editorRef.current?.updateToolbarItems([
        { action: 'remove', index: -1, itemId: 'save' },
        { action: 'add', index: 3, item: { actionId: 'save', text: 'Save', prefixIcon: 'e-icons e-save', disabled } }
    ]);
};
```

Add only items whose extension is loaded; `updateToolbarItems` does not filter by loaded extensions the way the initial `items` are filtered.

## Track formatting state: updatedToolbarStatus

`toolbarSettings.updatedToolbarStatus` fires after the toolbar has been synced with the selection. Arguments (`UpdatedToolbarStatusEventArgs`, exported):

| Group | Fields |
| --- | --- |
| `name` | `'updatedToolbarStatus'` |
| `activeMarks` | `bold`, `italic`, `underline`, `strikethrough`, `superscript`, `subscript`, `inlineCode` (all `boolean`) |
| `blockFormats` | `paragraph`, `heading` (`string \| null`), `codeBlock`, `blockQuote`, `orderedList`, `bulletList`, `alignLeft`, `alignCenter`, `alignRight`, `alignJustify`, `calloutInfo`, `calloutWarning`, `calloutError`, `calloutSuccess`, `calloutNote`, `checklist` |
| `styles` | `fontColor`, `backgroundColor`, `fontSize`, `fontFamily`, `lineHeight` (all `string \| null`) |

Example: drive an external formatting bar.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, ToolbarSettingsModel, UpdatedToolbarStatusEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const [status, setStatus] = React.useState<UpdatedToolbarStatusEventArgs | null>(null);

    const toolbarSettings = React.useMemo<ToolbarSettingsModel>(() => ({
        items: ['Undo', 'Redo'],
        updatedToolbarStatus: (args: UpdatedToolbarStatusEventArgs) => setStatus(args)
    }), []);

    return (
        <>
            <div className="my-format-bar">
                <button aria-pressed={!!status?.activeMarks.bold}
                    onClick={() => editorRef.current?.commands().bold().apply()}>B</button>
                <button aria-pressed={!!status?.activeMarks.italic}
                    onClick={() => editorRef.current?.commands().italic().apply()}>I</button>
                <span>Block: {status?.blockFormats.heading ?? 'paragraph'}</span>
            </div>
            <RichTextEditorUIComponent ref={editorRef} toolbarSettings={toolbarSettings} />
        </>
    );
}

export default App;
```

The event does not fire when `toolbarSettings.enable` is `false`. For a toolbar-less editor, use `selectionChanged` instead.

## Quick toolbars

A quick toolbar is a popup next to the content being edited. Configure with `quickToolbarSettings`. The settings model type is not
exported by name; type it as `RichTextEditorUIModel['quickToolbarSettings']`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `enable` | `boolean` | `true` | Turns every quick toolbar on or off. |
| `text` | `ToolbarItem[]` | `null` | Items shown on text selection. `null`/empty = no text quick toolbar. Accepts any main-toolbar item, including custom items. Items whose extension is not loaded are dropped. |
| `link` | `LinkQuickToolbarItem[]` | `['Open', 'Copy', 'Edit', 'Remove']` | Shown when the caret is in a link. Needs `linkExtension`. |
| `image` | `ImageQuickToolbarItem[]` | `['AltText', 'Caption', '\|', 'Align', 'Display', 'WrapText', '\|', 'Dimension', 'Replace', 'Remove']` | Shown when an image is selected. Needs `imageExtension`. |
| `table` | `TableQuickToolbarItem[]` | `['Row', 'Column', '\|', 'CellBackgroundColor', 'Align', 'VerticalAlign', 'Styles', '\|', 'Remove']` | Shown when the caret is in a table. Needs `tableExtension`. |
| `video` | `VideoQuickToolbarItem[]` | `['Caption', '\|', 'Align', 'Display', 'WrapText', '\|', 'Dimension', 'Replace', 'PlaybackSettings', '\|', 'Remove']` | Shown when a video is selected. Needs `videoExtension`. |
| `audio` | `AudioQuickToolbarItem[]` | `['Caption', '\|', 'Align', 'Display', 'WrapText', '\|', 'Replace', 'PlaybackSettings', '\|', 'Remove']` | Shown when an audio element is selected. Needs `audioExtension`. |
| `enableAppendToBody` | `boolean` | `false` | Mounts the popup on `document.body` so it is not clipped by `overflow` containers. |

Quick toolbar item strings (all lists also accept `'|'` and custom items with `actionId`):

| Surface | Items |
| --- | --- |
| Link | `Open`, `Copy`, `Edit`, `Remove` |
| Image | `AltText`, `Caption`, `Align`, `Display`, `WrapText`, `Dimension`, `Replace`, `Remove` |
| Table | `Row`, `Column`, `Header`, `ColumnHeader`, `CellBackgroundColor`, `Align`, `VerticalAlign`, `Styles`, `MergeCells`, `CellProperties`, `TableProperties`, `Remove` |
| Video | `Caption`, `Align`, `Display`, `WrapText`, `Dimension`, `Replace`, `PlaybackSettings`, `Remove` |
| Audio | `Caption`, `Align`, `Display`, `WrapText`, `Replace`, `PlaybackSettings`, `Remove` |
| Text | any `BuiltInToolbarItem` (see the main list) |

Table notes: `Row` and `Column` are dropdowns (insert before/after, delete) that also host the header row / header column switches.
`Header` (toggle header row) and `ColumnHeader` (toggle header column) are standalone buttons that exist in the type and item config but are
not in the UG. `MergeCells`, `CellProperties`, `TableProperties`, `Header`, `ColumnHeader` are not in the default list.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    text: ['Bold', 'Italic', 'Underline', '|', 'FontColor', 'Formats', '|', 'Link'],
    image: ['AltText', 'Caption', '|', 'Align', 'Dimension', '|', 'Replace', 'Remove'],
    table: ['Row', 'Column', '|', 'MergeCells', 'CellProperties', 'TableProperties', '|', 'Remove'],
    link: ['Open', 'Edit', 'Remove', '|',
        { actionId: 'shareLink', tooltipText: 'Share link', prefixIcon: 'e-icons e-share' }],
    enableAppendToBody: true
};

function App() {
    const toolbarSettings = React.useMemo<ToolbarSettingsModel>(() => ({
        items: ['Bold', 'Italic', '|', 'Link', 'Image', 'Table'],
        // Clicks on quick toolbar items are also reported here
        itemClicked: (args) => {
            if (args.item && args.item.id && args.item.id.endsWith('_shareLink')) {
                const link: HTMLAnchorElement | null = (window.getSelection()?.anchorNode?.parentElement?.closest('a')) ?? null;
                if (link) { navigator.clipboard.writeText(link.href); }
            }
        }
    }), []);

    return (
        <RichTextEditorUIComponent
            extensions={[standardExtension]}
            toolbarSettings={toolbarSettings}
            quickToolbarSettings={quickToolbarSettings}
        />
    );
}

export default App;
```

Inline-only editor (no main toolbar, formatting only from a text-selection popup):

```tsx
const toolbarSettings: ToolbarSettingsModel = { enable: false };
const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    text: ['Bold', 'Italic', 'Underline', 'Strikethrough', '|', 'Formats', 'Quote', '|', 'InlineCode']
};
// <RichTextEditorUIComponent toolbarSettings={toolbarSettings} quickToolbarSettings={quickToolbarSettings} />
```

Note: with `toolbarSettings.enable: false`, the link and table quick toolbars do not open (the link and table modules check
`toolbarSettings.enable` before showing them). The text, image, video and audio quick toolbars still work. The UG says all quick toolbars
keep working; the source disagrees.

Quick toolbar events: `beforeQuickToolbarOpen`, `quickToolbarOpen`, `quickToolbarClose` and `beforePopupClose` are raised internally but are
not declared as component events, so they cannot be bound as React props and are not a supported API. There is also no public method to
open or close a quick toolbar. The text quick toolbar does not open inside tables (the table quick toolbar owns that context), and any document change closes open quick toolbars.

## Keyboard access

| Keys | Action |
| --- | --- |
| Alt+F10 | Focus the toolbar (or an open quick toolbar). Rebind with `keyBindings={{ 'toolbar-focus': 'alt+t' }}`. |
| Arrow keys | Move between items |
| Enter / Space | Run the focused item |
| Esc | Return focus to the content |

Built-in item tooltips include their shortcut (for example Bold `Ctrl+B`, Link `Ctrl+K`, Table `Ctrl+Shift+E`). The bindings are
configured through the `keyBindings` prop (see the keyboard shortcuts reference).

## Common use cases

1. Minimal comment box: `extensions={[basicExtension]}`, `toolbarSettings={{ position: 'Bottom', items: ['Bold', 'Italic', 'Link', 'BulletList'] }}`, `enableFloating: false`.
2. Document editor with everything visible: `standardExtension`, `type: 'MultiRow'`, sticky with `floatingOffset` equal to your app header height.
3. Mobile-friendly: keep `type: 'Auto'` (scrollable on touch), keep the list short, and add a text quick toolbar.
4. Save button in the toolbar: custom item `{ actionId: 'save', ... }` + `itemClicked` calling `editorRef.current?.getHtml()`.
5. Role-based toolbar: compute `items` from the user role before render; for later changes call `updateToolbarItems` with `add`/`remove`.
6. Read-only toggle: set the `readOnly` prop; the whole toolbar is disabled and quick toolbars close.
7. Custom formatting UI outside the editor: `toolbarSettings.enable: false` plus `commands()` calls and `selectionChanged`, or keep a hidden-minimal toolbar and use `updatedToolbarStatus`.

## Pitfalls and troubleshooting

- Item missing from the toolbar: its extension is not loaded. The console shows
  `RichTextEditorUI: toolbar item "X" was ignored because the "y" extension is not loaded.` Add the handle from the table above.
- Loading `standardExtension` does not add items to the toolbar; the default `items` stay at the basic set. List the items you want.
- Unknown string items (typos, classic names) are not valid `BuiltInToolbarItem` values; TypeScript flags them when `toolbarSettings` is typed as `ToolbarSettingsModel`.
- `updateToolbarItems` `show`/`hide`/`enable`/`disable` are silently ignored. Use remove/add.
- Custom item clicks do nothing unless `itemClicked` handles them; compare ids with `endsWith('_' + actionId)` because rendered ids are prefixed.
- Do not create `toolbarSettings` inline in JSX on every render; define it outside the component or wrap it in `useMemo`. A new `items` array triggers an item diff each render.
- `toolbarSettings.enable: false` disables `updateToolbarItems`, `updatedToolbarStatus`, and the link and table quick toolbars.
- Quick toolbar clipped in a scroll container or dialog: set `quickToolbarSettings.enableAppendToBody: true`.
- `QuickToolbarSettingsModel` and `ToolbarItemClickedEventArgs` are not exported names; use `RichTextEditorUIModel['quickToolbarSettings']` and an inline (inferred) handler.
