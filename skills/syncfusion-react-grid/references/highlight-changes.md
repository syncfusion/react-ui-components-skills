# Highlight Changes in React Grid

## Table of Contents
- [Overview](#overview)
- [Enable Flashing Cells](#enable-flashing-cells)
- [Flash Settings](#flash-settings)
- [Programmatic Flash](#programmatic-flash)
- [Custom Appearance](#custom-appearance)
- [Related APIs](#related-apis)

## Overview

Highlight changes briefly flashes a cell when its value changes, then fades out. It suits real-time dashboards, financial apps and monitoring screens.

## Enable Flashing Cells

Set `enableHighlightOnDataChange` to `true` (default `false`) and inject the `Highlight` module. The grid flashes cells after `setCellValue`, `setRowData` and edit saves.

> ⚠️ One column must have `isPrimaryKey={true}` so the grid can find the changed row.

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Highlight } from '@syncfusion/ej2-react-grids';

function App() {
  const gridRef = React.useRef<GridComponent>(null);
  const update = () => {
    gridRef.current?.setCellValue('AAPL', 'Price', 191.2);
  };
  return (
    <>
      <button onClick={update}>Update prices</button>
      <GridComponent ref={gridRef} dataSource={stocks} enableHighlightOnDataChange={true}>
        <ColumnsDirective>
          <ColumnDirective field='Symbol' isPrimaryKey={true} width='100' />
          <ColumnDirective field='Price' format='C2' width='100' />
          <ColumnDirective field='Volume' width='100' enableHighlightOnDataChange={false} />
        </ColumnsDirective>
        <Inject services={[Highlight]} />
      </GridComponent>
    </>
  );
}
```

Set `enableHighlightOnDataChange={false}` on a column to skip flashing for it.

## Flash Settings

| `highlightSettings` property | Description | Default |
|---|---|---|
| `color` | Any CSS color (use `rgba()` for opacity). Empty uses the theme color | `''` |
| `flashDuration` | Milliseconds the highlight stays visible before fading | `500` |
| `fadeDuration` | Milliseconds to fade back to normal | `1000` |

```tsx
<GridComponent dataSource={stocks} enableHighlightOnDataChange={true}
  highlightSettings={{ color: '#ffd54f', flashDuration: 300, fadeDuration: 800 }}>
```

## Programmatic Flash

`flashCells` flashes without a data change and works even when `enableHighlightOnDataChange` is `false`. Options:

- `rowNodes` – row indexes, row elements, row objects or row data.
- `columns` – field names. With `rowNodes` omitted, the whole column is flashed.
- `highlightSettings` – settings for this call only; they override the grid's.

```tsx
gridRef.current.flashCells({ rowNodes: [0, 1], columns: ['Price'], highlightSettings: { color: '#90caf9' } });
```

## Custom Appearance

The grid adds `e-grid-cell-changed` to a flashed cell and `e-grid-row-changed` to a flashed row, and sets CSS variables you can override:

| CSS variable | Purpose |
|---|---|
| `--e-grid-change-highlight-color` | Highlight color |
| `--e-grid-highlight-flash-duration` | Time visible before fade |
| `--e-grid-highlight-fade-duration` | Fade-out time |

```css
.e-grid {
  --e-grid-change-highlight-color: #c8e6c9;
  --e-grid-highlight-flash-duration: 400ms;
  --e-grid-highlight-fade-duration: 900ms;
}
```

## Related APIs

| API | Kind | Purpose |
|---|---|---|
| `enableHighlightOnDataChange` | Property (grid/column) | Enables flashing |
| `highlightSettings` | Property | Color and durations |
| `isPrimaryKey` | Column property | Identifies the changed row |
| `flashCells` | Method | Flash rows/columns/cells on demand |
| `setCellValue`, `setRowData` | Methods | Updates that trigger a flash |

See also [updating-data.md](updating-data.md).
