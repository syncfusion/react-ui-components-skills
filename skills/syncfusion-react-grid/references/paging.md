# Paging in React Grid

## Table of Contents
- [Overview](#overview)
- [Enable Paging](#enable-paging)
- [Paging Configuration](#paging-configuration)
- [Pager Customization](#pager-customization)
- [Page Events](#page-events)
- [Programmatic Control](#programmatic-control)

## Overview

Paging divides large datasets into manageable pages, improving load performance and user experience. It displays a specified number of records per page with navigation controls.

> **CSS Requirement:** The Pager (page number buttons, navigation arrows, page-size dropdown) relies on `@syncfusion/ej2-react-grids/styles/material3.css`. If this import is missing from your CSS file, the pager will render without any styling. Always include the full set of CSS imports — see [Getting Started CSS References](getting-started.md#css-references) for the complete list.

## Enable Paging

### Basic Paging Setup

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Page } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} allowPaging={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[Page]} />
</GridComponent>
```

### Without Module Injection

The `Page` module must be injected for paging to work. Without it, the pager will not render.

### Paging Without a Total Record Count

The pager (page numbers and the last-page control) needs `pageSettings.totalRecordsCount`, which the server returns as `count`. There is no count-less option for paging in 35.2.17. For a server that cannot return a total, use infinite scrolling with `infiniteScrollSettings.enableCountLessMode: true` instead (see [scrolling](scrolling.md)).

```tsx
// ❌ This won't work
<GridComponent dataSource={data} allowPaging={true}>
  {/* columns */}
</GridComponent>

// ✅ This will work
<GridComponent dataSource={data} allowPaging={true}>
  {/* columns */}
  <Inject services={[Page]} />
</GridComponent>
```

## Paging Configuration

### Configure Page Settings

```tsx
const pageSettings = {
  pageSize: 12,        // Records per page (default: 12)
  pageCount: 5,        // Numeric buttons shown in pager (default: 8)
  currentPage: 1,      // Currently active page
  pageSizes: [10, 20, 30, 40], // true or an array shows the page-size dropdown (default: false)
  enableQueryString: true  // Append page to URL query string (default: false)
};

<GridComponent dataSource={data} pageSettings={pageSettings} allowPaging={true}>
  {/* columns */}
  <Inject services={[Page]} />
</GridComponent>
```

### Change Page Size

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);

  const changePageSize = (size) => {
    gridRef.current.pageSettings.pageSize = size;
  };

  return (
    <div>
      <button onClick={() => changePageSize(10)}>10 per page</button>
      <button onClick={() => changePageSize(20)}>20 per page</button>
      <button onClick={() => changePageSize(50)}>50 per page</button>

      <GridComponent ref={gridRef} dataSource={data} allowPaging={true}>
        {/* columns */}
        <Inject services={[Page]} />
      </GridComponent>
    </div>
  );
}
```

### Set Initial Page

```tsx
const pageSettings = {
  pageSize: 12,
  currentPage: 2  // Start on page 2
};

<GridComponent dataSource={data} pageSettings={pageSettings} allowPaging={true}>
  {/* columns */}
  <Inject services={[Page]} />
</GridComponent>
```

## Server-Side Paging

### Enable Server-Side Paging with DataManager

```tsx
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

function GridWithServerPaging() {
  const data = new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  });

  return (
    <GridComponent
      dataSource={data}
      allowPaging={true}
      pageSettings={{ pageSize: 20 }}
    >
      <ColumnsDirective>
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
        <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
        <ColumnDirective field='Freight' headerText='Freight' format='C2' />
      </ColumnsDirective>
      <Inject services={[Page]} />
    </GridComponent>
  );
}

export default GridWithServerPaging;
```

### Server Endpoint Expectations

With `UrlAdaptor` the grid POSTs a JSON body containing `skip`, `take` and `requiresCounts` (`ODataAdaptor` uses `$skip`/`$top`/`$inlinecount`). The server returns the page of records plus the total count:

```
POST /api/orders   { "skip": 0, "take": 20, "requiresCounts": true, ... }

Response:
{
  "result": [
    { "OrderID": 10248, "CustomerID": "VINET", ... },
    ...
  ],
  "count": 830  // Total records available
}
```

### Handle Paging Events

```tsx
const onActionComplete = (args) => {
  if (args.requestType === 'paging') {
    console.log('Current page:', args.currentPage);
  }
};

const onActionBegin = (args) => {
  if (args.requestType === 'paging') {
    console.log('Navigating to page:', args.currentPage);
  }
};

<GridComponent
  dataSource={data}
  pageSettings={{ pageSize: 20 }}
  actionComplete={onActionComplete}
  actionBegin={onActionBegin}
  allowPaging={true}
>
  {/* columns */}
  <Inject services={[Page]} />
</GridComponent>
```

### Jump to Page Programmatically

```tsx
import React, { useRef } from 'react';

function GridWithPageNavigation() {
  const gridRef = useRef(null);

  const goToPage = (pageNumber) => {
    gridRef.current.goToPage(pageNumber); // goToPageAsync(n) returns a Promise
  };

  const goToFirstPage = () => {
    goToPage(1);
  };

  const goToLastPage = () => {
    const totalPages = Math.ceil(
      gridRef.current.pageSettings.totalRecordsCount /
      gridRef.current.pageSettings.pageSize
    );
    goToPage(totalPages);
  };

  return (
    <div>
      <button onClick={goToFirstPage}>First Page</button>
      <button onClick={goToLastPage}>Last Page</button>
      <input
        type='number'
        placeholder='Go to page...'
        onChange={(e) => goToPage(parseInt(e.target.value))}
      />

      <GridComponent
        ref={gridRef}
        dataSource={data}
        allowPaging={true}
        pageSettings={{ pageSize: 20 }}
      >
        {/* columns */}
        <Inject services={[Page]} />
      </GridComponent>
    </div>
  );
}

export default GridWithPageNavigation;
```

## Pager Customization

### Custom Pager Template

```tsx
const pagerTemplate = () => {
  return (
    <div className='custom-pager'>
      <span>Showing page</span>
      <input type='text' />
      <span>of</span>
      <span>{/* total pages */}</span>
    </div>
  );
};

<GridComponent dataSource={data} allowPaging={true} pagerTemplate={pagerTemplate}>
  {/* columns */}
</GridComponent>
```

### Hide Pager

There is no `showPagerContainer` property. Set `allowPaging={false}`, or hide the pager with CSS (`.e-grid .e-gridpager { display: none; }`) while keeping paging active.

### Pager Style Customization

Put CSS in a stylesheet (not inside `GridComponent`):

```css
.e-grid .e-gridpager { background-color: #f5f5f5; }
.e-grid .e-pager .e-currentitem { background-color: #007bff; color: white; }
```

## Page Events

### Page Change Event

```tsx
const onActionComplete = (args) => {
  if (args.requestType === 'paging') {
    console.log('Page changed to:', args.currentPage);
  }
};

<GridComponent dataSource={data} allowPaging={true} actionComplete={onActionComplete}>
  {/* columns */}
  <Inject services={[Page]} />
</GridComponent>
```

## Programmatic Control

### Navigate to Specific Page

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);
  const inputRef = useRef(null);

  const goToPage = (pageNumber) => {
    gridRef.current.goToPage(pageNumber);
  };

  return (
    <div>
      <input type='number' ref={inputRef} />
      <button onClick={() => goToPage(parseInt(inputRef.current.value, 10))}>Go</button>

      <GridComponent ref={gridRef} dataSource={data} allowPaging={true}>
        {/* columns */}
        <Inject services={[Page]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

### Get Current Page Info

```tsx
const getCurrentPageInfo = () => {
  const pageSettings = gridRef.current.pageSettings;
  return {
    currentPage: pageSettings.currentPage,
    pageSize: pageSettings.pageSize,
    totalRecords: gridRef.current.totalRecordsCount
  };
};
```

### Paging with Remote Data

```tsx
const pageSettings = {
  pageSize: 20,
  enableQueryString: true // Include page in URL query
};

<GridComponent
  dataSource={remoteDataManager}
  pageSettings={pageSettings}
  allowPaging={true}
>
  {/* columns */}
  <Inject services={[Page]} />
</GridComponent>
```

### Server-Side Paging

With a remote `DataManager` the grid requests each page automatically; no manual `fetch` or `setProperties` is needed. For custom binding without an adaptor, bind `dataSource={{ result, count }}` and handle the `dataStateChange` event.
