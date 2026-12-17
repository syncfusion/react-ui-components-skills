# Links in the React Modern Rich Text Editor

How to insert, edit, open, copy and remove hyperlinks, configure `linkSettings` (target, protocol handling,
link-on-paste, allowed protocols), drive links from code with `commands().link()`, and enforce link policies.

## Table of Contents
- [Required extension and items](#required-extension-and-items)
- [Insert a link (dialog)](#insert-a-link-dialog)
- [Link quick toolbar: open, copy, edit, remove](#link-quick-toolbar-open-copy-edit-remove)
- [linkSettings reference](#linksettings-reference)
- [Security: allowedProtocols](#security-allowedprotocols)
- [Link on paste](#link-on-paste)
- [Programmatic links: commands().link()](#programmatic-links-commandslink)
- [Keyboard shortcut](#keyboard-shortcut)
- [Events](#events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Required extension and items

| What | Value |
| --- | --- |
| Extension | `linkExtension` (included in `basicExtension` and `standardExtension`) |
| Toolbar item | `'Link'` (already in the default toolbar) |
| Quick toolbar | `quickToolbarSettings.link`: `'Open'`, `'Copy'`, `'Edit'`, `'Remove'`, `'|'` |
| Slash command item | `'Link'` (in the default `slashCommandSettings.items`; needs `slashCommandExtension`) |
| Command builder | `editorRef.current.commands().link()` |
| Shortcut action | `link` (default `ctrl+k`, Cmd+K on macOS) |

Because `basicExtension` is loaded when `extensions` is empty, links work with no `extensions` prop at all.

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Link'] };

function App() {
    return <RichTextEditorUIComponent toolbarSettings={toolbarSettings} />;
}

export default App;
```

Theme CSS (in `App.css` or `index.css`):

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

## Insert a link (dialog)

Select text and click **Link** (or press Ctrl+K / Cmd+K, or type `/` and choose **Link**). The link dialog has:

- **Web address** (with a protocol dropdown listing `allowedProtocols` when `autoPrependProtocol` is `true`)
- **Display text** (defaults to the selected text; when empty the URL is used)
- **Title** (tooltip, written to the `title` attribute)
- **Open in new window** checkbox (checked → `target="_blank"`; unchecked → `linkSettings.defaultTarget`)

The Insert button is blocked and the URL field gets the `e-error` class when the address is empty or uses a protocol
that is not in `allowedProtocols`. When the cursor is already inside a link, the same shortcut/button opens the
dialog pre-filled to edit that link (operation `'edit'`).

## Link quick toolbar: open, copy, edit, remove

When the cursor is inside a link, the link quick toolbar appears.

| Item | Action | Underlying `link` command operation |
| --- | --- | --- |
| `Open` | Opens the address with `window.open(href, target \|\| '_blank')` | `'open'` |
| `Copy` | Copies the address to the clipboard (plain text and HTML) | `'copy'` |
| `Edit` | Opens the link dialog for the current link | dialog, then `'edit'` |
| `Remove` | Removes the link and keeps the text | `'remove'` |
| `'|'` | Separator | - |

Default: `['Open', 'Copy', 'Edit', 'Remove']`. Set `quickToolbarSettings.link` to change the order or drop items.
Only the keys you set are replaced; `image`, `table`, etc. keep their defaults.

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, RichTextEditorUIModel } from '@syncfusion/ej2-react-richtexteditor-ui';

// QuickToolbarSettingsModel is not exported from the package; index the component model instead.
const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    link: ['Open', 'Edit', '|', 'Remove']
};

function App() {
    return <RichTextEditorUIComponent quickToolbarSettings={quickToolbarSettings} />;
}

export default App;
```

Note: the source doc comment on `quickToolbarSettings.link` mentions `'OpenLink'`, `'CopyLink'`, `'EditLink'`,
`'RemoveLink'`, but the real values (type `LinkQuickToolbarItem` and the `@Property` default) are
`'Open'`, `'Copy'`, `'Edit'`, `'Remove'`. Use the short names.

Set `quickToolbarSettings.enable: false` to turn off all quick toolbars (link, image, table, ...).

## linkSettings reference

Source: `src/richtexteditor-ui/model/link-settings.ts`. Type: `LinkSettingsModel` (exported).

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `linkOnPaste` | `boolean` | `true` | Pasting a single URL over selected text turns the selection into a link. When `false`, the URL is pasted as plain text. |
| `defaultTarget` | `string` | `'_blank'` | Target for new links when the dialog's "Open in new window" box is unchecked, and for links created by paste. Values: `''`, `'_self'`, `'_blank'`, `'_parent'`, `'_top'`. |
| `autoPrependProtocol` | `boolean` | `true` | Adds `defaultProtocol + '://'` to addresses without a protocol (for example `example.com`). Also shows the protocol dropdown in the dialog. |
| `defaultProtocol` | `string` | `'https'` | Protocol prepended by `autoPrependProtocol`. Must be in `allowedProtocols`; otherwise a console warning is logged and the first allowed protocol is used. |
| `allowedProtocols` | `string[]` | `['http', 'https', 'mailto', 'tel']` | Protocols accepted for link addresses. Other protocols are rejected. Relative URLs, query strings (`?`) and fragments (`#`) skip this check. Compared case-insensitively. |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, LinkSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const linkSettings: LinkSettingsModel = {
    defaultTarget: '_self',
    linkOnPaste: false,
    autoPrependProtocol: true,
    defaultProtocol: 'https',
    allowedProtocols: ['https', 'mailto']
};

const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Link'] };

function App() {
    return <RichTextEditorUIComponent linkSettings={linkSettings} toolbarSettings={toolbarSettings} />;
}

export default App;
```

## Security: allowedProtocols

`allowedProtocols` is the main guard against `javascript:`, `data:` and `vbscript:` links entered by users.

Where it is enforced (verified in `src/extensions/link/link-module.ts`):
- The link dialog (Insert/Update is blocked for a disallowed protocol).
- Link-on-paste (a pasted URL with a disallowed protocol is inserted as plain text, never as a link).

Where it is **not** enforced:
- `commands().link()...apply()` calls from your code. The command builder passes the address straight to the
  link plugin. Validate addresses yourself before calling it, or enforce a policy for every source in
  `beforeCommandExecute` (see [Common use cases](#common-use-cases)).

Independent of `allowedProtocols`, the editor's schema and HTML sanitizer strip `javascript:` / `vbscript:` links,
`<script>` and `on*` attributes from loaded or source-edited HTML. Always sanitize again on the server; client-side
checks can be bypassed.

## Link on paste

With `linkOnPaste: true`, the editor intercepts a paste whose clipboard text is a single URL-like token (no spaces):
something starting with a protocol (`https:`, `mailto:`...), `www.`, `/`, `?`, `#`, or a bare domain such as
`example.com/path`.

- Selection not empty: the selected text becomes the link text.
- Selection empty: the URL itself is inserted as linked text.
- The link uses `defaultTarget`, and `autoPrependProtocol` / `defaultProtocol` are applied to protocol-less URLs.
- Protocol not allowed, or `linkOnPaste: false`: the URL is inserted as plain text.

Text that merely contains a URL among other words is pasted normally (no auto-link).

## Programmatic links: commands().link()

`commands()` returns the command executor; `link()` returns a `LinkCommandBuilder`. Every chain ends with `apply()`,
which returns `Promise<CommandExecutedEventArgs>`.

| Builder method | Parameter | Effect |
| --- | --- | --- |
| `url(value)` | `string` | Sets the address (`href` and `url`). |
| `href(value)` | `string` | Sets the address. |
| `text(value)` | `string` | Visible text of the link. |
| `displayText(value)` | `string` | Alias of `text()`; wins over `text()` when both are set. |
| `title(value)` | `string \| null` | `title` attribute. |
| `target(value)` | `'_blank' \| '_self' \| string \| null` | `target` attribute. |
| `operation(op)` | `'insert' \| 'edit' \| 'remove' \| 'open' \| 'copy'` | Default `'insert'`. |
| `apply()` | - | Runs the `link` command. |

There is no `rel()` builder method. The `link` command value type (`LinkCommand`) has a `rel` field, so set `rel`
by changing `args.value.rel` in `beforeCommandExecute` (example below).

```tsx
import * as React from 'react';
import { useRef } from 'react';
import { RichTextEditorUIComponent, ToolbarSettingsModel } from '@syncfusion/ej2-react-richtexteditor-ui';

const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Link'] };

function App() {
    const editorRef = useRef<RichTextEditorUIComponent>(null);

    // Insert at the current selection (or replace the selected text).
    const insertLink = async () => {
        const result = await editorRef.current?.commands().link()
            .url('https://www.syncfusion.com')
            .text('Syncfusion')
            .title('Syncfusion home')
            .target('_blank')
            .apply();
        console.log(result?.status); // 'success' | 'noop' | 'cancelled' | 'aborted' | 'failed'
    };

    // Update the link that contains the cursor.
    const editLink = () => {
        editorRef.current?.commands().link().operation('edit').url('https://help.syncfusion.com').apply();
    };

    // Remove the link at the cursor and keep its text.
    const removeLink = () => {
        editorRef.current?.commands().link().operation('remove').apply();
    };

    return (
        <>
            <button onClick={insertLink}>Insert link</button>
            <button onClick={editLink}>Edit link</button>
            <button onClick={removeLink}>Remove link</button>
            <RichTextEditorUIComponent ref={editorRef} toolbarSettings={toolbarSettings}
                value="<p>Place the cursor here.</p>" />
        </>
    );
}

export default App;
```

Notes:
- `insert` / `edit` do nothing when the address is empty.
- `open` and `copy` need the address: `commands().link().operation('open').url(href).target('_blank').apply()`.
- The selection must be inside the editor. If a toolbar/button outside the editor steals focus, the command still
  runs against the editor's last selection, but test this for your layout.

## Keyboard shortcut

| Action key | Default | Behavior |
| --- | --- | --- |
| `link` | `ctrl+k` (Cmd+K on macOS) | Opens the link dialog; edits the link at the cursor if there is one |

Override with the `keyBindings` property (`ctrl` maps to Cmd on macOS automatically):

```tsx
import * as React from 'react';
import { RichTextEditorUIComponent, RichTextEditorUIModel } from '@syncfusion/ej2-react-richtexteditor-ui';

// EditorKeyBindingMap is not exported from the package index; index the model type instead.
const keyBindings: RichTextEditorUIModel['keyBindings'] = { link: 'ctrl+shift+k' };

function App() {
    return <RichTextEditorUIComponent keyBindings={keyBindings} />;
}

export default App;
```

## Events

| Event | Relevance to links |
| --- | --- |
| `beforeCommandExecute` | Raised for `args.command === 'link'` from the link dialog and the link quick toolbar actions (both reported as `source: 'dialog'`) and the API (`source: 'api'`, `isInteracted: false`). Note: link-on-paste is also reported with `source: 'api'` in this version, so do not use `source` alone to tell paste from code. `args.value` is the `LinkCommand` (`operation`, `href`/`url`, `displayText`/`text`, `title`, `target`, `rel`). Set `args.cancel = true` to stop it or change `args.value`. |
| `commandExecuted` | After the `link` command: `status`, `documentChanged`, final `value`. |
| `beforeDialogOpen` / `beforeDialogClose` | `args.source === 'Link'` for the link dialog. Cancelable. |

## Common use cases

### Force every link to open in a new tab with rel="noopener noreferrer"

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, BeforeCommandExecuteEventArgs, LinkSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const linkSettings: LinkSettingsModel = { defaultTarget: '_blank' };

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'link' && (args.value.operation === 'insert' || args.value.operation === 'edit')) {
        args.value = { ...args.value, target: '_blank', rel: 'noopener noreferrer' };
    }
};

function App() {
    return <RichTextEditorUIComponent linkSettings={linkSettings} beforeCommandExecute={beforeCommandExecute} />;
}

export default App;
```

### Allow only HTTPS links from any source (dialog, paste and API)

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, BeforeCommandExecuteEventArgs, LinkSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const linkSettings: LinkSettingsModel = { allowedProtocols: ['https'], defaultProtocol: 'https' };

const isSafe = (href: string): boolean => /^https:\/\//i.test(href) || /^[/?#]/.test(href);

const beforeCommandExecute = (args: BeforeCommandExecuteEventArgs) => {
    if (args.command === 'link' && (args.value.operation === 'insert' || args.value.operation === 'edit')) {
        const href = (args.value.href || args.value.url || '').trim();
        if (!isSafe(href)) {
            args.cancel = true; // covers commands().link() calls, which skip allowedProtocols
        }
    }
};

function App() {
    return <RichTextEditorUIComponent linkSettings={linkSettings} beforeCommandExecute={beforeCommandExecute} />;
}

export default App;
```

### Same-tab internal links, no auto https

```tsx
const linkSettings: LinkSettingsModel = {
    defaultTarget: '_self',
    autoPrependProtocol: false // '/docs/intro' and 'page.html' are kept as typed
};
```

### Allow phone and email links only

```tsx
const linkSettings: LinkSettingsModel = { allowedProtocols: ['mailto', 'tel'], defaultProtocol: 'mailto' };
```

### Disable auto-linking on paste

```tsx
const linkSettings: LinkSettingsModel = { linkOnPaste: false };
```

### Track links created by users

```tsx
const commandExecuted = (args: CommandExecutedEventArgs) => {
    if (args.command === 'link' && args.status === 'success' && args.value.operation !== 'remove') {
        console.log('Link saved by', args.source, args.value);
    }
};
```

## Pitfalls and troubleshooting

- **Link button missing**: `toolbarSettings.items` replaces the whole toolbar; include `'Link'`. If you pass a
  custom `extensions` array without `basicExtension`, add `linkExtension` explicitly.
- **`defaultProtocol` not in `allowedProtocols`**: a console warning is logged and the first allowed protocol is used.
- **Programmatic links bypass `allowedProtocols`**: validate in `beforeCommandExecute` or before calling `apply()`.
- **Wrong quick toolbar names**: use `'Open' | 'Copy' | 'Edit' | 'Remove'`, not `'OpenLink'` etc.
- **No `rel` builder**: set `rel` through `beforeCommandExecute` by replacing `args.value`.
- **"Open in new window" unchecked still opens in a new tab**: unchecked means `defaultTarget`, which is `'_blank'`
  by default. Set `defaultTarget: '_self'` (or `''`) to change that.
- **Old API names do not exist**: there is no `Inject`, `Link` service, `insertLink` toolbar string,
  `beforeCommandExecute`/`commandExecuted`, or `executeCommand('createLink')` in this editor. Use `'Link'`, `linkExtension`,
  `beforeCommandExecute`/`commandExecuted` and `commands().link()`.
