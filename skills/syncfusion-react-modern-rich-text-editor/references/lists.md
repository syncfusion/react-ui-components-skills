# Lists in React Modern Rich Text Editor

Numbered lists, bulleted lists, list style dropdowns, checklists (task lists) and nested lists in `RichTextEditorUIComponent`, configured with `listSettings` and driven from code with `commands()`.

## Table of Contents
- [Setup and Required Extensions](#setup-and-required-extensions)
- [Toolbar Items](#toolbar-items)
- [listSettings](#listsettings)
- [Numbered and Bulleted Lists](#numbered-and-bulleted-lists)
- [List Style Dropdowns (NumberFormatList / BulletFormatList)](#list-style-dropdowns-numberformatlist--bulletformatlist)
- [Customizing List Style Items](#customizing-list-style-items)
- [Checklists](#checklists)
- [Nested Lists](#nested-lists)
- [Slash Command and Markdown Triggers](#slash-command-and-markdown-triggers)
- [List Commands from Code](#list-commands-from-code)
- [Intercepting List Commands](#intercepting-list-commands)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Common Use Cases](#common-use-cases)
- [Pitfalls and Troubleshooting](#pitfalls-and-troubleshooting)

## Setup and Required Extensions

| Feature | Extension | Preset |
| --- | --- | --- |
| Numbered / bulleted lists, list style dropdowns | `listExtension` | basic (default) |
| Checklist (task list) | `checklistExtension` **plus** `listExtension` | standard |
| Tab / Shift+Tab nesting via key bindings, `Indent` / `Outdent` items | `indentOutdentExtension` | standard |
| Slash command list items | `slashCommandExtension` | standard |

`checklistExtension` only adds the task-list schema; the Checklist action is routed by the list plugin, so `listExtension` must be loaded too. `basicExtension` and `standardExtension` already include `listExtension`, so `[basicExtension, checklistExtension]` works. Do not write `[checklistExtension]` alone.

General rules:
- Import from `@syncfusion/ej2-react-richtexteditor-ui`. Theme: `@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';`
- A non-empty `extensions` array replaces the default `basicExtension`; include a preset with individual extensions.
- Loading an extension does not add toolbar items; add them to `toolbarSettings.items`. Items whose extension is missing are dropped with a console warning.
- Define settings and extension arrays outside the component (or memoize).

## Toolbar Items

| Item | Type | Description | Extension |
| --- | --- | --- | --- |
| `NumberedList` | button | Toggles a numbered list | `listExtension` |
| `BulletList` | button | Toggles a bulleted list | `listExtension` |
| `NumberFormatList` | split button | Numbered list + dropdown of number styles | `listExtension` |
| `BulletFormatList` | split button | Bulleted list + dropdown of bullet styles | `listExtension` |
| `Checklist` | button | Toggles a checklist | `checklistExtension` + `listExtension` |

The default toolbar already contains `NumberFormatList` and `BulletFormatList`. Classic-editor names `OrderedList` / `UnorderedList` do not exist here.

## listSettings

Property `listSettings`. Type it as `RichTextEditorUIModel['listSettings']` (as the UG samples do).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `numberFormatListItems` | `NumberFormatListItem[]` | `NumberFormatLists` (6 styles below) | Entries of the `NumberFormatList` dropdown |
| `bulletFormatListItems` | `BulletFormatListItem[]` | `BulletFormatLists` (3 styles below) | Entries of the `BulletFormatList` dropdown |
| `checklistType` | `'Circle' \| 'Square'` | `'Square'` | Checkbox marker shape of checklist items |

Item types (from `model/list-settings.ts` and `controller/interface.ts`):

```ts
type NumberListType = 'none' | 'decimal' | 'lower-alpha' | 'lower-greek' | 'upper-roman' | 'lower-roman' | 'upper-alpha';
type BulletListType = 'none' | 'disc' | 'circle' | 'square';
interface CustomFormatListItem { text: string; listType: string; }
type NumberFormatListItem = NumberListType | CustomFormatListItem;
type BulletFormatListItem = BulletListType | CustomFormatListItem;
```

Default dropdown entries:

| Dropdown | Text | `listType` |
| --- | --- | --- |
| Number | Number | `decimal` |
| Number | Lower Greek | `lower-greek` |
| Number | Lower Roman | `lower-roman` |
| Number | Upper Alpha | `upper-alpha` |
| Number | Lower Alpha | `lower-alpha` |
| Number | Upper Roman | `upper-roman` |
| Bullet | Disc | `disc` |
| Bullet | Circle | `circle` |
| Bullet | Square | `square` |

`listSettings` can be changed at runtime; the dropdown items are refreshed.

## Numbered and Bulleted Lists

Select one or more paragraphs and click the item to create the list; the commands are toggles, so clicking again inside the list turns it back into paragraphs.

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';
import './App.css';

const toolbarSettings: ToolbarSettingsModel = {
    items: ['Bold', 'Italic', '|', 'NumberedList', 'BulletList']
};

function App() {
    return (
        <RichTextEditorUIComponent
            toolbarSettings={toolbarSettings}
            value="<p>First step</p><p>Second step</p><p>Third step</p>"
        />
    );
}

export default App;
```

## List Style Dropdowns (NumberFormatList / BulletFormatList)

`NumberFormatList` and `BulletFormatList` are split buttons: the main part toggles the list, the arrow opens a style dropdown (each entry runs the `setListStyle` command).

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = { items: ['NumberFormatList', 'BulletFormatList'] };

function App() {
    return <RichTextEditorUIComponent toolbarSettings={toolbarSettings} />;
}

export default App;
```

## Customizing List Style Items

Each entry is either a built-in style string or a `{ text, listType }` object (custom label).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, RichTextEditorUIModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const listSettings: RichTextEditorUIModel['listSettings'] = {
    numberFormatListItems: [
        { text: '1, 2, 3', listType: 'decimal' },
        { text: 'a, b, c', listType: 'lower-alpha' },
        { text: 'I, II, III', listType: 'upper-roman' }
    ],
    bulletFormatListItems: ['disc', 'square']   // built-in strings keep their default labels
};

const toolbarSettings: ToolbarSettingsModel = { items: ['NumberFormatList', 'BulletFormatList'] };

function App() {
    return <RichTextEditorUIComponent listSettings={listSettings} toolbarSettings={toolbarSettings} />;
}

export default App;
```

Note: the UG sample writes entries as `{ id, text, command: 'setListStyle', listType }`. The source item type is `NumberListType | { text, listType }`; `id` and `command` are ignored by the toolbar (it always uses `text` as the id and `setListStyle` as the command) and may fail TypeScript excess-property checks. Use strings or `{ text, listType }`.

Note: `CustomFormatListItem.listType` is typed `string`, but the list plugin only applies the closed set `decimal`, `lower-alpha`, `upper-alpha`, `lower-roman`, `upper-roman`, `lower-greek` (numbered) and `disc`, `circle`, `square` (bulleted). Other CSS values (for example `lower-latin`, a `@counter-style` name or a string marker) are ignored. Custom labels for built-in styles work; new styles are not supported.

## Checklists

A checklist shows a checkbox before each item. Users click the checkbox to mark the item done; Enter adds a new unchecked item. Saved HTML uses `<li data-type="taskItem">` items.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, checklistExtension, RichTextEditorUIModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

// basicExtension already contains listExtension, which checklist needs.
const extensions = [basicExtension, checklistExtension];
const listSettings: RichTextEditorUIModel['listSettings'] = { checklistType: 'Circle' };
const toolbarSettings: ToolbarSettingsModel = { items: ['NumberFormatList', 'BulletFormatList', 'Checklist'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            listSettings={listSettings}
            toolbarSettings={toolbarSettings}
            value="<p>Write the spec</p><p>Review the spec</p>"
        />
    );
}

export default App;
```

Note: `listSettings.checklistType` exists in the model (default `'Square'`) and is documented in the UG, but in this source snapshot no code outside the model reads it (styling is expected via a `data-checklist-type` attribute per the product spec). The visual effect could not be verified.

## Nested Lists

Press Tab at the start of a list item to nest it under the previous item, Shift + Tab to lift it back out. These keys are the `indents` / `outdents` key bindings, registered by `indentOutdentExtension` (in `standardExtension`); the `Indent` / `Outdent` toolbar items and `commands().indent()` / `outdent()` do the same from the toolbar or code. Per the UG, list nesting with Tab still works when `interactionSettings.enableTabKeyIndent` is `false`; to disable it, clear the bindings: `keyBindings={{ indents: '', outdents: '' }}`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, indentOutdentExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, indentOutdentExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['NumberFormatList', 'BulletFormatList', '|', 'Outdent', 'Indent'] };

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            toolbarSettings={toolbarSettings}
            value="<ol><li><p>Parent</p><ol><li><p>Child</p></li></ol></li></ol>"
        />
    );
}

export default App;
```

## Slash Command and Markdown Triggers

Slash items (needs `slashCommandExtension`): `NumberedList`, `BulletList`, `Checklist` (the last also needs `checklistExtension`). All three are in the default `slashCommandSettings.items`.

```tsx
const slashCommandSettings: RichTextEditorUIModel['slashCommandSettings'] = {
    items: ['Paragraph', 'Heading 2', 'NumberedList', 'BulletList', 'Checklist']
};
<RichTextEditorUIComponent extensions={[standardExtension]} slashCommandSettings={slashCommandSettings} />
```

Auto-format (`interactionSettings.enableAutoFormat`, default `true`): `1. ` at the start of a paragraph starts a numbered list; `- ` or `* ` starts a bulleted list.

## List Commands from Code

| Builder | Event command name | Payload | Description |
| --- | --- | --- | --- |
| `numberedList()` | `numberedList` | `.options({ listType?, keepMarks? })` | Toggles a numbered list; optional style |
| `bulletList()` | `bulletList` | `.options({ listType?, keepMarks? })` | Toggles a bulleted list; optional style |
| `setListStyle()` | `setListStyle` | `.listType(style)` | Applies a numbered/bulleted style (creates the list if needed) |
| `toggleTaskList()` | `checklist` | - | Toggles a checklist |

`ListCommand` options: `listType` (any `ListStyleType`: number/bullet style or `'task'`), `keepMarks` (keep active marks on the new item).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, checklistExtension, CommandExecutedEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, checklistExtension];

function App() {
    const editorRef = React.useRef<RichTextEditorUIComponent>(null);
    const keep = (e: React.MouseEvent) => e.preventDefault(); // keep the editor selection

    const romanList = async () => {
        const result: CommandExecutedEventArgs | undefined =
            await editorRef.current?.commands().numberedList().options({ listType: 'upper-roman' }).apply();
        console.log(result?.status);
    };

    return (
        <>
            <button onMouseDown={keep} onClick={romanList}>I, II, III</button>
            <button onMouseDown={keep} onClick={() => editorRef.current?.commands().bulletList().apply()}>Bullets</button>
            <button onMouseDown={keep} onClick={() => editorRef.current?.commands().setListStyle().listType('square').apply()}>Square</button>
            <button onMouseDown={keep} onClick={() => editorRef.current?.commands().toggleTaskList().apply()}>Checklist</button>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} />
        </>
    );
}

export default App;
```

All list builder calls (verified in `command-builder.ts`):

```typescript
editor.commands().numberedList().apply();
editor.commands().numberedList().options({ listType: 'lower-alpha', keepMarks: true }).apply();
editor.commands().bulletList().apply();
editor.commands().bulletList().options({ listType: 'circle' }).apply();
editor.commands().setListStyle().listType('lower-roman').apply();
editor.commands().toggleTaskList().apply();
editor.commands().indent().apply();   // nest (needs indentOutdentExtension)
editor.commands().outdent().apply();  // lift (needs indentOutdentExtension)
```

Use `toggleTaskList()` for checklists and `numberedList()` / `bulletList()` again to remove a list; how `setListStyle().listType('none' | 'task')` behaves was not verified, so do not rely on it. There is no `checklist()` builder method; the checklist builder is `toggleTaskList()` (its event command name is `checklist`).

## Intercepting List Commands

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, BeforeCommandExecuteEventArgs, CommandExecutedEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    // Force numbered lists created from toolbar/keyboard to use upper-roman.
    if (args.command === 'numberedList' && !args.value?.listType) {
        args.value = { ...(args.value || {}), listType: 'upper-roman' };
    }
    // Disallow checklists in this form.
    if (args.command === 'checklist') {
        args.cancel = true;
    }
};

const commandExecuted = (args: CommandExecutedEventArgs) => {
    if (args.command === 'setListStyle') {
        console.log('List style now', args.value.listType, args.status);
    }
};

const extensions = [standardExtension];

function App() {
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            beforeCommandExecute={beforeCommandExecute}
            commandExecuted={commandExecuted}
        />
    );
}

export default App;
```

## Keyboard Shortcuts

| `keyBindings` key | Default (Windows) | macOS | Action | Registered by |
| --- | --- | --- | --- | --- |
| `ordered-list` | Ctrl + Shift + O | Cmd + Shift + O | Numbered list | `listExtension` |
| `unordered-list` | Ctrl + Alt + O | Cmd + Option + O | Bulleted list | `listExtension` |
| `checklist` | Ctrl + Shift + 7 | Cmd + Shift + 7 | Checklist | see note |
| `indents` | Tab | Tab | Nest list item | `indentOutdentExtension` |
| `outdents` | Shift + Tab | Shift + Tab | Lift list item | `indentOutdentExtension` |

Note: `checklist: 'ctrl+shift+7'` is in `DEFAULT_EDITOR_KEY_BINDINGS` and a unit test expects it to work, but no extension in `src` registers the `checklist` binding (list registers only `ordered-list` / `unordered-list`; checklist has no shortcut registration), and the UG keyboard table omits it. Treat it as unverified, especially custom rebinding.

Rebind or remove: `keyBindings={{ 'ordered-list': 'ctrl+alt+n', 'unordered-list': '' }}`.

## Common Use Cases

**To-do editor**: `extensions={[basicExtension, checklistExtension]}`, toolbar `['Checklist', 'BulletList', '|', 'Bold']`, slash items `['Checklist', 'BulletList']`.

**Legal/outline numbering**: `numberFormatListItems: [{ text: '1.', listType: 'decimal' }, { text: 'a.', listType: 'lower-alpha' }, { text: 'i.', listType: 'lower-roman' }]`, plus `indentOutdentExtension` for nesting; apply a style per level with `setListStyle().listType(...)`.

**Only one bullet style**: `bulletFormatListItems: ['disc']` and use `BulletList` (plain button) instead of `BulletFormatList`.

**"Convert to steps" button**: select paragraphs, then `commands().numberedList().options({ listType: 'decimal' }).apply()`.

**Disable list creation by typing `1. ` / `- `**: `interactionSettings={{ enableAutoFormat: false }}` (this also disables heading/quote/code auto-format).

**Count checked items**: after `getHtml()`, query the parsed HTML for `li[data-type="taskItem"]` and its checked state (check the saved markup in your app for the exact checked attribute; not verified here).

## Pitfalls and Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| `Checklist` item missing (console: `"task-list" extension is not loaded`) | Add `checklistExtension` |
| Checklist toggles nothing | `listExtension` missing; use a preset or add `listExtension` |
| `OrderedList` / `UnorderedList` items ignored | Modern names: `NumberedList`, `BulletList`, `NumberFormatList`, `BulletFormatList` |
| Custom list style (`lower-latin`, emoji marker) does nothing | Only the 9 built-in styles are applied |
| TypeScript error on `{ id, text, command, listType }` items | Use `'decimal'` strings or `{ text, listType }` |
| Tab does not nest list items | Load `indentOutdentExtension` (or `standardExtension`); check `keyBindings.indents` is not cleared |
| `commands().checklist()` / `commands().taskList()` undefined | Use `commands().toggleTaskList()` |
| `checklistType: 'Circle'` has no visible effect | See the note in [Checklists](#checklists) |
| Used `executeCommand('insertOrderedList')` with a before-command hook | Not in this editor; use `beforeCommandExecute` and `commands()` |
