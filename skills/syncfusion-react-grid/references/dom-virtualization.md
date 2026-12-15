# DOM Virtualization in React Grid

## Table of Contents
- [Rules](#rules)
- [What is DOM Virtualization](#what-is-dom-virtualization)
- [When to Use](#when-to-use)
- [Quick Start](#quick-start)
- [Basic Setup](#basic-setup)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

## Rules

> ⚠️ **Fixed Height Required** — You must set a fixed `height` on the Grid. Virtualization cannot work without knowing the viewport size.

> ⚠️ **Don't Mix with Pagination** — Use either virtualization OR pagination, not both.

## What is DOM Virtualization

Only show rows the user can see right now. Hide all other rows.

Instead of creating 100,000 HTML elements for 100,000 rows, the Grid uses a fixed pool of DOM rows (rows in the viewport plus `rowBuffer`) and recycles them as the user scrolls.

**Without virtualization:**
- 100,000 rows = 100,000 DOM elements
- Browser must render all of them
- Slow and uses lots of memory

**With virtualization:**
- 100,000 rows = only a small pool of DOM rows at a time
- Browser renders only visible rows
- Fast scrolling and less memory used

## When to Use

**Use virtualization when:**
- ✅ You have 1,000+ rows of data
- ✅ User needs to scroll through data quickly

## Quick Start

The simplest way to enable virtualization:

```tsx
import React from 'react';
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, DomVirtualization } from '@syncfusion/ej2-react-grids';
function App() {
  // Your data (1000+ rows)
  const data = [
    { EmployeeID: 1, Name: 'John', Department: 'HR' },
    { EmployeeID: 2, Name: 'Sarah', Department: 'IT' },
  ];
  return (
    <GridComponent dataSource={data} enableDomVirtualization={true} height={500}>
      <ColumnsDirective>
        <ColumnDirective field="EmployeeID" headerText="ID" width="80" />
        <ColumnDirective field="Name" headerText="Name" width="150" />
      </ColumnsDirective>
      <Inject services={[DomVirtualization]} />
    </GridComponent>
  );
}

export default App;
```

**Three required steps:**
1. Set `height={500}` - Grid needs a fixed height to know how many rows to show
2. Add `enableDomVirtualization={true}` - Turns on virtualization
3. Add `<Inject services={[DomVirtualization]} />` - Loads the virtualization module

## Basic Setup

### Simple Example with 100,000 Rows

```tsx
import React from 'react';
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, DomVirtualization } from '@syncfusion/ej2-react-grids';
function LargeGrid() {
  // Generate 100,000 rows of sample data
  const largeData = Array.from({ length: 100000 }, (_, i) => ({
    id: i + 1,
    name: `Employee ${i + 1}`,
    salary: Math.floor(Math.random() * 100000)
  }));
  return (
    <GridComponent dataSource={largeData} enableDomVirtualization={true} height={600}>
      <ColumnsDirective>
        <ColumnDirective field="id" headerText="ID" width="80" />
        <ColumnDirective field="name" headerText="Name" width="200" />
      </ColumnsDirective>
      <Inject services={[DomVirtualization]} />
    </GridComponent>
  );
}
export default LargeGrid;
```

## Configuration

### Basic Setup (Works for Most Cases)

```tsx
<GridComponent dataSource={data} enableDomVirtualization={true} height={500}>
  <ColumnsDirective>
    <ColumnDirective field="id" headerText="ID" width="80" />
    <ColumnDirective field="name" headerText="Name" width="150" />
  </ColumnsDirective>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```

### Faster: Add Fixed Row Height

For best performance with large datasets, set all rows to the same height:

```tsx
<GridComponent dataSource={data} enableDomVirtualization={true} height={500} rowHeight={40}>
  <ColumnsDirective>
    <ColumnDirective field="id" headerText="ID" width="80" />
    <ColumnDirective field="name" headerText="Name" width="150" />
  </ColumnsDirective>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```

**Why fixed height is faster:** Grid doesn't need to calculate row heights while scrolling.

### Custom: Adjust Buffer Size

Buffer = extra rows rendered above/below visible area (default is 5)

```tsx
<GridComponent dataSource={data} enableDomVirtualization={true} domVirtualizationSettings={{ rowBuffer: 10 }} height={500}>
  <ColumnsDirective>
    <ColumnDirective field="id" headerText="ID" width="80" />
    <ColumnDirective field="name" headerText="Name" width="150" />
  </ColumnsDirective>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```

**When to adjust buffer:**
- **Increase (10-15):** Smoother scrolling on slow devices (uses more memory)
- **Decrease (2-3):** Save memory on devices with limited RAM

## Common Settings

| Setting | What It Does | Example | Notes |
|---------|-------------|---------|-------|
| `height` | Viewport height | `height={600}` | **Required** - must be in pixels |
| `enableDomVirtualization` | Turn on virtualization | `true` | **Required** |
| `rowHeight` | Row height in pixels | `rowHeight={40}` | Use fixed height for best performance |
| `domVirtualizationSettings={{ rowBuffer: 5 }}` | Extra rows above/below | `rowBuffer: 5` | Higher = smoother but uses more memory |

### Other `domVirtualizationSettings`

| Setting | Default | Purpose |
|---------|---------|---------|
| `virtualDomType` | `'Row'` | Virtualization mode (vertical rows only) |
| `rowBuffer` | `5` | Extra rows above/below the viewport |
| `scrollThrottle` | `0` | Throttle scroll events (ms); also delays backend fetches |
| `autoRowHeight` | `false` | Measure row heights from the DOM for variable heights (`rowTemplate`, column templates, `allowTextWrap`); disables column virtualization when used with column templates |

Related grid props: `setRowHeight` (function `(row) => number` returning each row's pixel height; overrides `rowHeight`, but `autoRowHeight: true` overrides it) and `detailTemplateHeight` (default `500`; height used for expanded `detailTemplate` rows; hierarchy grids use the child grid's `height`).

## Troubleshooting

### Problem: Scrolling feels choppy/laggy

**Causes & Solutions:**
1. **Complex column templates** → Simplify them (remove heavy components)
2. **Row height not fixed** → Use `rowHeight={40}`
3. **Buffer too small** → Increase `rowBuffer: 8`

```tsx
<GridComponent domVirtualizationSettings={{ rowBuffer: 8 }} rowHeight={40} enableDomVirtualization={true} height={500}></GridComponent>
```

### Problem: Seeing white gaps when scrolling fast

**Cause:** Buffer size too small

**Solution:**
```tsx
<GridComponent domVirtualizationSettings={{ rowBuffer: 10 }} enableDomVirtualization={true} height={500}>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```

### Problem: Virtualization not working

**Cause:** Missing fixed height

**Solution:**
```tsx
<GridComponent enableDomVirtualization={true} height={500}>
  <ColumnsDirective>
    <ColumnDirective field="id" headerText="ID" width="80" />
  </ColumnsDirective>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```

### Problem: Grid is too slow with 100,000+ rows

**Solutions (in order):**
1. Use fixed `rowHeight` (biggest impact)
2. Simplify column templates
3. Reduce buffer size if memory is low

```tsx
<GridComponent dataSource={data} enableDomVirtualization={true} rowHeight={40} domVirtualizationSettings={{ rowBuffer: 5 }} height={600}>
  <ColumnsDirective>
    <ColumnDirective field="id" headerText="ID" width="80" />
    <ColumnDirective field="name" headerText="Name" width="150" />
  </ColumnsDirective>
  <Inject services={[DomVirtualization]} />
</GridComponent>
```