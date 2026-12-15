# Status Bar in React Grid

## Table of Contents
- [Overview](#overview)
- [Enable the Status Bar](#enable-the-status-bar)
- [Built-in Panels](#built-in-panels)
- [Selected Cell Aggregates](#selected-cell-aggregates)
- [Value Formatting](#value-formatting)
- [Custom Panel](#custom-panel)
- [Runtime Access](#runtime-access)

## Overview

The Status Bar is a configurable area that displays live grid information: row counts, selected row count and selected-cell aggregates, plus custom panels. It updates automatically when data, filtering or selection changes.

## Enable the Status Bar

Set `enableStatusBar` to `true` and configure panels in `statusBarSettings.items`. Each item has:

| Item field | Purpose |
|---|---|
| `type` | Panel type (see below) |
| `position` | `Left`, `Center` or `Right` section of the bar (default `Right`) |
| `key` | Unique non-empty key; registers the panel for `getStatusPanel(key)`. Items without a key are omitted; for duplicates the first wins |
| `statusPanelParams` | Panel options: `label`, `aggregateFunctions`, `valueFormatter`, `template`, `data` |

```tsx
<GridComponent
  dataSource={data}
  height={350}
  enableStatusBar={true}
  allowFiltering={true}
  statusBarSettings={{
    items: [
      { type: 'TotalAndFilteredRowCount', position: 'Left', key: 'rows' },
      { type: 'SelectedRowCount', position: 'Right', key: 'selected' }
    ]
  }}
>
  {/* columns */}
  <Inject services={[Filter]} />
</GridComponent>
```

> The typings include a `StatusBar` module (`statusBarModule`). Inject `StatusBar` (exported from `@syncfusion/ej2-react-grids`) along with the modules of the features you combine with it (for example `Filter` or `Selection`). Without it the bar is not expected to render.

## Built-in Panels

| `type` | Shows |
|---|---|
| `TotalRowCount` | Total rows in the grid |
| `FilteredRowCount` | Rows after filtering |
| `TotalAndFilteredRowCount` | Both total and filtered counts |
| `SelectedRowCount` | Number of selected rows |
| `SelectedCellAggregates` | Aggregates of selected cells |
| `Custom` | Content from `statusPanelParams.template` |

## Selected Cell Aggregates

Enable **cell selection** and select multiple numeric cells. Choose the aggregates in `statusPanelParams.aggregateFunctions` (Sum, Avg, Min, Max, Count).

```tsx
<GridComponent
  dataSource={data}
  enableStatusBar={true}
  selectionSettings={{ mode: 'Cell', type: 'Multiple' }}
  statusBarSettings={{
    items: [{
      type: 'SelectedCellAggregates',
      position: 'Right',
      key: 'agg',
      statusPanelParams: { aggregateFunctions: ['Avg', 'Min', 'Max'] }
    }]
  }}
>
  <Inject services={[Selection]} />
</GridComponent>
```

## Value Formatting

Use `statusPanelParams.valueFormatter` to control how a value renders. It receives one object `{ value, panelType, locale, grid }` and returns a string.

```tsx
{
  type: 'TotalRowCount',
  position: 'Left',
  key: 'total',
  statusPanelParams: { valueFormatter: ({ value }: { value: number }) => value.toLocaleString() }
}
```

## Custom Panel

Use `type: 'Custom'` and `statusPanelParams.template`: a string or a function receiving `{ grid, totalCount, filteredCount, selectedCount, selectedCellData }` that returns a string, an `HTMLElement` or a Promise of either. Extra values can be passed in `statusPanelParams.data`.

```tsx
{
  type: 'Custom', position: 'Center', key: 'info',
  statusPanelParams: { template: (ctx: any) => `${ctx.selectedCount} of ${ctx.totalCount} selected` }
}
```

## Runtime Access

`getStatusPanel(key)` returns the panel's `HTMLElement`, or `null`, using the `key` given in the item.

```tsx
const panel = gridRef.current?.getStatusPanel('rows');
```

## Common Pitfalls

- Give every item a unique `key`; without it the panel can't be retrieved at runtime.
- `SelectedCellAggregates` shows nothing unless cell selection is enabled and numeric cells are selected.
