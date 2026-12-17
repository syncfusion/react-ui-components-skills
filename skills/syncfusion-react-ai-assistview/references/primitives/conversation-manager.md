# Conversation Manager (React)

## Overview

Sidebar listing conversations in Pinned/Recents/Archived sections with search, rename, pin, archive, delete-with-undo, branches, import/export, nav and footer items.

React component / class: `ConversationManagerPrimitive`, imported from `@syncfusion/ej2-react-interactive-chat`. It is an imperative primitive (not a JSX component): create it with `new ConversationManagerPrimitive(options, hostElement)` (or `new ConversationManagerPrimitive(options)` then `appendTo(el)`), and call `destroy()` on unmount.

## Properties

| Name | Type | Default |
|---|---|---|
| `conversations` | `ConversationItem[] (id, title, preview, createdAt, updatedAt, pinned, archived, temporary, running, parentId, branchLabel, messageCount, iconCss)` | `[]` |
| `activeId` | `string` | `''` |
| `searchResults` | `ConversationSearchResult[]` | `null` |
| `searchText` | `string` | `''` |
| `expandedBranches` | `string[]` | `[]` |
| `groupBy` | `ConversationGroupBy (Date, Recents, None)` | `'Date'` |
| `sectionState` | `ConversationSectionState` | `{ pinned: true, recents: true, archived: false }` |
| `branchDisplay` | `BranchDisplay (Flat, Nested)` | `'Flat'` |
| `confirmDelete` | `boolean` | `true` |
| `undoTimeout` | `number` | `5000` |
| `actions` | `ConversationManagerAction[]` | `[Pin, Rename, Branch, Export, Archive, Restore, Delete]` |
| `importFormats` | `string[]` | `['.json']` |
| `maxImportSize` | `number` | `5242880` |
| `exportFormats` | `string[]` | `['Markdown', 'Json']` |
| `titleMaxLength` | `number` | `120` |
| `loading` | `boolean` | `false` |
| `searchDelay` | `number` | `200` |
| `popupMode` | `FloatingMode` | `'Auto'` |
| `isOpen` | `boolean` | `true` |
| `sidebarType` | `ConversationSidebarType (Auto, Push, Over)` | `'Auto'` |
| `sidebarWidth` | `string` | `'280px'` |
| `position` | `ConversationSidebarPosition (Left, Right)` | `'Left'` |
| `target` | `string \| HTMLElement` | `null` |
| `showSearch, showNewButton, showArchived, enableDock` | `boolean` | `true` |
| `showPreview, showTime` | `boolean` | `false` |
| `headerTitle` | `string` | `''` |
| `selectedNavItem` | `string` | `''` |
| `dockSize` | `string` | `'48px'` |
| `navItems` | `ConversationNavItem[]` | `[]` |
| `footerItems` | `ConversationFooterItem[]` | `[]` |
| `menuItems` | `ConversationFooterMenuItem[]` | `[]` |
| `panelIconCss, newIconCss, searchIconCss, moreIconCss, pinIconCss, branchIconCss, archiveIconCss, deleteIconCss, importIconCss, exportIconCss` | `string` | `''` |

## Events

| Event | Args | Arg fields |
|---|---|---|
| `created` | `Object` | rendered |
| `select` | `ConversationSelectEventArgs` | id, previousId, item, isInteracted, cancel |
| `create` | `ConversationCreateEventArgs` | cancel |
| `rename` | `ConversationRenameEventArgs` | id, item, oldTitle, title, cancel |
| `pin / archive / delete / deleteCommit / branch` | `ConversationActionEventArgs` | action, ids, items, pinned?, cancel |
| `restore` | `ConversationRestoreEventArgs` | as action args plus source (Archive/Undo) |
| `search` | `ConversationSearchEventArgs` | query, results, cancel |
| `sectionToggle` | `ConversationSectionToggleEventArgs` | section, expanded, isInteracted, cancel |
| `import` | `ConversationImportEventArgs` | file, fileName, size, text, json, error, cancel |
| `export` | `ConversationExportEventArgs` | ids, items, format, content, fileName, mimeType, cancel |
| `openChange` | `ConversationOpenChangeEventArgs` | isOpen, previousIsOpen, docked, reason, isInteracted, cancel |
| `navItemClick` | `ConversationNavItemClickEventArgs` | item, isInteracted, cancel |
| `footerItemClick` | `ConversationFooterItemClickEventArgs` | item, parentItem, isInteracted, cancel |

Every event also runs through the options object, e.g. `{ change: (args) => ... }`. Args with `cancel` can be cancelled by setting `args.cancel = true`.

## Methods

| Method | Description |
|---|---|
| `show / hide` | Show or hide the sidebar. |
| `toggle` | (isInteracted?) toggles sidebar. |
| `focusSearch / clearSearch` | Focus or clear search. |
| `scrollToItem` | (id) scrolls into view. |
| `startRename` | (id) begins inline rename. |
| `openImport` | Opens import dialog. |
| `destroy` | Removes the primitive. |

## Templates

`headerTemplate`, `itemTemplate`, `groupHeaderTemplate`, `emptyTemplate`, `noResultsTemplate`, `undoTemplate`, `footerTemplate` (`string | Function`, default `null`). Each receives the primitive template context (`{ data, state, actions }` where documented in source).

## Usage

```tsx
import * as React from 'react';
import { ConversationManagerPrimitive } from '@syncfusion/ej2-react-interactive-chat';

function App() {
    const hostRef = React.useRef<HTMLDivElement>(null);
    React.useEffect(() => {
        let store: any[] = [{ id: 'c1', title: 'Quarterly report', updatedAt: Date.now() }];
        const manager: any = new ConversationManagerPrimitive({
            conversations: store.slice(), activeId: 'c1', headerTitle: 'Contoso Copilot',
            create: () => {
                store = [{ id: 'c' + Date.now(), title: 'New chat', updatedAt: Date.now() }].concat(store);
                manager.conversations = store.slice();
            },
            rename: (args: any) => {
                store = store.map((e: any) => e.id === args.id ? Object.assign({}, e, { title: args.title }) : e);
                manager.conversations = store.slice();
            },
            delete: (args: any) => {
                store = store.filter((e: any) => args.ids.indexOf(e.id) === -1);
                manager.conversations = store.slice();
            }
        });
        manager.appendTo(hostRef.current);
        return () => manager.destroy();
    }, []);
    return <div ref={hostRef}></div>;
}
export default App;
```

## Default behaviour

- The app owns the data: events report intent, the app updates `conversations`.
- Delete asks for confirmation (`confirmDelete`) and offers undo for `undoTimeout` ms; `deleteCommit` fires when final.
- Sidebar can dock (`enableDock`).

## Edge cases

- `archived` items show only if `showArchived`.
- Imports over `maxImportSize` carry an `error` in `import` args.
- `searchResults` overrides built-in filtering when set.

## Restrictions

- No JSX component.
- Do not mutate `conversations` in place; assign a new array.

## Best practices

- Use `buildConversationTree` (source export) for branch trees.
- Debounce via `searchDelay`.

## UG vs source

- UG `actions` omits `Unpin`, which exists in `ConversationManagerAction`. UG omits many display/sidebar props. Note: source exposes `buildConversationTree` (index.ts) for the conversation tree.
