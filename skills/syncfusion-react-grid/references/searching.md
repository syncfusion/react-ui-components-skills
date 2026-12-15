# Searching in React Grid

## Table of Contents
- [Overview](#overview)
- [Search Functionality](#search-functionality)
- [Search Configuration](#search-configuration)
- [Search Events](#search-events)

## Overview

Search enables users to find records quickly by entering text that is matched against all columns. It's different from filtering as it searches across all fields simultaneously.

## Search Functionality

### Enable Search

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Search, Toolbar } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} toolbar={['Search']}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[Search, Toolbar]} />
</GridComponent>
```

### Programmatic Search

```tsx
import React, { useRef } from 'react';
import { GridComponent, Inject, Search } from '@syncfusion/ej2-react-grids';

function App() {
  const gridRef = useRef(null);

  const handleSearch = (searchValue) => {
    gridRef.current.search(searchValue);
  };

  return (
    <div>
      <input
        type='text'
        placeholder='Search...'
        onChange={(e) => handleSearch(e.target.value)}
      />

      <GridComponent ref={gridRef} dataSource={data}>
        {/* columns */}
        <Inject services={[Search]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

## Search Configuration

### Case-Sensitive Search

Search is case-insensitive by default (`ignoreCase: true`). Set `ignoreCase: false` for exact-case matching:

```tsx
<GridComponent dataSource={data} searchSettings={{ ignoreCase: false }} toolbar={['Search']}>
  <Inject services={[Search, Toolbar]} />
</GridComponent>
```

### Immediate Search Mode

`searchSettings.mode` is `'Default'` (default: search when the user runs the search) or `'Immediate'` (search after typing stops).

- `Immediate` applies only to the toolbar **Search** box (the `'Search'` toolbar item). Each keystroke restarts a timer; the search runs when the timer fires, after `immediateModeDelay` ms (default 1500).
- Calling `search(text)` in code always searches at once, in both modes.
- Needs the `Toolbar` and `Search` modules and the `'Search'` toolbar item.

```tsx
<GridComponent
  dataSource={data}
  toolbar={['Search']}
  searchSettings={{ mode: 'Immediate', immediateModeDelay: 500 }}
>
  {/* columns */}
  <Inject services={[Toolbar, Search]} />
</GridComponent>
```

### Clear Search

> **Only valid approach:** Pass an empty string to `search()`. Methods like `clearSearching()`, `clearSearch()`, or `resetSearch()` do **not** exist and will throw a runtime error.

```tsx
const clearSearch = () => {
  gridRef.current.search('');
};
```

## Search Events

### Handle Search Changes

```tsx
const onActionComplete = (args) => {
  if (args.requestType === 'searching') {
    console.log('Search completed for:', args.searchString);
  }
};

<GridComponent
  dataSource={data}
  toolbar={['Search']}
  actionComplete={onActionComplete}
>
  {/* columns */}
  <Inject services={[Search, Toolbar]} />
</GridComponent>
```

## Advanced Search Features

### Search Settings Reference and Clearing

`searchSettings` options: `fields` (default `[]` = all bound columns), `operator` (`contains` default; also `startswith`, `endswith`, `equal`, `notequal`), `key` (search text), `ignoreCase` (default `true`), `ignoreAccent` (default `false`; `"café"` matches `"cafe"` when true), `mode` and `immediateModeDelay`. Setting them at render applies an initial search. Clear a search by setting `grid.searchSettings.key = ''`.

### Search Formatted Values

Search matches raw data by default. To match displayed (formatted) values, cancel the `searching` action and build an OR predicate with `valueFormatterService.fromView`:

```tsx
import { Predicate, Query } from '@syncfusion/ej2-data';

const actionBegin = (args) => {
  if (args.requestType === 'searching') {
    args.cancel = true;
    setTimeout(() => {
      let predicate = null;
      grid.getColumns().forEach((col) => {
        const val = grid.valueFormatterService.fromView(args.searchString, col.getParser(), col.type);
        if (val) {
          predicate = predicate
            ? predicate.or(col.field, 'contains', val, true, true)
            : new Predicate(col.field, 'contains', val, true, true);
        }
      });
      grid.query = new Query().where(predicate);
    }, 200);
  }
};
// Reset when the search box is emptied and Enter is pressed
const keyPressed = (args) => {
  if (args.key === 'Enter' && args.target?.closest('.e-search') && args.target.value === '') {
    args.cancel = true;
    grid.query = new Query();
  }
};
```

### Column-Specific Search

```tsx
import React, { useState, useRef } from 'react';
import { GridComponent, Inject, Filter } from '@syncfusion/ej2-react-grids';

function GridWithColumnSearch() {
  const gridRef = useRef(null);
  const [searchColumn, setSearchColumn] = useState('CustomerID');
  const [searchValue, setSearchValue] = useState('');

  const handleColumnSearch = (value) => {
    setSearchValue(value);
    gridRef.current.filterByColumn(searchColumn, 'contains', value); // use clearFiltering() when value is empty
  };

  return (
    <div>
      <select value={searchColumn} onChange={(e) => setSearchColumn(e.target.value)}>
        <option value='OrderID'>Order ID</option>
        <option value='CustomerID'>Customer</option>
        <option value='Freight'>Freight</option>
      </select>

      <input
        type='text'
        placeholder={`Search by ${searchColumn}...`}
        value={searchValue}
        onChange={(e) => handleColumnSearch(e.target.value)}
      />

      <GridComponent ref={gridRef} dataSource={data} allowFiltering={true}>
        {/* columns */}
        <Inject services={[Filter]} />
      </GridComponent>
    </div>
  );
}

export default GridWithColumnSearch;
```

### Search with Debouncing

```tsx
import React, { useState, useRef } from 'react';

function GridWithDebouncedSearch() {
  const gridRef = useRef(null);
  const debounceTimeoutRef = useRef(null);
  const [searchValue, setSearchValue] = useState('');

  const handleSearch = (value) => {
    setSearchValue(value);

    // Clear previous timeout
    if (debounceTimeoutRef.current) {
      clearTimeout(debounceTimeoutRef.current);
    }

    // Set new timeout
    debounceTimeoutRef.current = setTimeout(() => {
      gridRef.current.search(value);
    }, 300); // 300ms debounce delay
  };

  return (
    <div>
      <input
        type='text'
        placeholder='Search (debounced)...'
        value={searchValue}
        onChange={(e) => handleSearch(e.target.value)}
      />

      <GridComponent ref={gridRef} dataSource={data}>
        {/* columns */}
        <Inject services={[Search]} />
      </GridComponent>
    </div>
  );
}

export default GridWithDebouncedSearch;
```

### Search with Highlighting

```tsx
function GridWithSearchHighlight() {
  const gridRef = useRef(null);
  const [searchTerm, setSearchTerm] = useState('');

  const queryCellInfo = (args) => {
    if (args.cell.textContent.includes(searchTerm)) {
      args.cell.classList.add('highlight-search');
    } else {
      args.cell.classList.remove('highlight-search');
    }
  };

  const handleSearch = (value) => {
    setSearchTerm(value);
    gridRef.current.search(value);
  };

  return (
    <div>
      <input
        type='text'
        onChange={(e) => handleSearch(e.target.value)}
        placeholder='Search...'
      />

      <GridComponent
        ref={gridRef}
        dataSource={data}
        queryCellInfo={queryCellInfo}
      >
        {/* columns */}
        <Inject services={[Search]} />
      </GridComponent>
    </div>
  );
}

export default GridWithSearchHighlight;
```

```css
.highlight-search { background-color: #ffeb3b; font-weight: bold; }
```
