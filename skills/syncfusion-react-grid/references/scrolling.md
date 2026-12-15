# Scrolling in React Grid

## Table of Contents
- [Overview](#overview)
- [Standard Scrolling](#standard-scrolling)
- [Virtual Scrolling](#virtual-scrolling)
- [Infinite Scrolling](#infinite-scrolling)
- [Infinite Scrolling Without a Total Count](#infinite-scrolling-without-a-total-count)
- [Viewport Row Model](#viewport-row-model)
- [Configuration](#configuration)

## Overview

Related props: `enableVirtualization` (row), `enableColumnVirtualization`, `enableInfiniteScrolling`, `enableVirtualMaskRow` (shimmer, default `true`), `enableStickyHeader` (keep headers visible on page scroll), `enableDomVirtualization` (see [dom-virtualization.md](dom-virtualization.md)). Scrolling modes determine how the grid handles large datasets. Options include standard, virtual, and infinite scrolling for optimal performance.

## Standard Scrolling

Default scrolling behavior:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} height='400'>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
</GridComponent>
```

### Set Grid Height

```tsx
<GridComponent dataSource={data} height='500'>
  {/* columns */}
</GridComponent>
```

### Set Grid Width

```tsx
<GridComponent dataSource={data} width='100%' height='500'>
  {/* columns */}
</GridComponent>
```

## Virtual Scrolling

Load and render only visible rows for large datasets (10,000+ rows). Requires `VirtualScroll` module:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, VirtualScroll } from '@syncfusion/ej2-react-grids';

<GridComponent
  dataSource={largeData}
  enableVirtualization={true}
  height='500'
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[VirtualScroll]} />
</GridComponent>
```

### Virtual Scrolling with Grouping

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, VirtualScroll, Group } from '@syncfusion/ej2-react-grids';

<GridComponent
  dataSource={data}
  enableVirtualization={true}
  allowGrouping={true}
  height='500'
>
  {/* columns */}
  <Inject services={[VirtualScroll, Group]} />
</GridComponent>
```

## Infinite Scrolling

Load data on demand as user scrolls. Requires `InfiniteScroll` module:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, InfiniteScroll } from '@syncfusion/ej2-react-grids';

<GridComponent
  dataSource={remoteDataManager}
  enableInfiniteScrolling={true}
  infiniteScrollSettings={{ enableCache: true }}
  pageSettings={{ pageSize: 50 }}
  height='500'
>
  {/* columns */}
  <Inject services={[InfiniteScroll]} />
</GridComponent>
```

### Infinite Scrolling Configuration

```tsx
const infiniteScrollSettings = {
  enableCache: true,         // Cache loaded data (default false)
  maxBlocks: 5,              // Max blocks kept in the grid when caching (default 3)
  initialBlocks: 3,          // Blocks rendered initially (default 3); a block = one pageSize
  enableCountLessMode: false // Infinite scroll without a total record count from server
};

<GridComponent
  dataSource={remoteDataManager}
  enableInfiniteScrolling={true}
  infiniteScrollSettings={infiniteScrollSettings}
  pageSettings={{ pageSize: 50 }}
>
  {/* columns */}
</GridComponent>
```

### Infinite Scrolling Without a Total Count

Set `enableCountLessMode: true` when the server cannot or should not return a total record count. The grid then decides whether more data exists from the response itself, not from `count`.

```tsx
<GridComponent
  dataSource={remoteDataManager}
  enableInfiniteScrolling={true}
  infiniteScrollSettings={{ enableCountLessMode: true, initialBlocks: 3 }}
  pageSettings={{ pageSize: 50 }}
>
  {/* columns */}
  <Inject services={[InfiniteScroll]} />
</GridComponent>
```

How the end of the data is detected (in this order):
- If the response has a boolean `hasMore`, the grid uses it.
- Otherwise, if the response has a `nextToken`, the grid treats more data as available.
- Otherwise, more data is available only when the returned rows fill the requested block. A block is `pageSize` rows; the first request asks for `pageSize × initialBlocks` rows.
- A missing `count`, or a `count` of `0` or less, makes the grid use this detection in count-less mode.

Server contract: return `{ result, count }` for `UrlAdaptor` and include `hasMore` (or `nextToken`) when the last block can be full. Without either, the grid stops only at a short block, so a final block that exactly matches the page size produces one extra empty request.

## Viewport Row Model

The Grid renders only the rows inside the active viewport instead of all records, reducing DOM size and memory use. By default it uses DOM virtualization to keep just the visible rows in the DOM. Paging, infinite scrolling and virtual scrolling are all built on this viewport-driven rendering.

With remote data, records are requested on demand and the server returns the requested result set; the Grid then renders only the rows visible in the viewport, however many records come back. Server-side sorting, filtering, searching and paging are sent as part of the query.

### Viewport buffer

`domVirtualizationSettings.rowBuffer` sets how many extra rows are rendered outside the visible viewport to keep scrolling smooth. The default is `5`.

```tsx
<GridComponent dataSource={data} height={400} domVirtualizationSettings={{ rowBuffer: 10 }}>
  {/* columns */}
</GridComponent>
```

### Server-side operations with custom binding

Handle the `dataStateChange` event to apply filter, sort and paging details to your data source and supply only the requested records (as `{ result, count }`) back to the Grid. See [data-binding.md](data-binding.md) for custom binding and [dom-virtualization.md](dom-virtualization.md) for DOM virtualization.

## Configuration

### Scrollbar Styling

```tsx
<GridComponent dataSource={data} height='500'>
  {/* columns */}
  <style>{`
    .e-grid .e-gridscroll {
      scrollbar-width: thin;
      scrollbar-color: #888 #f1f1f1;
    }
    .e-grid .e-gridscroll::-webkit-scrollbar {
      width: 8px;
    }
    .e-grid .e-gridscroll::-webkit-scrollbar-track {
      background: #f1f1f1;
    }
    .e-grid .e-gridscroll::-webkit-scrollbar-thumb {
      background: #888;
      border-radius: 4px;
    }
  `}</style>
</GridComponent>
```

### Performance Tuning Guide

Optimize scrolling for different dataset sizes:

```tsx
// For 1,000 - 10,000 rows: Use Pagination
<GridComponent
  dataSource={data}
  allowPaging={true}
  pageSettings={{ pageSize: 50 }}
/>

// For 10,000 - 100,000 rows: Use Virtual Scrolling  
<GridComponent
  dataSource={data}
  enableVirtualization={true}
  height='500'
  pageSettings={{ pageSize: 100 }}
/>

// For 100,000+ rows: Use Infinite Scrolling (or DOM virtualization, see dom-virtualization.md)
<GridComponent
  dataSource={remoteData}
  enableInfiniteScrolling={true}
  height='500'
  pageSettings={{ pageSize: 200 }}
/>
```

### Virtual Scrolling Limitations

Per the official docs:
- **Row virtualization** is incompatible with batch editing, detail template, row template, rowspan, autofill, hierarchy grid, and cell-based selection. Group expand/collapse state isn't persisted for remote data. For incompatible scenarios use paging (compatible with all features). Text wrap / variable row heights are unsupported (set a fixed `.e-grid .e-row { height: 2em; }`). Copy-paste and drag-drop only cover rows in the viewport; aggregates/group totals reflect only loaded rows. A static `height` on the grid or its parent is required.
- **Column virtualization** (`enableColumnVirtualization`): column `width` must be in pixels (no %); column selection and frozen columns apply only to viewport columns; cell selection and Ctrl+Home/Ctrl+End are unsupported. Incompatible with grouping, column spanning, batch editing, stacked header, row/detail template, hierarchy grid, autofill. Resizing, reordering, auto-fit, print, clipboard work within the viewport.
- **Infinite scrolling** limits: default `initialBlocks` is 3 (each block = one `pageSize`; the typings' grid-level default string says 5/5 but the settings class says 3/3); needs a static `height` (hierarchy/detail template default to 300px); `selectRow`/`selectRows` programmatic selection unsupported; in cache mode cell selection isn't persisted and group rows can't collapse; lazy-load grouping doesn't support cache mode; incompatible with batch editing, row/column spanning, row template, row virtualization, autofill; remote-data row drag-drop changes are UI-only (persist via `rowDrop`).
- **Browser height limit**: grid height = total records × `rowHeight`; browsers cap this (~22.3M px), so records beyond it (e.g. 1M rows × 30px) are unreachable. Mitigate by loading data in segments, reducing `rowHeight`, or using paging.

### Scroll to Row

```tsx
import React, { useRef } from 'react';

function GridWithScrollNavigation() {
  const gridRef = useRef(null);

  const scrollToRow = (rowIndex) => {
    const row = gridRef.current.getRowByIndex(rowIndex);
    if (row) {
      row.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }
  };

  const scrollToCell = (rowIndex, columnIndex) => {
    const cell = gridRef.current.getCellFromIndex(rowIndex, columnIndex);
    if (cell) {
      cell.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
    }
  };

  const scrollToTop = () => {
    const contentDiv = gridRef.current.getContent();
    contentDiv.scrollTop = 0;
  };

  const scrollToBottom = () => {
    const contentDiv = gridRef.current.getContent();
    contentDiv.scrollTop = contentDiv.scrollHeight;
  };

  return (
    <div>
      <button onClick={() => scrollToRow(0)}>Go to First Row</button>
      <button onClick={() => scrollToRow(100)}>Go to Row 100</button>
      <button onClick={() => scrollToCell(50, 2)}>Go to Row 50, Col 2</button>
      <button onClick={scrollToTop}>Scroll to Top</button>
      <button onClick={scrollToBottom}>Scroll to Bottom</button>

      <GridComponent ref={gridRef} dataSource={data} height='500'>
        {/* columns */}
      </GridComponent>
    </div>
  );
}

export default GridWithScrollNavigation;
```

### Frozen Columns with Scrolling

```tsx
<GridComponent dataSource={data} height='500'>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' freeze='Left' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
    {/* more columns that will scroll */}
  </ColumnsDirective>
  <Inject services={[Freeze]} />
</GridComponent>
```