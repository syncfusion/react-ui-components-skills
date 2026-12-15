# Printing in React Grid

## Table of Contents
- [Overview](#overview)
- [Basic Printing](#basic-printing)
- [Print Customization](#print-customization)
- [Verified Print API](#verified-print-api-official-docs)

## Overview

Print functionality allows users to print grid data with customizable templates, styling, and layout options.

## Basic Printing

### Enable Print

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Toolbar, Print } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} toolbar={['Print']}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[Toolbar, Print]} />
</GridComponent>
```

The built-in `Print` toolbar item prints directly (no `toolbarClick` needed). `print()` is the programmatic equivalent.

### Programmatic Print

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);

  const printGrid = () => {
    gridRef.current.print();
  };

  return (
    <div>
      <button onClick={printGrid}>Print</button>

      <GridComponent ref={gridRef} dataSource={data}>
        {/* columns */}
        <Inject services={[Print]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

## Print Customization

`print()` takes no arguments. To change what is printed, use `printMode`, `beforePrint` and the other options in "Verified Print API" below.

### Print Styling

```tsx
<>
  <style>{`
    @media print {
      .e-grid {
        font-family: Arial, sans-serif;
      }
      .e-grid .e-table {
        border-collapse: collapse;
      }
      .e-grid .e-th, .e-grid .e-td {
        border: 1px solid #000;
        padding: 8px;
      }
      .no-print {
        display: none;
      }
    }
  `}</style>
  <GridComponent dataSource={data} toolbar={['Print']}>
    {/* columns */}
    <Inject services={[Toolbar, Print]} />
  </GridComponent>
</>
```

## Verified Print API (official docs)

- `printMode`: `'AllPages'` (default) or `'CurrentPage'` (only the visible page).
- `hierarchyPrintMode`: `'Expanded'` (default), `'All'`, `'None'`.
- Events: `beforePrint` (`PrintEventArgs`: `element` is the print grid element, `selectedRows`, `hierarchyPrintMode`, `cancel`) and `printComplete`.
- Row/column virtualization is not supported when printing. For very large data, export to Excel/CSV/PDF and print the file.

### Print only selected rows (beforePrint)

```tsx
import { createElement } from '@syncfusion/ej2-base';
import { PrintEventArgs } from '@syncfusion/ej2-react-grids';

const beforePrint = (e: PrintEventArgs) => {
  const rows = gridRef.current.getSelectedRows();
  if (rows.length) {
    const printGrid = (e.element as any).ej2_instances[0];
    printGrid.getContent().querySelector('tbody').remove();
    const tbody = createElement('tbody');
    rows.forEach((r: Element) => tbody.appendChild(r.cloneNode(true)));
    printGrid.getContentTable().appendChild(tbody);
  }
};
<GridComponent ref={gridRef} toolbar={['Print']} selectionSettings={{ type: 'Multiple' }} beforePrint={beforePrint} />
```

### Show/hide columns only while printing

Set `column.visible` in `toolbarClick` when `args.item.text === 'Print'`, then restore it in `printComplete`.

### Expanded child grids from other pages

Only expanded rows on the current page print by default. Capture state in `actionBegin` (`args.requestType === 'paging'`) using `getPrintGridModel(row.childGrid, 'Expanded')` over `getRowsObject()`, then merge it into `printgrid.expandedRows` inside `grid.on('printGrid-Init', args => ...)`.
