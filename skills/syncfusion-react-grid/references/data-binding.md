# Data Binding in React Grid

## Table of Contents
- [Overview](#overview)
- [Local Data Binding](#local-data-binding)
- [Remote Data Binding](#remote-data-binding)
- [DataManager Configuration](#datamanager-configuration)
- [Loading Indicators](#loading-indicators)
- [Handling Data Source Changes](#handling-data-source-changes)
- [Redux Service Binding](#redux-service-binding)

## Overview

Data binding is the process of connecting the Grid component to a data source. The React Grid supports both local data (JavaScript arrays) and remote data (REST API services) through the DataManager component.

## ⚠️ Data Source Selection Rule — Choose the Right Approach

**Always default to local array data unless the prompt explicitly mentions a remote API, REST endpoint, or server-side data source.**

| Scenario | Use | How |
|----------|-----|-----|
| Prompt provides sample data, static list, or does NOT mention an API | **Local array** | `dataSource={data}` where `data` is a plain JS array |
| Prompt explicitly mentions REST API, remote endpoint, server-side, or URL | **DataManager** | `dataManager = new DataManager({ url: '...', adaptor: new UrlAdaptor() })` |

- ✅ **Local array**: Used when data is hardcoded, provided inline, or when no remote source is mentioned. No imports from `@syncfusion/ej2-data` needed.
- ✅ **DataManager**: Used **only** when the prompt explicitly mentions connecting to a REST API, remote URL, or server-side data source.
- ❌ **Never** use `DataManager` with a remote URL when the prompt asks for local/static data — it will cause data not to load because the URL does not exist.

## Local Data Binding

### Binding Array Data

The simplest way to bind data is to pass a JavaScript array to the `dataSource` property:

```tsx
import { ColumnDirective, ColumnsDirective, GridComponent } from '@syncfusion/ej2-react-grids';
import React from 'react';

const data = [
  { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
  { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 },
  { OrderID: 10250, CustomerID: 'HANAR', Freight: 65.83 }
];

function App() {
  return (
    <GridComponent dataSource={data}>
      <ColumnsDirective>
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
        <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
        <ColumnDirective field='Freight' headerText='Freight' width='120' format='C2' />
      </ColumnsDirective>
    </GridComponent>
  );
}

export default App;
```

### Dynamic Data Updates

Update grid data dynamically using state management:

```tsx
import { ColumnDirective, ColumnsDirective, GridComponent } from '@syncfusion/ej2-react-grids';
import React, { useState } from 'react';

function App() {
  const [gridData, setGridData] = useState([
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 }
  ]);

  const addRow = () => {
    setGridData([...gridData, { OrderID: 10251, CustomerID: 'VICTE', Freight: 41.34 }]);
  };

  return (
    <div>
      <button onClick={addRow}>Add Row</button>
      <GridComponent dataSource={gridData}>
        <ColumnsDirective>
          <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
          <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
          <ColumnDirective field='Freight' headerText='Freight' width='120' format='C2' />
        </ColumnsDirective>
      </GridComponent>
    </div>
  );
}

export default App;
```

## Remote Data Binding

### Remote DataManager Quick Checklist

> **Only use DataManager when the prompt explicitly mentions a REST API, remote endpoint, or server-side data. For local/static data use a plain array.**

1. Import `DataManager` and the appropriate adaptor from `@syncfusion/ej2-data`
2. **Always replace the `url` with the actual API endpoint** — never leave a placeholder or demo URL
3. **Match `field` names on `<ColumnDirective>` exactly to the JSON property names returned by the API** — any mismatch causes empty columns
4. Choose the correct adaptor based on your API response shape:
   - `UrlAdaptor` → API returns `{ result: [...], count: N }`
   - `WebApiAdaptor` → API returns a plain array or `{ Items: [...], Count: N }`
   - `ODataV4Adaptor` → API returns `{ value: [...], '@odata.count': N }`
5. For paging with `UrlAdaptor`, the API **must** return a `count` field with the total record count — without it the pager shows incorrect page numbers
6. Add `loadingIndicator={{ indicatorType: 'Spinner' }}` or `'Shimmer'` **only when** the prompt asks for a loading indicator or the scenario explicitly involves async API fetching — never add it for local data
7. With `UrlAdaptor`, all operations (filter, search, sort, page) are **automatically sent server-side** — inject `Filter`, `Search`, `Sort`, `Page` modules as normal; no custom query logic needed
8. For server-side error handling use the `actionFailure` event: `<GridComponent actionFailure={(args) => console.error(args.error)} />`

### Using DataManager

Connect to remote REST API endpoints using DataManager:

```tsx
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { ColumnDirective, ColumnsDirective, GridComponent, Inject, Page } from '@syncfusion/ej2-react-grids';
import React from 'react';

function App() {
  const data = new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor()
  });

  return (
    <GridComponent dataSource={data} allowPaging={true}>
      <ColumnsDirective>
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
        <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
        <ColumnDirective field='Freight' headerText='Freight' width='120' format='C2' />
      </ColumnsDirective>
      <Inject services={[Page]} />
    </GridComponent>
  );
}

export default App;
```

### Adaptor Types

The Grid supports multiple adaptor types for different backend architectures:

**1. UrlAdaptor** - Server that accepts the DataManager POST body (filter/sort/page parameters)

```tsx
const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});
```

**2. ODataV4Adaptor** - OData v4 services

```tsx
import { ODataV4Adaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'url',
  adaptor: new ODataV4Adaptor()
});
```

**3. WebApiAdaptor** - ASP.NET Web API

```tsx
import { WebApiAdaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'url',
  adaptor: new WebApiAdaptor(),
  crossDomain: true
});
```

**4. GraphQLAdaptor** - GraphQL endpoints

```tsx
import { GraphQLAdaptor } from '@syncfusion/ej2-data';

const data = new DataManager({
  url: 'url',
  adaptor: new GraphQLAdaptor({
    response: { result: 'orders.result', count: 'orders.count' },
    query: `query OrdersData($datamanager: DataManagerInput) {
      orders(datamanager: $datamanager) {
        count
        result { OrderID CustomerID Freight }
      }
    }`
  })
});
```

For detailed examples of all adaptor types, see [references/adaptors.md](adaptors.md)

### Error Handling

Handle data loading errors with `actionFailure`. Create the `DataManager` outside the component (or in `useMemo`) so a re-render does not recreate it and reload the grid:

```tsx
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';
import { GridComponent, Inject, Page } from '@syncfusion/ej2-react-grids';
import React, { useState } from 'react';

const data = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

function App() {
  const [error, setError] = useState(null);

  const handleActionFailure = (args) => {
    console.error('Data loading failed:', args.error);
    setError('Failed to load data. Please try again.');
  };

  return (
    <div>
      {error && <div style={{ color: 'red' }}>{error}</div>}
      
      <GridComponent
        dataSource={data}
        actionFailure={handleActionFailure}
        allowPaging={true}
      >
        {/* columns */}
        <Inject services={[Page]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

### Loading States

The grid shows its own indicator while it fetches data; see [Loading Indicators](#loading-indicators) (`loadingIndicator.indicatorType` is `'Spinner'` or `'Shimmer'`). To control it manually, call `showSpinner()` / `hideSpinner()` on the grid instance.

### Custom Adaptor

Create a custom adaptor for specialized data handling:

```tsx
import { DataManager, DataResult, Query, UrlAdaptor } from '@syncfusion/ej2-data';

class CustomAdaptorExample extends UrlAdaptor {
  // Override processResponse to transform data
  processResponse(data: DataResult, ds?: DataManager, query?: Query, xhr?: Request, request?: Object): DataResult {
    const result: any = super.processResponse(data, ds, query, xhr, request);
    result.result = result.result.map((item: any) => ({ ...item, processed: true }));
    return result;
  }
}

// Use in DataManager
const dataManager = new DataManager({
  url: 'url',
  adaptor: new CustomAdaptorExample(),
  crossDomain: true
});
```

### Cache Support

Turn on caching in the `DataManager` options. The data manager wraps the adaptor in a `CacheAdaptor`, which keeps the responses of visited pages and skips the request for a page that is still cached.

```tsx
const dataManager = new DataManager({
  url: '/api/orders',
  adaptor: new UrlAdaptor(),
  enableCache: true,
  cachingPageSize: 20,       // page size used for cache entries
  timeTillExpiration: 60000  // accepted but not enforced in 35.2.17 (see note below)
});
```

- The options are `enableCache`, `cachingPageSize` and `timeTillExpiration`. They are `DataManager` options, not grid properties.
- Cached pages are kept in the browser's `localStorage`, keyed by URL and query. A create, update or delete request is sent to the server rather than answered from the cache, and the cache is not cleared by it. In the 35.2.17 source, `timeTillExpiration` is passed to the adaptor but never read, so cached pages do not expire on that timer. Cached pages can show stale data until the browser storage is cleared. Do not rely on `timeTillExpiration` for freshness.
- For infinite scrolling, the same switch is `infiniteScrollSettings.enableCache` (see [scrolling](scrolling.md)).
- The typings give no default values for these three options, so set them explicitly.


## DataManager Configuration

### Choosing the Right Adaptor

| Adaptor | Use When | Expected API Response |
|---------|----------|-----------------------|
| `UrlAdaptor` | Your API is built to work with Syncfusion DataManager | `{ result: [...], count: N }` |
| `WebApiAdaptor` | ASP.NET Web API (OData-style query string) | `{ Items: [...], Count: N }` or plain array |
| `ODataAdaptor` | OData v3 service | OData v3 JSON |
| `ODataV4Adaptor` | OData v4 service | `{ value: [...], '@odata.count': N }` |
| `JsonAdaptor` | Local array already in memory (used automatically for arrays) | Plain JS array |

> ⚠️ **If data is not loading**, the most common causes are:
> 1. **Wrong URL** — the `url` is a placeholder or demo URL, not your real API
> 2. **Wrong adaptor** — your API returns a plain array but you are using `UrlAdaptor` (use `WebApiAdaptor` instead)
> 3. **Wrong field names** — `field` values on `<ColumnDirective>` don't match JSON property names returned by the API
> 4. **Missing `count`** — `UrlAdaptor` requires the response to include `"count"` for paging to work


### Offline Mode

Load data once and work offline:

```tsx
const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor(),
  offline: true
});
```

### CRUD Operations

DataManager supports automatic CRUD operations:

```tsx
const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor(),
  insertUrl: 'url',
  updateUrl: 'url',
  removeUrl: 'url',
  batchUrl: 'url' // used for batch editing
});
```

## Loading Indicators

Display loading state while fetching remote data using `loadingIndicator`:

### Spinner Indicator (Default)

```tsx
const loadingIndicator = { indicatorType: 'Spinner' };

<GridComponent
  dataSource={dataManager}
  loadingIndicator={loadingIndicator}
  allowPaging={true}
>
  {/* columns */}
</GridComponent>
```

### Shimmer Indicator

```tsx
const loadingIndicator = { indicatorType: 'Shimmer' };

<GridComponent
  dataSource={dataManager}
  loadingIndicator={loadingIndicator}
  allowPaging={true}
>
  {/* columns */}
</GridComponent>
```

To change the indicator type at runtime, set `grid.loadingIndicator.indicatorType` and call `grid.refreshColumns()`.

### Prevent Local Time Zone Conversion for Dates

The grid converts dates to the client's local time zone. To show dates exactly as the server sent them, set `DataUtil.serverTimezoneOffset = 0` in the grid `load` event (use a numeric offset such as `5.5` for a specific server zone), then refresh the grid.

```tsx
import { DataUtil } from '@syncfusion/ej2-data';

<GridComponent dataSource={data} load={() => { DataUtil.serverTimezoneOffset = 0; }}>
  <ColumnDirective field='OrderDate' format='yMd' />
</GridComponent>
```

### Custom Headers via Adaptor

Extend the adaptor and override `beforeSend`; call `super.beforeSend` first, then set headers (e.g. `xhr.withCredentials = true; xhr.headers.set('Syncfusion', true)`). Read secrets from environment variables, never hardcode them.

### Control Loading State

Call `gridRef.current.showSpinner()` and `gridRef.current.hideSpinner()` to show or hide the indicator manually.

## Handling Data Source Changes

### Update Data Source

Change data source dynamically:

```tsx
import React, { useRef } from 'react';

function App() {
  const gridRef = useRef(null);

  const changeData = () => {
    const newData = new DataManager({
      url: 'url',
      adaptor: new UrlAdaptor()
    });
    gridRef.current.dataSource = newData;
  };

  return (
    <div>
      <button onClick={changeData}>Switch Data Source</button>
      <GridComponent ref={gridRef} dataSource={initialData}>
        {/* columns */}
      </GridComponent>
    </div>
  );
}

export default App;
```

### Refresh Data

Reload data from the source:

```tsx
const refreshData = () => {
  gridRef.current.refresh();
};
```

### Query with Additional Parameters

```tsx
const dataManager = new DataManager({
  url: 'url',
  adaptor: new UrlAdaptor()
});

// Add query parameters
dataManager.executeQuery(
  new Query().where('CustomerID', 'equal', 'VINET')
);
```

## Redux Service Binding

The Grid can bind to a Redux store through custom (observable) binding. Grid actions (sorting, filtering, paging, CRUD) are dispatched to Redux, reducers run them with `DataManager`, and the result is fed back to the Grid.

1. Install: `npm install --save redux react-redux`.
2. Create the store (`createStore(reducer)`) and wrap the app in `<Provider store={store}>`.
3. Define action creators that carry `type`, `payload` (event args) and `gridQuery` (the Grid's query).
4. In the reducer, run the query with `new DataManager(data).executeLocal(action.gridQuery)`, page it with `new Query().skip(...).take(...)`, and **return `{ result, count }`** — the Grid requires this shape.
5. Dispatch from the Grid events:
   - `dataStateChange` for `filtering`, `sorting`, `paging`, `refresh`.
   - `dataSourceChanged` for CRUD (`save` with `action` `add`/`edit`, and `delete`).
6. Obtain the query with `gridInstance.getDataModule().generateQuery(true)`.

```tsx
const dataStateChange = (args: DataStateChangeEventArgs) => {
  const query = gridInstance.getDataModule().generateQuery(true);
  if (args.action) {
    if (args.action.requestType === 'filtering') dispatch(filterRow(args, query));
    if (args.action.requestType === 'sorting') dispatch(sortRow(args, query));
    if (['paging', 'refresh', 'delete'].includes(args.action.requestType)) dispatch(pageRow(args, query));
  }
};

const dataSourceChanged = (state: DataSourceChangedEventArgs) => {
  const query = gridInstance.getDataModule().generateQuery(true);
  if (state.requestType === 'save') {
    if (state.action === 'add') dispatch(addRow(state, query));
    else if (state.action === 'edit') dispatch(updateRow(state, query));
  }
  if (state.requestType === 'delete') dispatch(deleteRow(state, query));
};

const actionCreator = (type: string) => (payload: any, gridQuery: any) => ({ type, payload, gridQuery });
export const sortRow = actionCreator('Grid_Sorting');
```

```tsx
// Reducer sketch (sorting case)
case 'Grid_Sorting': {
  const sorted = new DataManager([...initialState.data]).executeLocal(action.gridQuery);
  const page = new DataManager(sorted).executeLocal(new Query().skip(action.payload.skip).take(action.payload.take));
  return { data: { result: page, count: sorted.length } };
}
```

For CRUD use `DataManager.insert`, `update('PrimaryKeyField', data)` and `remove('PrimaryKeyField', record)`, then re-run `gridQuery` and re-page. When a filter is active, return the filtered length as `count`.
