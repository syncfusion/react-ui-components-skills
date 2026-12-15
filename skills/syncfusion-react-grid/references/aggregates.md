# Aggregates in React Grid

## Table of Contents
- [Overview](#overview)
- [Setup and Configuration](#setup-and-configuration)
- [Aggregate Types](#aggregate-types)
- [Footer Aggregates](#footer-aggregates)
- [Group Aggregates](#group-aggregates)
- [Caption Aggregates](#caption-aggregates)
- [Custom Aggregates](#custom-aggregates)
- [Reactive Updates](#reactive-updates)

## Overview

Aggregates provide summary calculations (Sum, Average, Count, Min, Max) that can be displayed in footer rows, group footers, or group captions. This is useful for displaying total quantities, average values, and other summary statistics.

## Setup and Configuration

### Enable Aggregate Module

```tsx
import { Inject, Aggregate } from '@syncfusion/ej2-react-grids';

<GridComponent>
  <Inject services={[Aggregate]} />
</GridComponent>
```

### Using Directives

```tsx
import {
  GridComponent,
  ColumnsDirective,
  ColumnDirective,
  AggregatesDirective,
  AggregateDirective,
  AggregateColumnsDirective,
  AggregateColumnDirective,
  Inject,
  Aggregate
} from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} /* aggregates={[...]} also accepted (see Reactive Updates) */>
  <ColumnsDirective>
    <ColumnDirective field='Freight' headerText='Freight' format='C2' />
  </ColumnsDirective>
  <AggregatesDirective>
    <AggregateDirective>
      <AggregateColumnsDirective>
        <AggregateColumnDirective field='Freight' type='Sum' />
      </AggregateColumnsDirective>
    </AggregateDirective>
  </AggregatesDirective>
  <Inject services={[Aggregate]} />
</GridComponent>
```

## Aggregate Types

### Supported Aggregate Functions

| Type | Description | Example |
|------|-------------|---------|
| `Sum` | Total of all values | `type='Sum'` |
| `Average` | Mean value | `type='Average'` |
| `Count` | Number of records | `type='Count'` |
| `Min` | Minimum value | `type='Min'` |
| `Max` | Maximum value | `type='Max'` |
| `TrueCount` | Count of true values | `type='TrueCount'` |
| `FalseCount` | Count of false values | `type='FalseCount'` |
| `Custom` | Result of `customAggregate` | `type='Custom'` (see Custom Aggregates) |

`type` accepts one value or an array. Other `AggregateColumn` props: `columnName` (column under which the value renders; defaults to `field`), `format`, `footerTemplate`, `groupFooterTemplate`, `groupCaptionTemplate`. Template contexts also expose `field`, `headerText` and `key` for group templates. Group aggregates require the `Group` module plus `Aggregate`; `groupSettings.disablePageWiseAggregates` computes them over all pages.

## Footer Aggregates

Display summary values in grid footer:

```tsx
const footerSum = (props) => {
  return <span>Total: {props.Sum}</span>;
};

<AggregatesDirective>
  <AggregateDirective>
    <AggregateColumnsDirective>
      <AggregateColumnDirective
        field='Freight'
        type='Sum'
        format='C2'
        footerTemplate={footerSum}
      />
      <AggregateColumnDirective
        field='Freight'
        type='Average'
        format='C2'
        footerTemplate={(props) => <span>Average: ${props.Average}</span>}
      />
    </AggregateColumnsDirective>
  </AggregateDirective>
</AggregatesDirective>
```

### Multiple Aggregates in Footer

```tsx
<AggregatesDirective>
  <AggregateDirective>
    <AggregateColumnsDirective>
      <AggregateColumnDirective field='Freight' type='Sum' footerTemplate={`Sum: \${Sum}`} />
      <AggregateColumnDirective field='Freight' type='Average' footerTemplate={`Avg: \${Average}`} />
      <AggregateColumnDirective field='Freight' type='Max' footerTemplate={`Max: \${Max}`} />
      <AggregateColumnDirective field='OrderID' type='Count' footerTemplate={`Count: \${Count}`} />
    </AggregateColumnsDirective>
  </AggregateDirective>
</AggregatesDirective>
```

## Group Aggregates

Display summary values for each group:

```tsx
<AggregatesDirective>
  <AggregateDirective>
    <AggregateColumnsDirective>
      <AggregateColumnDirective
        field='Freight'
        type='Sum'
        format='C2'
        groupFooterTemplate={`Group Total: \${Sum}`}
      />
    </AggregateColumnsDirective>
  </AggregateDirective>
</AggregatesDirective>
```

> Template prop determines where the aggregate appears in the group:
> - `groupFooterTemplate` → rendered in the **footer row** of each group (below group rows)
> - `groupCaptionTemplate` → rendered in the **caption row** of each group (at the top of the group)
> - `footerTemplate` → rendered in the **overall grid footer** (not per group — do not use this for group summaries)

### Group Footer with Formatting

```tsx
const groupFooterSum = (props) => {
  return (
    <div>
      <strong>Group Sum: ${props.Sum}</strong>
    </div>
  );
};

<AggregateColumnDirective
  field='Freight'
  type='Sum'
  format='C2'
  groupFooterTemplate={groupFooterSum}
/>
```

## Caption Aggregates

Display summaries in group caption row:

```tsx
<AggregatesDirective>
  <AggregateDirective>
    <AggregateColumnsDirective>
      <AggregateColumnDirective
        field='Freight'
        type='Sum'
        format='C2'
        groupCaptionTemplate={`Total Freight: \${Sum}`}
      />
    </AggregateColumnsDirective>
  </AggregateDirective>
</AggregatesDirective>
```

### Custom Group Caption Format

```tsx
const groupCaption = (props) => {
  return (
    <div>
      <strong>{props.headerText}: {props.key}</strong> - {props.Count} orders
    </div>
  );
};

<AggregateColumnDirective
  field='OrderID'
  type='Count'
  groupCaptionTemplate={groupCaption}
/>
```

## Custom Aggregates

Create custom aggregate calculations. Set `type='Custom'` and provide `customAggregate(data, column)`. For the footer, `data` is the whole dataset (an array); for group footers/captions it is the current group object (`data.result` holds its records, `data.count` its size). Read the result in the template as `${Custom}` (function templates: `props.Custom`).

```tsx
const customAggregate = (data, column) => {
  const records = Array.isArray(data) ? data : data.result;
  return records.filter((r) => r.Freight > 50).length;
};

<AggregateColumnDirective
  field='Freight'
  type='Custom'
  customAggregate={customAggregate}
  footerTemplate={'Freight > 50: ${Custom}'}
/>
```

### Complex Custom Aggregate

```tsx
const median = (data, column) => {
  const records = Array.isArray(data) ? data : data.result;
  const values = records.map(r => r[column.field]).sort((a, b) => a - b);
  const mid = Math.floor(values.length / 2);
  return values.length % 2 !== 0
    ? values[mid]
    : (values[mid - 1] + values[mid]) / 2;
};
```

`customAggregate` may also be a string naming a global function (resolved on `window`). Several types can be combined: `type={['Sum', 'Custom']}`.

## Multiple Types in One Column and Remote Data

`type` accepts an array to show several values in one summary row (separate `AggregateDirective` elements render separate rows):

```tsx
const aggregates = [{
  columns: [{ type: ['Sum', 'Max', 'Min'], field: 'Freight', format: 'C2',
    footerTemplate: 'Sum: ${Sum}, Min: ${Min}, Max: ${Max}' }]
}];
```

With remote data the grid loads one page, so footer totals cover only the current page by default. For whole-dataset totals the server must return `{ result, count, aggregate }`, e.g. `aggregate: { "Freight - Sum": 12345.67, "Freight - Average": 456.78 }`. `count` is the total after filtering.

## Footer Aggregates with Column Virtualization

Column virtualization renders only visible columns to improve performance. Footer aggregates stay visible while scrolling horizontally. Import `VirtualScroll` alongside `Aggregate`.

### Simple Setup

```tsx
<GridComponent dataSource={data} enableColumnVirtualization={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='Amount' headerText='Amount' width='100' />
  </ColumnsDirective>
  <AggregatesDirective>
    <AggregateDirective>
      <AggregateColumnsDirective>
        <AggregateColumnDirective field='Amount' type='Sum' footerTemplate='Total: ${Sum}'/>
      </AggregateColumnsDirective>
    </AggregateDirective>
  </AggregatesDirective>
  <Inject services={[Aggregate, VirtualScroll]} />
</GridComponent>
```

### Key Points

- **Enable column virtualization:** Set `enableColumnVirtualization={true}`
- **Inject VirtualScroll module:** Add `VirtualScroll` to services
- **Aggregates work normally:** Define footer aggregates as usual
- **Scrolling:** Footer stays visible and shows correct aggregate values

## Reactive Updates

### Update Aggregates on Data Change

```tsx
import React, { useState } from 'react';

function App() {
  const [gridData, setGridData] = useState(initialData);

  const addRow = () => {
    setGridData([
      ...gridData,
      { OrderID: 10251, Freight: 100, ShipCountry: 'France' }
    ]);
    // Aggregates automatically recalculate
  };

  return (
    <div>
      <button onClick={addRow}>Add Row</button>
      <GridComponent dataSource={gridData}>
        <AggregatesDirective>
          {/* aggregate definitions */}
        </AggregatesDirective>
        <Inject services={[Aggregate]} />
      </GridComponent>
    </div>
  );
}
```

### Using Aggregate Configuration Object

```tsx
const aggregates = [
  {
    columns: [
      {
        field: 'Freight',
        type: 'Sum',
        format: 'C2',
        footerTemplate: 'Sum: ${Sum}'
      },
      {
        field: 'Freight',
        type: 'Average',
        format: 'C2',
        footerTemplate: 'Avg: ${Average}'
      }
    ]
  }
];

<GridComponent dataSource={data} aggregates={aggregates}>
  {/* columns and other configs */}
  <Inject services={[Aggregate]} />
</GridComponent>
```
