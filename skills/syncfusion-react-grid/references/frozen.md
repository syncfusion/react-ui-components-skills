# Frozen Columns in React Grid

## Table of Contents
- [Overview](#overview)
- [Freeze Columns](#freeze-columns)
- [Freeze Rows](#freeze-rows)
- [Freeze Headers](#freeze-headers)
- [Configuration](#configuration)

## Overview

Freezing keeps columns or rows visible while scrolling horizontally or vertically, useful for reference columns or headers.

## Freeze Columns

### Freeze Specific Columns

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Freeze } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} width='100%' height='400'>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' isFrozen={true} />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' isFrozen={true} />
    <ColumnDirective field='OrderDate' headerText='Order Date' width='130' type='date' />
    <ColumnDirective field='ShipCity' headerText='Ship City' width='150' />
    <ColumnDirective field='Freight' headerText='Freight' width='120' format='C2' />
  </ColumnsDirective>
  <Inject services={[Freeze]} />
</GridComponent>
```

### Freeze Direction (`column.freeze`)

Requires the `Freeze` module (`<Inject services={[Freeze]} />`), also needed for `frozenColumns`/`frozenRows`. Use `column.freeze` to pin to either side; the other columns scroll:

```tsx
<GridComponent dataSource={data} height='315' frozenRows={2}>
  <ColumnsDirective>
    <ColumnDirective field='ShipCountry' width='150' freeze='Left' />
    <ColumnDirective field='OrderID' width='120' />
    <ColumnDirective field='CustomerID' width='150' freeze='Right' />
    <ColumnDirective field='Freight' width='120' freeze='Fixed' />
  </ColumnsDirective>
  <Inject services={[Freeze]} />
</GridComponent>
```

- `freeze` values: `'Left' | 'Right' | 'Fixed' | 'None'` (default `'None'`). `Left` / `Right`: pin at that side. `Fixed`: stays visible in the centre while other columns scroll horizontally.
- `frozenColumns` (default `0`) freezes the first N columns; `frozenRows` (default `0`) freezes the first N rows.
- Prefer `freeze` over `isFrozen`; the grid moves frozen columns to the proper side automatically.
- Not supported with frozen rows/columns: Detail Template and Hierarchy Grid.
- A validation message shown in a frozen part (Left/Right/Fixed) blocks scrolling until it is cleared.
- Single-table architecture: cells carry `e-leftfreeze`, `e-unfreeze` (movable), `e-rightfreeze`. Deprecated methods and replacements: `getMovableRows`/`getFrozenRightRows` → `getRows()`; `getMovableRowByIndex`/`getFrozenRowByIndex`/`getFrozenRightRowByIndex` → `getRowByIndex()`; `getMovableCellFromIndex`/`getFrozenRightCellFromIndex` → `getCellFromIndex()`; `getMovableDataRows`/`getFrozenDataRows`/`getFrozenRightDataRows` → `getDataRows()`. Then select cells with e.g. `getRowByIndex(1).querySelectorAll('.e-rightfreeze')`.

### Freeze First N Columns

```tsx
<GridComponent dataSource={data} frozenColumns={2}>  {/* First 2 columns frozen */}
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='OrderDate' headerText='Order Date' width='130' />
    <ColumnDirective field='Freight' headerText='Freight' width='120' />
  </ColumnsDirective>
  <Inject services={[Freeze]} />
</GridComponent>
```

## Freeze Rows

### Pin Rows to Top

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, ContextMenu, ContextMenuItem, Inject, Page } from '@syncfusion/ej2-react-grids';
import { taskData } from './datasource';
import * as React from 'react';

function App() {
    const isRowPinned=(data: object)=>
    {
      if (data && data.Status === 'Open' && data.Priority === 'Critical') {
        return true;
      }
      return false;
    }
    const contextMenuItems: ContextMenuItem[] = ['PinRow', 'UnpinRow'];
    return (<div className='control-pane'>
      <div className='control-section'>
        <GridComponent dataSource={taskData} allowPaging={true} contextMenuItems={contextMenuItems} height='230' isRowPinned={isRowPinned}>
          <ColumnsDirective>
            <ColumnDirective field='TaskID' headerText='Task ID' width={100} textAlign='Right' isPrimaryKey={true} />
            <ColumnDirective field='Title' headerText='Title' width={100} />
            <ColumnDirective field='Status' headerText='Status' width={100} />
            <ColumnDirective field='Assignee' headerText='Assignee' width={100} />
            <ColumnDirective field='Priority' headerText='Priority' width={100} />
          </ColumnsDirective>
          <Inject services={[ContextMenu, Page]}/>
        </GridComponent>
      </div>
    </div>);
}

export default App;
```

`isRowPinned` is `(data, columns) => boolean`. Runtime: `grid.pinRows(data: Object[])` / `grid.unpinRows(data: Object[])`. Pinned rows are different from `frozenRows`.

## Freeze Headers

### Freeze Column Headers

Headers automatically freeze when grid has height set:

```tsx
<GridComponent dataSource={data} height='400'>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    {/* Headers stay visible when scrolling */}
  </ColumnsDirective>
</GridComponent>
```

## Configuration

### Multiple Frozen Sections

```tsx
<GridComponent
  dataSource={data}
  frozenColumns={2}  // Left frozen columns
  frozenRows={3}     // Top frozen rows
  height='400'
  width='100%'
>
  <ColumnsDirective>
    {/* columns */}
  </ColumnsDirective>
</GridComponent>
```

### Combine with Other Features

```tsx
<GridComponent
  dataSource={data}
  frozenColumns={2}
  allowSorting={true}
  allowFiltering={true}
  allowGrouping={true}
  height='400'
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='120' />
  </ColumnsDirective>
  <Inject services={[Freeze, Sort, Filter, Group]} />
</GridComponent>
```

### Frozen Column Header Template

```tsx
const columnTemplate = (props) => {
  return <span>Frozen</span>;
};

<ColumnDirective
  field='OrderID'
  headerText='Order ID'
  width='100'
  isFrozen={true}
  headerTemplate={columnTemplate}
/>
```

## Performance and Scrolling Behavior

### Frozen Columns with Virtual Scrolling

```tsx
function GridWithFrozenAndVirtual() {
  return (
    <GridComponent
      dataSource={largeData}  // 100K+ records
      height='600'
      width='100%'
      frozenColumns={2}
      enableVirtualization={true}
    >
      <ColumnsDirective>
        {/* Frozen columns - always visible when scrolling right */}
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' isFrozen={true} />
        <ColumnDirective field='CustomerID' headerText='Customer' width='120' isFrozen={true} />
        
        {/* Regular scrollable columns */}
        <ColumnDirective field='OrderDate' headerText='Order Date' type='date' format='yMd' width='130' />
        <ColumnDirective field='ShipCity' headerText='Ship City' width='150' />
        <ColumnDirective field='ShipCountry' headerText='Ship Country' width='150' />
        <ColumnDirective field='Freight' headerText='Freight' format='C2' width='120' />
        <ColumnDirective field='ShipName' headerText='Ship Name' width='150' />
      </ColumnsDirective>
      <Inject services={[Freeze, VirtualScroll]} />
    </GridComponent>
  );
}

export default GridWithFrozenAndVirtual;
```

### Performance Considerations

```tsx
// Best Practices for Frozen Columns:

// ✅ DO: Freeze only 1-3 reference columns
const goodConfig = {
  frozenColumns: 2  // OrderID, CustomerID
};

// ❌ DON'T: Freeze too many columns (creates horizontal scrolling of frozen area)
const badConfig = {
  frozenColumns: 10  // Too many!
};

// ✅ DO: Use with reasonable dataset sizes
const appropriateSize = {
  recordCount: 10000,  // Use frozen with pagination or virtual scroll
  frozenColumns: 2
};

// ❌ DON'T: Freeze without height constraint
const problematicSetup = (
  <GridComponent frozenColumns={2}>
    {/* Missing height - may cause layout issues */}
  </GridComponent>
);

// ✅ DO: Set explicit height and width
const optimalSetup = (
  <GridComponent
    frozenColumns={2}
    height='600px'
    width='100%'
  >
    {/* Properly constrained */}
  </GridComponent>
);
```

### Frozen Columns with Sorting and Filtering

```tsx
function GridWithFrozenAndFeatures() {
  return (
    <GridComponent
      dataSource={data}
      frozenColumns={2}
      allowSorting={true}
      allowFiltering={true}
      allowGrouping={true}
      allowSelection={true}
      height='500'
    >
      <ColumnsDirective>
        {/* Frozen reference columns */}
        <ColumnDirective
          field='OrderID'
          headerText='Order ID'
          width='100'
          isFrozen={true}
          isPrimaryKey={true}
        />
        <ColumnDirective
          field='CustomerID'
          headerText='Customer'
          width='120'
          isFrozen={true}
        />
        
        {/* Sortable/Filterable columns */}
        <ColumnDirective
          field='OrderDate'
          headerText='Order Date'
          type='date'
          format='yMd'
          width='130'
          allowSorting={true}
          allowFiltering={true}
        />
        <ColumnDirective
          field='ShipCountry'
          headerText='Country'
          width='130'
          allowGrouping={true}
        />
        <ColumnDirective
          field='Freight'
          headerText='Freight'
          format='C2'
          width='120'
          allowSorting={true}
        />
      </ColumnsDirective>
      <Inject services={[Freeze, Sort, Filter, Group, Selection]} />
    </GridComponent>
  );
}

export default GridWithFrozenAndFeatures;
```

### Dynamic Frozen Column Toggle

```tsx
function GridWithToggleFrozen() {
  const gridRef = useRef(null);
  const [frozenColumnCount, setFrozenColumnCount] = useState(2);

  const toggleFreeze = () => {
    const newCount = frozenColumnCount === 2 ? 3 : 2;
    setFrozenColumnCount(newCount);
    gridRef.current.frozenColumns = newCount;
  };

  return (
    <div>
      <button onClick={toggleFreeze} style={{ marginBottom: '10px' }}>
        Toggle Frozen Columns ({frozenColumnCount})
      </button>
      <GridComponent
        ref={gridRef}
        dataSource={data}
        frozenColumns={frozenColumnCount}
        height='500'
        width='100%'
      >
        <ColumnsDirective>
          <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
          <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
          <ColumnDirective field='OrderDate' headerText='Order Date' type='date' format='yMd' width='130' />
          <ColumnDirective field='ShipCity' headerText='Ship City' width='150' />
          <ColumnDirective field='ShipCountry' headerText='Ship Country' width='150' />
          <ColumnDirective field='Freight' headerText='Freight' format='C2' width='120' />
        </ColumnsDirective>
      </GridComponent>
    </div>
  );
}

export default GridWithToggleFrozen;
```

### Frozen Rows and Columns Combined

```tsx
function GridWithFrozenRowsAndColumns() {
  return (
    <GridComponent
      dataSource={data}
      frozenColumns={2}
      frozenRows={2}
      height='600'
      width='100%'
      allowSorting={true}
      allowFiltering={true}
    >
      <ColumnsDirective>
        {/* Reference columns - always visible horizontally */}
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' isFrozen={true} />
        <ColumnDirective field='CustomerID' headerText='Customer' width='120' isFrozen={true} />
        
        {/* Data columns - may scroll vertically and horizontally */}
        <ColumnDirective field='OrderDate' headerText='Order Date' type='date' format='yMd' width='130' />
        <ColumnDirective field='ShipCity' headerText='City' width='120' />
        <ColumnDirective field='ShipCountry' headerText='Country' width='130' />
        <ColumnDirective field='Freight' headerText='Freight' format='C2' width='120' />
      </ColumnsDirective>
      <Inject services={[Freeze, Sort, Filter]} />
    </GridComponent>
  );
}

export default GridWithFrozenRowsAndColumns;
```

### Memory Optimization with Frozen Columns

```tsx
// For large datasets with frozen columns:

function OptimizedGridWithFrozen() {
  return (
    <GridComponent
      dataSource={largeData}
      frozenColumns={2}
      enableVirtualization={true}  // Use instead of paging for large datasets
      height='600'
      width='100%'
    >
      <ColumnsDirective>
        {/* Keep frozen columns simple and light */}
        <ColumnDirective field='OrderID' headerText='Order ID' width='80' isFrozen={true} />
        <ColumnDirective field='CustomerID' headerText='Customer' width='100' isFrozen={true} />
        
        {/* Heavy data moved to scrollable area */}
        <ColumnDirective field='OrderDate' headerText='Date' type='date' format='yMd' width='100' />
        <ColumnDirective field='ShipAddress' headerText='Address' width='200' />
        <ColumnDirective field='Freight' headerText='Freight' format='C2' width='100' />
      </ColumnsDirective>
      <Inject services={[Freeze, VirtualScroll]} />
    </GridComponent>
  );
}

export default OptimizedGridWithFrozen;
```
