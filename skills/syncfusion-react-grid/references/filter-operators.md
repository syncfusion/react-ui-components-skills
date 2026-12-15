# Filter Operators and Conditions

## Table of Contents
- [Filter Operators](#filter-operators)
- [Initial Filters](#initial-filters)
- [Wildcard and LIKE Filters](#wildcard-and-like-filters)
- [Case Sensitivity](#case-sensitivity)
- [Diacritics Filter](#diacritics-filter)

---

## Filter Operators

Grid supports 21+ operators for different data types. Set via `operator` property in `filterSettings.columns` or `filterByColumn()` method.

### Complete Operators Table

| Operator | Type | Example | Data Types |
|----------|------|---------|-----------|
| `startsWith` | String | Field starts with "A" | String |
| `endsWith` | String | Field ends with ".com" | String |
| `contains` | String | Field contains "test" | String |
| `doesnotstartwith` | String | NOT starts with | String |
| `doesnotendwith` | String | NOT ends with | String |
| `doesnotcontain` | String | NOT contains | String |
| `equal` | All | Exactly equals value | String, Number, Boolean, Date |
| `notEqual` | All | Does NOT equal value | String, Number, Boolean, Date |
| `greaterThan` | Number/Date | Value > specified | Number, Date |
| `greaterThanOrEqual` | Number/Date | Value ≥ specified | Number, Date |
| `lessThan` | Number/Date | Value < specified | Number, Date |
| `lessThanOrEqual` | Number/Date | Value ≤ specified | Number, Date |
| `isnull` | All | Value IS null | String, Number, Date |
| `isnotnull` | All | Value IS NOT null | String, Number, Date |
| `isempty` | String | Value IS empty string | String |
| `isnotempty` | String | Value IS NOT empty | String |
| `between` | Date | Within range start-end (Filter Menu date columns; `filterByColumn` takes a `[start, end]` array) | Date, DateTime |
| `in` | All | Matches any in list (Filter Menu string/number/boolean only) | String, Number, Boolean |
| `notin` | All | NOT in list (Filter Menu only) | String, Number, Boolean |
| `like` | String | SQL-style `%` pattern | String |
| `wildcard` | String | `*` pattern | String |

Operator names are case-insensitive (`startsWith` = `startswith`). The null checks are `isnull` and `isnotnull` (the Filter Menu list uses these; the `IFilterOperator` typing also lists `notnull`). `isnull`/`isnotnull`/`isempty`/`isnotempty` need no value. Operators in the table that the Filter Menu does not list (e.g. `between` for numbers) are not part of the built-in menu; supply your own via `filterSettings.operators` (`stringOperator`, `numberOperator`, `dateOperator`, `datetimeOperator`, `booleanOperator`).

**Default Operators by Type:**
- String columns: `startswith`
- Numeric columns: `equal`
- Boolean columns: `equal`
- `filterByColumn(field, operator, value, predicate?, matchCase?, ignoreAccent?)`: `predicate` defaults to `'or'` when `value` is an array, otherwise `'and'`. Number and date columns always match case.
- Date columns: `equal`

### Using Filter Operators

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Filter } from '@syncfusion/ej2-react-grids';

// Method 1: Via filterByColumn (programmatic)
const applyFilter = () => {
  grid.filterByColumn('Freight', 'greaterThan', 100);
  grid.filterByColumn('CustomerID', 'startswith', 'VIN');
  grid.filterByColumn('OrderDate', 'between', [new Date(2023, 0, 1), new Date(2023, 11, 31)]);
};

// Method 2: Via filterSettings (initial)
const filterSettings = {
  columns: [
    { field: 'Freight', operator: 'greaterThan', value: 100 },
    { field: 'CustomerID', operator: 'startswith', value: 'VIN', matchCase: false }
  ]
};

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  {/* columns */}
</GridComponent>
```

---

## Initial Filters

Apply filters automatically when Grid loads using `filterSettings.columns` array.

### Single Column with Multiple Values (OR logic)

```tsx
const filterSettings = {
  type: 'Excel',
  columns: [
    {
      field: 'CustomerID',
      matchCase: false,
      operator: 'startswith',
      predicate: 'or',
      value: 'VINET'
    },
    {
      field: 'CustomerID',
      matchCase: false,
      operator: 'startswith',
      predicate: 'or',
      value: 'HANAR'
    }
  ]
};

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true} />
```

Shows only records where CustomerID starts with "VINET" OR "HANAR".

### Multiple Columns (AND logic)

```tsx
const filterSettings = {
  columns: [
    {
      field: 'ShipCity',
      matchCase: false,
      operator: 'startswith',
      predicate: 'and',
      value: 'reims'
    },
    {
      field: 'ShipName',
      matchCase: false,
      operator: 'startswith',
      predicate: 'and',
      value: 'Vins et alcools'
    }
  ]
};

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true} />
```

Shows only records where ShipCity starts with "reims" AND ShipName starts with "Vins et alcools".

---

## Wildcard and LIKE Filters

### Wildcard Filter (asterisk *)

Pattern matching on string columns using `*` symbol.

| Pattern | Matches |
|---------|---------|
| `a*b` | Starts with "a", ends with "b" |
| `a*` | Starts with "a" |
| `*b` | Ends with "b" |
| `*a*` | Contains "a" anywhere |
| `ab*` | Starts with "ab", followed by anything |

### LIKE Filter (percent %)

Similar to SQL LIKE operator, works on string columns in Filter Menu, Filter Bar with `showFilterBarOperator: true`, and the Custom Filter of the Excel filter.

| Pattern | Matches |
|---------|---------|
| `%ab%` | Contains "ab" |
| `ab%` | Ends with "ab" |
| `%ab` | Starts with "ab" |

```tsx
const filterSettings = {
  showFilterBarOperator: true,  // Enable operator dropdown in filter bar
  columns: [
    { field: 'CustomerID', operator: 'like', value: '%VIN%' }
  ]
};

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true} />
```

---

## Case Sensitivity

Control whether filtering considers letter case via `enableCaseSensitivity` property in `filterSettings`.

```tsx
import { useRef } from 'react';
import { SwitchComponent } from '@syncfusion/ej2-react-buttons';

function App() {
  const gridRef = useRef(null);

  const handleToggle = (args) => {
    gridRef.current.filterSettings.enableCaseSensitivity = args.checked;
  };

  return (
    <div>
      <label>Enable Case Sensitivity: </label>
      <SwitchComponent change={handleToggle}></SwitchComponent>
      
      <GridComponent 
        ref={gridRef}
        dataSource={data} 
        allowFiltering={true}
      >
        <ColumnsDirective>
          <ColumnDirective field='OrderID' headerText='Order ID' width='100' textAlign='Right' />
          <ColumnDirective field='CustomerID' headerText='Customer ID' width='100' />
          <ColumnDirective field='ShipCountry' headerText='Ship Country' width='100' />
        </ColumnsDirective>
        <Inject services={[Filter]} />
      </GridComponent>
    </div>
  );
}
```

---

## Diacritics Filter

Handle accented characters (é, ñ, ü, ç) in filtering. Enable via `ignoreAccent: true` to treat accented and non-accented versions as equivalent.

```tsx
const filterSettings = {
  ignoreAccent: true  // "José" matches "Jose"
};

<GridComponent 
  dataSource={data} 
  allowFiltering={true}
  filterSettings={filterSettings}
>
  <ColumnsDirective>
    <ColumnDirective field='EmployeeID' headerText='Employee ID' width='140' textAlign='Right' />
    <ColumnDirective field='Name' headerText='Name' width='140' />
    <ColumnDirective field='ShipName' headerText='Ship Name' width='170' textAlign='Right' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

**Use Cases:**
- International names (José, François, Müller)
- Search should match with/without accents
- User enters "Jose" but data has "José"
