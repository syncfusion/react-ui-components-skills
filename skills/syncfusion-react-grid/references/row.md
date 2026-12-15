# Row Features in React Grid

## Table of Contents
- [Overview](#overview)
- [Row Templates](#row-templates)
- [Detail Templates](#detail-templates)
- [Row Operations](#row-operations)
- [Row Number Column](#row-number-column)
- [Advanced Features](#advanced-features)

## Overview

Row features provide rich customization options including templates, drag-drop, pinning, spanning, and detail view expansion.

## Row Templates

### Custom Row Template

```tsx
const rowTemplate = (props) => {
  return (
    <tr>
      <td>{props.OrderID}</td>
      <td><strong>{props.CustomerID}</strong></td>
      <td style={{ color: props.Freight > 50 ? 'red' : 'green' }}>
        ${props.Freight.toFixed(2)}
      </td>
    </tr>
  );
};

<GridComponent dataSource={data} rowTemplate={rowTemplate}>
  {/* columns */}
</GridComponent>
```

The template must return a `<tr>`. Format values yourself inside it (e.g. `Internationalization.formatDate(value, { skeleton: 'yMd', type: 'date' })`), since column `format` is not applied.

**Row template limitations** (not supported): filtering, paging, sorting, searching, RTL, export, context menu, state persistence, selection, grouping, editing, frozen rows/columns, virtual/infinite scrolling, column chooser, column menu, detail row, foreign key, resizing, reordering, aggregates, clipboard, adaptive view.

## Detail Templates

### Expand/Collapse Detail View

```tsx
const detailTemplate = (props) => {
  return (
    <div style={{ padding: '20px', backgroundColor: '#f9f9f9' }}>
      <h4>Order Details for {props.OrderID}</h4>
      <p><strong>Customer:</strong> {props.CustomerID}</p>
      <p><strong>Employee:</strong> {props.EmployeeID}</p>
      <p><strong>Ship Country:</strong> {props.ShipCountry}</p>
      <p><strong>Freight:</strong> ${props.Freight}</p>
    </div>
  );
};

<GridComponent dataSource={data} detailTemplate={detailTemplate}>
  {/* columns */}
  <Inject services={[DetailRow]} />
</GridComponent>
```

- Requires the `DetailRow` module. Rows start collapsed.
- Expand programmatically: `grid.detailRowModule.expand(rowIndexOrElement)` (also `collapse`, `expandAll`, `collapseAll`); `grid.detailExpandAll()` / `detailCollapseAll()` also exist. Events: `detailExpand`/`detailCollapse` (cancelable) and `detailExpanded`/`detailCollapsed`.
- `detailTemplateHeight` (default `500`) applies only with `enableDomVirtualization`.
- `detailDataBound` (args: `data`, `detailElement`) lets you render a Syncfusion component into a template placeholder: template returns `<div className='custom-grid' />`, then `new Grid({...}).appendTo(e.detailElement.querySelector('.custom-grid'))`.
- Customize the icons via CSS: `.e-grid .e-icon-grightarrow::before { content: "\e7a9"; }` and `.e-icon-gdownarrow`.
- Not supported with: frozen rows/columns, immutable mode, virtual scrolling, print, row template, row/column spanning, lazy load grouping, state persistence.

### Nested Grid in Detail View

```tsx
const detailTemplate = (props) => {
  const childData = getChildOrders(props.OrderID);

  return (
    <GridComponent dataSource={childData}>
      <ColumnsDirective>
        <ColumnDirective field='ProductCode' headerText='Product' width='150' />
        <ColumnDirective field='Quantity' headerText='Qty' width='100' />
        <ColumnDirective field='Price' headerText='Price' width='100' format='C2' />
      </ColumnsDirective>
    </GridComponent>
  );
};

<GridComponent detailTemplate={detailTemplate}>
  {/* columns */}
</GridComponent>
```

## Row Operations

### Row Drag and Drop

```tsx
import { GridComponent, Inject, RowDD } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} allowRowDragAndDrop={true}>
  <ColumnsDirective>
    {/* columns */}
  </ColumnsDirective>
  <Inject services={[RowDD]} />
</GridComponent>
```

- `rowDropSettings.targetID`: ID of the destination grid/component. Use multiple selection (`selectionSettings={{ type: 'Multiple' }}`) to drag several rows.
- Between grids: set `allowRowDragAndDrop` and `rowDropSettings.targetID` on both grids (each pointing at the other, `id` set on each).
- Hide drag icons / custom reorder: set `targetID` to the grid's own ID, then in `rowDrop` do `args.cancel = true; grid.reorderRows(fromIndexes, args.dropIndex)`.
- To custom components (e.g. TreeGrid): in `rowDrop` cancel, call target `addRecord(args.data[i], rowIndex)` and `grid.deleteRecord('key', args.data[i])` (needs `Edit` with `allowDeleting`).
- Events: `rowDragStartHelper` (cancelable, `args.data`), `rowDragStart`, `rowDrag`, `rowDrop` (`args.rows`, `args.fromIndex`, `args.dropIndex`, `args.data`, `args.target`).
- Not supported with: row template, detail template, hierarchy grid, row pinning, virtual scrolling beyond viewport.

### Row Pinning

`isRowPinned` runs only at initial render; pinned rows sit in a fixed region above content and are excluded from page size (pageSize 10 + 2 pinned = 10 rows below). Pinned rows sync with originals for selection (via primary key — set `isPrimaryKey`), filtering, sorting and CRUD. Dynamic pin/unpin: context menu items `PinRow`/`UnpinRow` (inject `ContextMenu`). Not supported with: column/row spanning, row template, detail template, row drag and drop, grouping, aggregates, cell selection, frozen rows, Excel/PDF export, adaptive UI.

Pin rows to keep them visible:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective,  Inject, Page} from '@syncfusion/ej2-react-grids';
import { data } from './datasource';
import * as React from 'react';

function App() {
    const isRowPinned=(data)=>
    {
      if (data && data.Status === 'Open' && data.Priority === 'Critical') {
        return true;
      }
      return false;
    }
    return (<div className='control-pane'>
      <div className='control-section'>
        <GridComponent dataSource={data} allowPaging={true} pageSettings={ {pageSize:15} } height='200' isRowPinned={isRowPinned}>
          <ColumnsDirective>
            <ColumnDirective field='TaskID' headerText='Task ID' width={100} textAlign='Right' isPrimaryKey={true} />
            <ColumnDirective field='Title' headerText='Title' width={100} />
            <ColumnDirective field='Status' headerText='Status' width={100} />
            <ColumnDirective field='Assignee' headerText='Assignee' width={100} />
            <ColumnDirective field='Priority' headerText='Priority' width={100} />
          </ColumnsDirective>
          <Inject services={[Page]}/>
        </GridComponent>
      </div>
    </div>);
}
export default App;
```

### Row Spanning

Merge cells across rows:

```tsx
const queryCellInfo = (args) => {
  if (args.data.OrderID === 10248 && args.column.field === 'CustomerID') {
    args.rowSpan = 2;  // Span 2 rows
  }
};

<GridComponent queryCellInfo={queryCellInfo}>
  {/* columns */}
</GridComponent>
```

## Row Number Column

A row-number column shows a read-only sequence number for each visible row. It is a regular column with `type='rownumber'`. The column needs no module.

### Enable a Row Number Column

Add a column with `type='rownumber'`. It does not need a `field`, because the grid generates the value.

```tsx
<GridComponent dataSource={orders} allowPaging={true}>
  <ColumnsDirective>
    <ColumnDirective type='rownumber' headerText='#' width='60' />
    <ColumnDirective field='OrderID' headerText='Order ID' width='120' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='160' />
  </ColumnsDirective>
  <Inject services={[Page]} />
</GridComponent>
```

Use the lowercase value `'rownumber'`. The typings document it as `RowNumber`, but the grid compares the type exactly as written, so `'RowNumber'` does not get the column's number or its default width.

### How the Number Is Calculated

The number is the row's position in the current view plus one:

- Without paging, the first row shows `1`, the second `2`, and so on.
- With `allowPaging`, the number continues across pages. Page 2 with a page size of 10 starts at `11`.

The value is generated from the row's index in the rendered data, so it describes the row's position on screen, not a value stored in the record.

### Defaults

When a `rownumber` column does not set them, the grid uses:

| Property | Default |
|----------|---------|
| `width` | `60` |
| `textAlign` | `Right` |

The column is read-only: the typings describe it as "a read-only column with automatically generated row numbers", and there is no field to edit.

### Paging, Sorting and Filtering

The number follows the on-screen order, so it changes whenever the displayed rows change:

- **Sorting** renumbers the rows in their new order.
- **Filtering** and **searching** renumber the rows that remain visible, starting at `1`.
- **Paging** continues the sequence across pages, as described above.

If you need a number that stays with each record, for example an order sequence that survives sorting, store it in the data and bind a normal column to it. The row-number column is not a record key.

### Export

Excel and PDF export write a row-number cell as the exported row's index plus one. The exported number is therefore the position in the exported rows. It does not add the page offset, so an export of page 2 may start at `1` where the screen shows `11`. Check this against your export before relying on it.

### Row Number Pitfalls

- **Do not use a row-number value as a key.** It changes with sorting, filtering and paging. Use `isPrimaryKey` on a data field.
- **Do not set `field` to a data field expecting it to be shown.** The grid writes the sequence number, so the data field is not displayed.
- **Do not expect the number to survive a data reload as the same record.** After `dataSource` changes, the numbers restart from the new row positions.
- **Exports** may not match the on-screen numbers on later pages (see [Export](#export)).

## Advanced Features

### Row Selection and Events

```tsx
const onRowSelected = (args) => {
  console.log('Selected row:', args.data);
  console.log('Row index:', args.rowIndex);
};

const onRowDeselected = (args) => {
  console.log('Deselected row:', args.data);
};

<GridComponent
  allowSelection={true}
  rowSelected={onRowSelected}
  rowDeselected={onRowDeselected}
>
  {/* columns */}
</GridComponent>
```

### Row Click Events

```tsx
const recordClick = (args) => {
  console.log('Row clicked:', args.rowData, args.rowIndex);
};

const recordDoubleClick = (args) => {
  console.log('Row double-clicked');
};

<GridComponent
  recordClick={recordClick}
  recordDoubleClick={recordDoubleClick}
>
  {/* columns */}
</GridComponent>
```

### Conditional Row Styling

Apply CSS classes based on row data:

```tsx
const rowDataBound = (args) => {
  if (args.data.Freight > 50) {
    args.row.classList.add('high-freight');
  } else {
    args.row.classList.add('low-freight');
  }
};

<GridComponent rowDataBound={rowDataBound}>
  {/* columns */}
  <style>{`
    .high-freight { background-color: #ffcccc; }
    .low-freight { background-color: #ccffcc; }
  `}</style>
</GridComponent>
```

### Get Row by Index

```tsx
const getRowData = (rowIndex) => {
  const rowElement = gridRef.current.getRowByIndex(rowIndex); // returns an Element
  return gridRef.current.getRowInfo(rowElement).rowData;       // row data via getRowInfo
};
```

### Row Height Configuration

```tsx
<GridComponent
  dataSource={data}
  rowHeight={32}  // number (px)
>
  {/* columns */}
</GridComponent>
```

### Hide Rows

```tsx
const rowDataBound = (args) => {
  if (args.data.Archived === true) {
    args.row.style.display = 'none';
  }
};

<GridComponent rowDataBound={rowDataBound}>
  {/* columns */}
</GridComponent>
```

`rowSelecting` and `rowDeselecting` fire before the change and are cancelable (`args.cancel = true`).

### Programmatically Select Rows

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);

  const selectAllRows = () => {
    gridRef.current.selectAll();
  };

  const clearRowSelection = () => {
    gridRef.current.clearSelection();
  };

  return (
    <div>
      <button onClick={selectAllRows}>Select All</button>
      <button onClick={clearRowSelection}>Clear Selection</button>

      <GridComponent ref={gridRef} dataSource={data} allowSelection={true}>
        {/* columns */}
      </GridComponent>
    </div>
  );
}

export default App;
```

### Handle Cell Events

```tsx
const onQueryCellInfo = (args) => {
  if (args.data.Freight > 100) {
    args.cell.style.backgroundColor = '#ffe6e6';
  }
};

<GridComponent queryCellInfo={onQueryCellInfo}>
  {/* columns */}
</GridComponent>
```
