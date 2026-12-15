# Filter Types: Bar, Menu, and Excel

Choose filter type by use case:

| Type | UI | Best For | When to Use |
|------|-----|----------|-----------|
| **FilterBar** | Inline cells | Quick text search | Simple queries, speed-focused, small datasets |
| **Menu** | Dropdown dialog | Structured operators | Complex conditions, power users, typed data |
| **Excel** | Checkbox list | Multi-select | Large categorical data, ENUM values |

## Table of Contents
- [1. FilterBar Filter](#1-filterbar-filter) — Template lifecycle (create/read/write/destroy)
- [2. Menu Filter](#2-menu-filter) — Custom operators, filter.ui, MultiSelect
- [3. Excel/CheckBox Filter](#3-excelcheckbox-filter) — ENUM filtering, remote datasource, infinite scroll
- [4. Advanced Filter](#4-advanced-filter) — Query Builder dialog, nested AND/OR rules, methods and events

---

## 1. FilterBar Filter

### When to Use?
- Users need quick text-based search with instant feedback
- Dataset < 10k rows (no performance issues)
- Simple string matching, not complex boolean logic
- Mobile-friendly, minimal UI footprint

### Setup
```tsx
<GridComponent dataSource={data} allowFiltering={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

### Filter Expressions (Built-in Operators)
| Expression | Meaning | Example |
|-----------|---------|---------|
| `=value` | Equals | `=VINET` |
| `!=value` | Not equals | `!=USA` |
| `>value` / `<value` | Greater/Less than | `>100` |
| `*value` | Starts with | `*VIN` |
| `%value` | Ends with | `%ET` |

### Modes: Immediate vs OnEnter
```tsx
// OnEnter (default) - Filter on Enter key press (better for large datasets)
const filterSettings = { mode: 'OnEnter' };

// Immediate - Filter automatically after a delay (immediateModeDelay, default 1500 ms)
const filterSettings = { mode: 'Immediate', immediateModeDelay: 500 };

<GridComponent dataSource={data} filterSettings={filterSettings}>
  {/* columns */}
</GridComponent>
```

### Template Lifecycle (create/read/write/destroy)

Replace default text input with custom components:

```tsx
let dateElement;
const dateFilterTemplate = {
  create: (args) => {
    // Step 1: Initialize component once
    dateElement = document.createElement('input');
    args.target.appendChild(dateElement);
    new DatePicker().appendTo(dateElement);
  },
  
  write: (args) => {
    // Step 2: Display existing filter value (if any)
    const datePicker = dateElement.ej2_instances[0];
    datePicker.value = args.filteredValue;
  },
  
  read: (args) => {
    // Step 3: Called when user applies filter - extract value
    const datePicker = dateElement.ej2_instances[0];
    args.fltrObj.filterByColumn(args.column.field, 'equal', datePicker.value);
  },
  
  destroy: () => {
    // Step 4: Optional cleanup
    if (dateElement?.ej2_instances?.[0]) {
      dateElement.ej2_instances[0].destroy();
    }
  }
};

<ColumnDirective field='OrderDate' filterBarTemplate={dateFilterTemplate} />
```

**Lifecycle Flow:** `create()` runs once → `write()` syncs previous filter (if exists) → `read()` extracts new value → `destroy()` cleans up.

---

## 2. Menu Filter

### When to Use?
- Need specific operators for typed data (dates: before/after; numbers: >, <, between)
- Power users want complex boolean filtering
- Different data types need different comparison logic

### Setup
```tsx
const filterSettings = { type: 'Menu' };

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  <ColumnsDirective>
    <ColumnDirective field='Freight' type='number' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

### Named and Relative Date Ranges

For a date column, the Menu filter's `between` operator can show a date-range picker with preset ranges. Turn it on with `filter.dateRanges` on the column.

```tsx
<ColumnDirective
  field='OrderDate'
  type='date'
  filter={{
    type: 'Menu',
    dateRanges: {
      enablePresets: true,
      presetMode: 'Both',   // 'Default' | 'Custom' | 'Both'
      customPresetRanges: [
        { label: 'Q1 2024', start: new Date(2024, 0, 1), end: new Date(2024, 2, 31) }
      ]
    }
  }}
/>
```

- `enablePresets: false` (default) shows no presets.
- `presetMode: 'Default'` (default) shows the built-in presets: This Week, This Month, This Year, Last Week, Last Month, Last 3 Months, Last 6 Months and Last Year. The labels are localized.
- `presetMode: 'Custom'` shows only `customPresetRanges`. `'Both'` shows the built-in presets, then the custom ones.
- Each custom range needs a non-empty `label`, valid `start` and `end` dates, and `start` not later than `end`. Invalid entries are dropped silently.
- The ranges are fixed dates. "Relative" presets such as "Last 7 days" are not a grid setting, so compute the dates in your code and pass them in `customPresetRanges`.

### Custom Components via filter.ui

Replace default input (AutoComplete, DatePicker) with custom UI:

```tsx
const customDropDown = {
  ui: {
    create: (args) => {
      // Initialize custom component
      const input = document.createElement('input');
      args.target.appendChild(input);
      new DropdownList({
        dataSource: ['USA', 'Canada', 'UK'],
        placeholder: 'Select country'
      }).appendTo(input);
    },
    
    read: (args) => {
      // Called on Apply - extract value and filter
      const ddl = input.ej2_instances[0];
      args.fltrObj.filterByColumn(args.column.field, args.operator, ddl.value);
    },
    
    write: (args) => {
      // Sync existing filter to component
      const ddl = input.ej2_instances[0];
      ddl.value = args.filteredValue;
    }
  }
};

<ColumnDirective field='ShipCountry' filter={customDropDown} />
```

### Customize Operators per Data Type

Limit available operators for specific column types:

```tsx
const filterSettings = {
  type: 'Menu',
  operators: {
    stringOperator: [
      { value: 'startsWith', text: 'Starts With' },
      { value: 'contains', text: 'Contains' },
      { value: 'equal', text: 'Equals' }
    ],
    numberOperator: [
      { value: 'equal', text: 'Equal' },
      { value: 'greaterThan', text: '>' },
      { value: 'lessThan', text: '<' }
    ],
    dateOperator: [
      { value: 'equal', text: '=' },
      { value: 'greaterThan', text: 'After' }
    ]
  }
};
```

### Multiple Values Filter (MultiSelect)

Filter with multiple selected values simultaneously:

```tsx
const multiSelectFilter = {
  ui: {
    create: (args) => {
      const input = document.createElement('input');
      args.target.appendChild(input);
      new MultiSelect({
        dataSource: ['VINET', 'TOMSP', 'HANAR'],
        mode: 'Delimiter',
        allowFiltering: true
      }).appendTo(input);
    },
    read: (args) => {
      const multi = input.ej2_instances[0];
      args.fltrObj.filterByColumn(args.column.field, args.operator, multi.value);
    }
  }
};

<ColumnDirective field='CustomerID' filter={multiSelectFilter} />
```

> In the `filter.ui` snippets above, keep the created input element in an outer variable (as in the FilterBar example) so `read`/`write` can reach `ej2_instances[0]`.

The `filter` object (`IFilter`) also supports `type` (per-column override: `'Menu' | 'CheckBox' | 'Excel' | 'FilterBar'`), `dataSource`, `operator` (default operator), `hideSearchbox`, `itemTemplate`, `params` and `dateRanges` (preset ranges for the `between` date picker).

### Custom Inputs via filter.params

Modify default component behavior:

```tsx
// Disable AutoComplete autofill
<ColumnDirective field='CustomerID' filter={{ params: { autofill: false } }} />

// Hide numeric spin buttons
<ColumnDirective field='Freight' filter={{ params: { showSpinButton: false } }} />

// DatePicker with week numbers
<ColumnDirective field='OrderDate' filter={{ params: { weekNumber: true } }} />
```

---

## 3. Excel/CheckBox Filter

### When to Use?
- Select from predefined values (categorical, ENUM types)
- Large datasets with Status, Category, Priority columns
- Multi-select common (filter "Shipped" OR "Pending")
- Dataset > 10k unique values per column (use infinite scrolling)

### Excel Filter Setup
```tsx
const filterSettings = { type: 'Excel' };  // or 'CheckBox'

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  <ColumnsDirective>
    <ColumnDirective field='Status' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

### CheckBox Filter Setup
```tsx
const filterSettings = { type: 'CheckBox' };  // or 'Excel'

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  <ColumnsDirective>
    <ColumnDirective field='Status' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

### Custom Remote Datasource Binding

Use different data for filter options vs grid display:

```tsx
const handleActionBegin = (args) => {
  if (args.requestType === 'filterBeforeOpen') {
    // Override filter datasource with remote API
    args.filterModel.options.dataSource = new DataManager({
      url: 'url',
      adaptor: new WebApiAdaptor()
    });
  }
};

<GridComponent dataSource={gridData} actionBegin={handleActionBegin}
  filterSettings={{ type: 'Excel' }} allowFiltering={true}>
  {/* Grid shows local ProductID, filter options from remote API */}
</GridComponent>
```

### ENUM Column Filtering

Filter columns with fixed enum values (Status, Priority) with custom rendering:

```tsx
const statusColors = {
  Pending: '#FFC107', Shipped: '#2196F3',
  Delivered: '#4CAF50', Cancelled: '#F44336'
};

const enumTemplate = (props) => (
  <div>
    <span style={{
      display: 'inline-block',
      width: '12px', height: '12px',
      backgroundColor: statusColors[props.Status],
      marginRight: '8px', borderRadius: '2px'
    }}></span>
    {props.Status}
  </div>
);

<ColumnDirective field='Status' filter={{ itemTemplate: enumTemplate }} />
```

### Infinite Scrolling for Large Data

Load checkbox values on-demand as user scrolls:

```tsx
const filterSettings = {
  type: 'Excel',
  enableInfiniteScrolling: true,
  itemsCount: 50  // Load 50 values at a time
};

<GridComponent dataSource={data} filterSettings={filterSettings}>
  {/* Dialog loads first 50, scrolling loads next 50 automatically */}
</GridComponent>
```

### Customize Checkbox Count (Default: 1000)

```tsx
const handleActionBegin = (args) => {
  if (args.requestType === 'filterchoicerequest' || args.requestType === 'filterSearchBegin') {
    args.filterChoiceCount = 3000;  // Show 3000 instead of default 1000
  }
};

<GridComponent actionBegin={handleActionBegin} filterSettings={{ type: 'Excel' }}>
  {/* columns */}
</GridComponent>
```

### Custom Item Templates for Checkboxes

Display formatted text/icons in checkbox list:

```tsx
// Simple custom text
const simpleTemplate = (props) => props.Delivered ? '✓ Delivered' : '✗ Not Delivered';

// With icons
const iconTemplate = (props) => (
  <div>
    <span>{{ Beverages: '🍹', Seafood: '🐟' }[props.Category] || '📦'}</span>
    {props.Category}
  </div>
);

<ColumnDirective field='Category' filter={{ itemTemplate: iconTemplate }} />
```

### Hide Search or Sort

```tsx
// Hide search box
<ColumnDirective field='Status' filter={{ hideSearchbox: true }} />

// Hide sort options (CSS)
.e-excel-ascending, .e-excel-descending { display: none; }
```

## 4. Advanced Filter

Advanced filtering uses a Query Builder dialog to create complex conditions with multiple criteria and logical operators.

### Enable

Set `allowAdvancedFiltering={true}`. This adds a **Filter** button to the toolbar that opens the Query Builder dialog. Inject the `AdvancedFilter` module with the other required modules (including `Toolbar`).

```tsx
import { GridComponent, Inject, Toolbar, AdvancedFilter } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} allowAdvancedFiltering={true}>
  {/* columns */}
  <Inject services={[Toolbar, AdvancedFilter]} />
</GridComponent>
```

### Initial filter

Use `advancedFilterSettings.queryBuilderSettings` to define a rule applied on load. Hidden columns are excluded from the builder unless `advancedFilterSettings.includeHiddenColumns` is `true`.

### Methods

| Method | Purpose |
|---|---|
| `openAdvancedFilterDialog()` | Open the dialog |
| `closeAdvancedFilterDialog()` | Close the dialog |
| `applyAdvancedFilter(rule)` | Apply the given rule |
| `clearAdvancedFilter()` | Clear the filter and restore the original view |
| `getAdvancedFilter()` | Get the current rule |
| `setAdvancedFilter(rule)` | Set the rule in the Query Builder |

### Events

| Event | When | Cancel |
|---|---|---|
| `advancedFilterOpen` | Dialog opens (args expose dialog and Query Builder) | – |
| `advancedFilterClose` | Dialog closes | `args.cancel = true` keeps it open |
| `advancedFilterBegin` | Before a filter is applied or cleared | `args.cancel = true` stops the operation |
| `advancedFilterComplete` | After apply/clear, once data is bound | – |

---

## Filter Modes

Control when filters are applied: **Default** (after clicking OK) or **Immediate** (instant live update as you check/uncheck items) with Excel or CheckBox filtering.

### Default Mode

Apply filters only after user clicks OK button. Best for large datasets and performance.

**When to Use:**
- Large datasets (10k+ rows) — single filter action is more efficient than multiple updates
- Power users need to preview selections before applying
- Complex multi-column filtering scenarios
- Performance-critical applications

```tsx
const filterSettings = { type: 'Excel', mode: 'Default' };
<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  <ColumnsDirective>
    <ColumnDirective field='Status' headerText='Status' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

### Immediate Mode

Update results instantly as user checks/unchecks items. Best for quick exploratory filtering and small datasets.

**When to Use:**
- Small to medium datasets (< 10k rows) — instant feedback is responsive
- Quick exploratory filtering and data discovery
- Mobile apps — eliminates extra click on OK button
- End users unfamiliar with traditional filter dialogs

```tsx
const filterSettings = { type: 'CheckBox', mode: 'Immediate' };
<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  <ColumnsDirective>
    <ColumnDirective field='Status' headerText='Status' />
  </ColumnsDirective>
  <Inject services={[Filter]} />
</GridComponent>
```

---

## Initial Filters (All Types)

Set default filters programmatically:

```tsx
const filterSettings = {
  type: 'Menu',
  columns: [
    { field: 'CustomerID', operator: 'startsWith', value: 'A' },
    { field: 'Freight', operator: 'greaterThan', value: 50 }
  ]
};

<GridComponent dataSource={data} filterSettings={filterSettings} allowFiltering={true}>
  {/* Filters apply on load */}
</GridComponent>
```

---

## Programmatic Filter Methods

```tsx
// Apply filter programmatically
grid.filterByColumn('CustomerID', 'startsWith', 'A');

// Clear single column
grid.removeFilteredColsByField('CustomerID');

// Clear all
grid.clearFiltering();

// Get current filters
const current = grid.filterSettings.columns;
```

---

## Comparison: FilterBar vs Menu vs Excel

| Feature | FilterBar | Menu | Excel |
|---------|-----------|------|-------|
| UI | Inline cells | Dialog | Checkbox list |
| Operators | Expression shortcuts (=,!=,>,<,*,%) | Full set | All unique values |
| Custom templates | Yes (create/read/write) | Yes (filter.ui) | Yes (itemTemplate) |
| Large data | Slow | Good | Excellent (+ scrolling) |
| Learning curve | Low | Medium | Low |
| Mobile friendly | Yes | Moderate | Good |
