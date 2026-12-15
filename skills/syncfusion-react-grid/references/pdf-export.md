# PDF Export in React Grid

## Table of Contents
- [Overview](#overview)
- [Basic Export](#basic-export)
- [PDF Configuration](#pdf-configuration)
- [Headers and Footers](#headers-and-footers)
- [Server-Side Export](#server-side-export)

## Overview

Export grid data to PDF format with customization for headers, footers, styling, and page layout.

## Basic Export

### Enable PDF Export

```tsx
import { GridComponent, Inject, PdfExport } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} allowPdfExport={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[PdfExport]} />
</GridComponent>
```

### Add Export Button

```tsx
<GridComponent
  dataSource={data}
  toolbar={['PdfExport']}
  allowPdfExport={true}
>
  {/* columns */}
  <Inject services={[Toolbar, PdfExport]} />
</GridComponent>
```

### Programmatic Export

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);

  const exportToPdf = () => {
    gridRef.current.pdfExport();
  };

  return (
    <div>
      <button onClick={exportToPdf}>Export to PDF</button>

      <GridComponent ref={gridRef} dataSource={data} allowPdfExport={true}>
        {/* columns */}
        <Inject services={[PdfExport]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

## PDF Configuration

### Set File Name and Title

```tsx
const pdfExportProperties = {
  fileName: 'orders.pdf'
};
gridRef.current.pdfExport(pdfExportProperties);
```

### Page Orientation

```tsx
const pdfExportProperties = {
  fileName: 'orders.pdf',
  pageOrientation: 'Landscape'  // or 'Portrait'
};
gridRef.current.pdfExport(pdfExportProperties);
```

### Page Size

```tsx
const pdfExportProperties = {
  pageOrientation: 'Landscape',
  pageSize: 'A4'  // A4, A3, A5, Letter, Legal, etc.
};
gridRef.current.pdfExport(pdfExportProperties);
```

Other `PdfExportProperties`: `columns`, `includeHiddenColumn`, `exportType` (`'AllPages'` default | `'CurrentPage'`), `theme` (`header`/`record`/`caption`), `query`, `hierarchyExportMode`, `allowHorizontalOverflow`, `multipleExport`. Header/footer `contents[].type` is `'Text' | 'Image' | 'Line' | 'PageNumber'`. `pdfExport(props, isMultipleExport, pdfDoc, isBlob)` returns a Promise. `beforePdfExport` args include `cancel`.

### Export Selected Records

```tsx
const exportSelectedRows = () => {
  const pdfExportProperties = {
    dataSource: gridRef.current.getSelectedRecords()
  };
  gridRef.current.pdfExport(pdfExportProperties);
};
```

## Headers and Footers

### Add Page Header

```tsx
const pdfExportProperties = {
  header : {
    fromTop: 0,
    height: 60,
    contents: [
      {
        type: 'Text',
        value: 'Orders Report',
        position: { x: 150, y: 50 },
        style: { fontSize: 20, textBrushColor: '#000000' }
      }
    ]
  }
};

gridRef.current.pdfExport(pdfExportProperties);
```

### Add Page Footer

```tsx
const pdfExportProperties = {
  footer : {
    fromBottom: 160,
    height: 60,
    contents: [
      {
        type: 'Text',
        type: 'PageNumber',
        pageNumberType: 'Numeric',
        format: 'Page {$current} of {$total}',
        position: { x: 250, y: 20 },
        size: { height: 20, width: 100 },
        style: { textBrushColor: '#000000', fontSize: 10 }
      }
    ]
  }
};

gridRef.current.pdfExport(pdfExportProperties);
```

### Add Custom Logo

```tsx
const pdfExportProperties = {
  header : {
    height: 80,
    contents: [
      {
        type: 'Image',
        src: 'data:image/png;base64,...',  // base64 data URL
        position: { x: 10, y: 10 },
        size: { height: 50, width: 50 }
      },
      {
        type: 'Text',
        value: 'Company Orders',
        position: { x: 80, y: 20 }
      }
    ]
  }
};

gridRef.current.pdfExport(pdfExportProperties);
```

## Additional Export Scenarios (official docs)

- Toolbar item id is `{gridId}_pdfexport`; set an `id` on the grid and `allowPdfExport={true}`.
- Row/column spans: set `args.rowSpan`/`args.colSpan` in `queryCellInfo` (grid) and `args.cell.rowSpan` / `args.colSpan` in `pdfQueryCellInfo` (export). Set `gridLines='Both'`.
- Remove the header row: in `pdfHeaderQueryCellInfo` set `args.cell.value = ''` and `args.cell.height = ''`.
- Other export events: `pdfQueryCellInfo`, `pdfHeaderQueryCellInfo`, `pdfExportComplete` (use it to reset spinner/merge state).
- Exporting multiple grids is not supported with server-side export.

## Server-Side Export

### Server-Side PDF Export

`serverPdfExport(url, headers?)` posts the grid model to your server endpoint, which builds the PDF (there is no `actionBegin` request type for this). The server must use the matching Syncfusion server library.

```tsx
gridRef.current?.serverPdfExport('https://your-host/api/Grid/PdfExport');
```

### Export with Summary

```tsx
const pdfExportProperties = {
  dataSource: gridRef.current.getCurrentViewRecords(),
  footer : {
    height: 80,
    contents: [
      {
        type: 'Text',
        value: `Total Records: ${gridRef.current.getCurrentViewRecords().length}`,
        position: { x: 200, y: 20 }
      },
      {
        type: 'Text',
        value: `Exported on: ${new Date().toLocaleDateString()}`,
        position: { x: 200, y: 40 }
      }
    ]
  }
};

gridRef.current.pdfExport(pdfExportProperties);
```
