# Excel Export in React Grid

## Table of Contents
- [Overview](#overview)
- [Basic Export](#basic-export)
- [Export Configuration](#export-configuration)
- [Export with Templates](#export-with-templates)
- [Server-Side Export](#server-side-export)

## Overview

Export grid data to Excel format with customization options for formatting, templates, and file naming.

## Basic Export

### Enable Excel Export

```tsx
import { GridComponent, Inject, ExcelExport } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} allowExcelExport={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[ExcelExport]} />
</GridComponent>
```

### Add Export Button

```tsx
import { Toolbar } from '@syncfusion/ej2-react-grids';

function App() {

  const gridRef = useRef<GridComponent>(null);

  const toolbarClick = (args: any) => {
    if (args.item.id === 'Grid_excelexport') {
      gridRef.current!.excelExport();
    }
  };
  
  return (
    <GridComponent
      id='Grid'
      dataSource={data}
      toolbar={['ExcelExport']}
      allowExcelExport={true}
      toolbarClick={toolbarClick}
    >
      {/* columns */}
      <Inject services={[Toolbar, ExcelExport]} />
    </GridComponent>
  );
}
```

### Programmatic Export

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);

  const exportToExcel = () => {
    gridRef.current.excelExport();
  };

  return (
    <div>
      <button onClick={exportToExcel}>Export to Excel</button>

      <GridComponent
        ref={gridRef}
        dataSource={data}
        allowExcelExport={true}
      >
        {/* columns */}
        <Inject services={[ExcelExport]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

## Export Configuration

### Set Export File Name

```tsx
const exportToExcel = () => {
  const excelExportProperties = {
    fileName: 'orders.xlsx'
  };
  gridRef.current.excelExport(excelExportProperties);
};
```

### Export Selected Records

```tsx
const exportSelectedRows = () => {
  const excelExportProperties = {
    dataSource: gridRef.current.getSelectedRecords()
  };
  gridRef.current.excelExport(excelExportProperties);
};
```

### Export Current Page Only

By default all pages (with the active filter/sort) are exported. Use `exportType` for the visible page:

```tsx
gridRef.current.excelExport({ exportType: 'CurrentPage' });  // 'AllPages' (default)
```

Other `ExcelExportProperties`: `header`, `footer`, `theme` (`header`/`record`/`caption` styles), `query`, `multipleExport` (`type: 'AppendToSheet' | 'NewSheet'`, `blankRows`), `hierarchyExportMode` (`'Expanded' | 'All' | 'None'`), `separator` (CSV), `enableFilter`. `excelExport(props, isMultipleExport, workbook, isBlob)` returns a Promise.

### Customize Export Columns

```tsx
const exportToExcel = () => {
  const excelExportProperties = {
    columns: [
      { field: 'OrderID' },
      { field: 'CustomerID' },
      { field: 'Freight' }
    ]
  };
  gridRef.current.excelExport(excelExportProperties);
};
```

## Export with Templates

### Include Column Templates

```tsx
import { ColumnDirective, ColumnsDirective, GridComponent, Inject,
    ExcelExport, Toolbar } from '@syncfusion/ej2-react-grids';
import * as React from 'react';
import { employeeData } from './datasource';

function App() {
    let grid;
    const toolbar = ['ExcelExport'];
    const imageTemplate = (props) => {
        return (
            <div className="image">
                <img
                    src={'data:image/jpeg;base64,' + props.EmployeeImage}
                    alt={props.EmployeeID}
                />
            </div>
        );
    };
    const mailTemplate = (props) => {
        return (
            <div className="link">
                <a href={'mailto:' + props.EmailID}>{props.EmailID}</a>
            </div>
        );
    };
    const toolbarClick = (args) => {
        if (grid && args['item'].id === 'ColumnTemplateGrid_excelexport') {
            grid.excelExport();
        }
    };
    const excelQueryCellInfo = (args) => {
        if (args.column.headerText === 'Employee Image') {
            args.image = {
                base64: args.data.EmployeeImage,
                height: 70,
                width: 70,
            };
        }
        if (args.column.headerText === 'Email ID') {
            args.hyperLink = {
                target: 'mailto:' + args.data.EmailID,
                displayText: args.data.EmailID,
            };
        }
    };
    
    return (
        <GridComponent id="ColumnTemplateGrid" ref={(g) => (grid = g)} dataSource={employeeData}
            toolbar={toolbar} allowExcelExport={true} toolbarClick={toolbarClick} excelQueryCellInfo={excelQueryCellInfo}
            height="260">
            <ColumnsDirective>
                <ColumnDirective headerText="Employee Image" width="180" template={imageTemplate} textAlign="Center" />
                <ColumnDirective field="EmployeeID" headerText="Employee ID" width="125" />
                <ColumnDirective field="FirstName" headerText="Name" width="120" />
                <ColumnDirective field="EmailID" headerText="Email ID" template={mailTemplate} width="170" />
            </ColumnsDirective>
            <Inject services={[Toolbar, ExcelExport]} />
        </GridComponent>
    );
}
export default App;
```

### Custom Export Format

`beforeExcelExport` args include `requestType`, `gridObject`, `cancel`, `isMultipleExport`, `workbook` (only set for multiple export), `isCsv` and `isBlob`. Set `args.cancel = true` to stop the export. `excelExportComplete` receives `{ promise }` (resolving `{ blobData }`) when exported with `isBlob`.

```tsx
const onBeforeExcelExport = (args) => {
  if (!gridRef.current.getCurrentViewRecords().length) args.cancel = true;
};

<GridComponent
  dataSource={data}
  beforeExcelExport={onBeforeExcelExport}
  allowExcelExport={true}
>
  {/* columns */}
  <Inject services={[ExcelExport]} />
</GridComponent>
```

## Server-Side Export

### Enable Server-Side Excel Export

`serverExcelExport(url, headers?)` and `serverCsvExport(url, headers?)` post the grid model to your server endpoint, which builds the file (there is no `actionBegin` request type for this). The server must use the matching Syncfusion server library.

```tsx
const serverExport = () => {
  gridRef.current?.serverExcelExport('https://your-host/api/Grid/ExcelExport');
};
```

## Additional Export Scenarios (official docs)

- CSV: call `csvExport()` instead of `excelExport()`. CSV is plain text: no spanning, formulas, fonts/colors or rotation.
- Toolbar item id is `{gridId}_excelexport` (also `_csvexport`); `id` on the grid is required to match it in `toolbarClick`.
- Include hidden columns: `excelExport({ includeHiddenColumn: true })`.
- Row/column spans: set `args.rowSpan`/`args.colSpan` in `queryCellInfo` (grid) and `args.cell.rowSpan` / `args.colSpan` in `excelQueryCellInfo` (export). Set `gridLines='Both'`.
- Merge duplicate cells: set `enableRowSpan={true}`, merge via `excelQueryCellInfo` (`args.cell.rowSpan`), and reset counters in `excelExportComplete`.
- Cell formulas: use a column `valueAccessor` plus `excelQueryCellInfo` setting `args.cell.formula = '=E2+B2'` (Excel only).
- Extra server params: set `grid.query = new Query().addParams('recordcount', '15')` before `excelExport()` and reset `grid.query = new Query()` in `excelExportComplete`.
- Limits: exporting multiple grids is not supported with server-side export; hierarchy export supports at most 7 nested outline levels (beyond that, exported without outline).

