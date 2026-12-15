# Tool Panel in React Grid

## Table of Contents
- [Overview](#overview)
- [Enable the Tool Panel](#enable-the-tool-panel)
- [Columns and Filters Panels](#columns-and-filters-panels)
- [Edit Panel](#edit-panel)
- [Custom Panel](#custom-panel)

## Overview

The Tool Panel is a collapsible side bar at the left or right edge of the Grid. It brings column management, filtering, record editing and custom content into one workspace without separate dialogs or menus.

Each panel appears as a tab button on the side bar. Clicking a button opens or switches to that panel, and clicking the active button collapses the side bar.

- **Built-in panels**: `Columns` (show/hide, reorder, row grouping and aggregates), `Filters` (column-level filtering) and `Edit` (bulk or single-row editing of selected records).
- **Custom panels**: Render your own UI through a `Custom` panel with a `template`.
- **Flexible layout**: `position` (`Left`/`Right`), `width`, and `type` (`Push` resizes the Grid, `Over` overlays it).

## Enable the Tool Panel

Set `enableToolPanel` to `true` and choose panels in `toolPanelSettings.toolPanels`.

> ⚠️ The tool panel needs the **`SideBar`** module **plus** the modules of every enabled panel. Inject them with `<Inject services={[...]} />` (last child of `GridComponent`).

| Panel | Required modules |
|-------|------------------|
| `Columns` | `SideBar`, `ColumnChooser` (add `Reorder` for reordering, `Group` and `Aggregate` for the Row Groups and Values drop areas) |
| `Filters` | `SideBar`, `Filter` |
| `Edit` | `SideBar`, `Edit`, `Selection` |
| `Custom` | `SideBar` |

Each item in `toolPanels` is either the panel type name (for example `'Columns'`) or an object. A `Custom` panel needs `id` and `template`. (The typings declare `id` as required on object items, so give one for built-in panels too, or use the name string.)

| `toolPanelSettings` property | Description |
|----------|-------------|
| `toolPanels` | Panels shown in the side bar, in order |
| `position` | `Left` or `Right` (default `Right`; mirrored in RTL) |
| `type` | `Push` (default; opens beside the Grid and shrinks it) or `Over` (opens on top without resizing) |
| `width` | Opened panel width, number or string (default `'280px'`) |
| `hiddenByDefault` | Hides the whole side bar until `toggleSideBar()` is called (default `false`) |
| `defaultToolPanel` | `id` of the panel opened on initial render |

Default `toolPanels` is `['Columns', 'Filters', 'Edit']`. Object items accept `id`, `type`, `headerText`, `iconCss`, `tooltip`, `template`, `visible`, `columns` (field whitelist for Filters/Edit), `showGroupDropArea`, `showAggregateDropArea` and `aggregateTypes`. Built-in ids are `columns`, `filters`, `edit`.

Runtime methods: `openToolPanel(id)`, `closeToolPanel()`, `toggleSideBar(show?)`, `getOpenedToolPanel()`, `isToolPanelShowing()`. Events: `toolPanelOpen`, `toolPanelOpened`, `toolPanelClose`, `toolPanelClosed`, `toolPanelColumnDrop`, `toolPanelColumnDropped` (args `zone`, `action`, `column`, `aggregateType`; `cancel` only on `toolPanelColumnDrop`), `toolPanelCreated`.

```tsx
import { ColumnDirective, ColumnsDirective, GridComponent, Inject, SideBar, ColumnChooser, Reorder, Filter } from '@syncfusion/ej2-react-grids';

function App() {
  return (
    <GridComponent
      dataSource={data}
      height={400}
      enableToolPanel={true}
      allowFiltering={true}
      toolPanelSettings={{ toolPanels: ['Columns', 'Filters'], position: 'Right', type: 'Push', width: 260 }}
    >
      <ColumnsDirective>
        <ColumnDirective field='OrderID' headerText='Order ID' width='120' />
        <ColumnDirective field='CustomerID' headerText='Customer' width='140' />
        <ColumnDirective field='Freight' headerText='Freight' width='120' format='C2' />
      </ColumnsDirective>
      <Inject services={[SideBar, ColumnChooser, Reorder, Filter]} />
    </GridComponent>
  );
}
```

## Columns and Filters Panels

- **Columns panel**: toggle column visibility, drag a column in the list to reorder, and drag columns into two drop areas:
  - **Row Groups** – drop a column to group the Grid by it; remove it to ungroup (needs `Group`).
  - **Values** – drop a column to show a summary such as Sum or Average (needs `Aggregate`).
- **Filters panel**: lists all filterable columns in one panel so filters can be viewed, applied and changed without opening each column's filter menu.

Add `'Columns'` and `'Filters'` to `toolPanels` to use them.

## Edit Panel

Select one or more rows, change a value in the **Edit** panel, and the new value is applied to all selected rows. Use it for bulk updates. Requires `SideBar`, `Edit` and `Selection`.

```tsx
<GridComponent
  dataSource={data}
  enableToolPanel={true}
  editSettings={{ allowEditing: true }}
  selectionSettings={{ type: 'Multiple' }}
  toolPanelSettings={{ toolPanels: ['Edit'] }}
>
  {/* columns, with isPrimaryKey on the key column */}
  <Inject services={[SideBar, Edit, Selection]} />
</GridComponent>
```

## Custom Panel

Add an object with `type: 'Custom'`, a unique `id` and a `template` for application-defined content (summary, notes, links). `headerText` is optional. The template receives `{ grid, panel }`.

```tsx
const customTemplate = () => <div style={{ padding: 12 }}>Total rows: {data.length}</div>;

<GridComponent
  dataSource={data}
  enableToolPanel={true}
  toolPanelSettings={{
    toolPanels: ['Columns', { type: 'Custom', id: 'notes', headerText: 'Notes', template: customTemplate }]
  }}
>
  <Inject services={[SideBar, ColumnChooser]} />
</GridComponent>
```

## Common Pitfalls

- Forgetting `SideBar`, or the module of a listed panel, silently drops that panel.
- The `Edit` panel acts on **selected** rows; without `Selection` and a selected row it has nothing to edit.
- Set a grid `height` so the side bar has a visible area.
