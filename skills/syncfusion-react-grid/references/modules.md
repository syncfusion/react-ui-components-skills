# Module System in React Grid

## Table of Contents
- [Overview](#overview)
- [Module Injection Pattern](#module-injection-pattern)
- [Available Modules](#available-modules)
- [Module Dependencies](#module-dependencies)
- [Bundle Optimization](#bundle-optimization)
- [Feature-Module Mapping](#feature-module-mapping)

## Overview

Syncfusion React Grid uses a modular architecture where features are provided as separate modules. This allows you to include only the features you need, reducing bundle size and improving performance.

Modules are injected using the `<Inject>` component, passing an array of required services via the `services` prop.

## Module Injection Pattern

### Basic Injection

```tsx
import { GridComponent, Inject, Page, Sort, Filter } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
  </ColumnsDirective>
  <Inject services={[Page, Sort, Filter]} />
</GridComponent>
```

### Multiple Modules

```tsx
import {
  GridComponent,
  ColumnsDirective,
  ColumnDirective,
  Inject,
  Page,
  Sort,
  Filter,
  Group,
  Edit,
  Toolbar,
  ExcelExport,
  PdfExport
} from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data}>
  <ColumnsDirective>
    {/* columns */}
  </ColumnsDirective>
  <Inject services={[Page, Sort, Filter, Group, Edit, Toolbar, ExcelExport, PdfExport]} />
</GridComponent>
```

### Conditional Injection

```tsx
const getRequiredModules = (features) => {
  const modules: Function[] = [];
  
  if (features.includes('paging')) modules.push(Page);
  if (features.includes('sorting')) modules.push(Sort);
  if (features.includes('filtering')) modules.push(Filter);
  if (features.includes('grouping')) modules.push(Group);
  if (features.includes('editing')) modules.push(Edit, Toolbar);
  if (features.includes('export')) modules.push(ExcelExport, PdfExport);
  
  return modules;
};

const requiredModules = getRequiredModules(['paging', 'sorting', 'filtering']);

<GridComponent dataSource={data}>
  <ColumnsDirective>
    {/* columns */}
  </ColumnsDirective>
  <Inject services={requiredModules} />
</GridComponent>
```

## Available Modules

### Data Operation Modules

| Module | Import | Purpose | Required For |
|--------|--------|---------|---------------|
| `Page` | `@syncfusion/ej2-react-grids` | Pagination | `allowPaging={true}` |
| `Sort` | `@syncfusion/ej2-react-grids` | Column sorting | `allowSorting={true}` |
| `Filter` | `@syncfusion/ej2-react-grids` | Data filtering | `allowFiltering={true}` |
| `Group` | `@syncfusion/ej2-react-grids` | Row grouping | `allowGrouping={true}` |
| `Selection` | `@syncfusion/ej2-react-grids` | Row/cell selection | `allowSelection={true}` |
| `Aggregate` | `@syncfusion/ej2-react-grids` | Summary aggregates | Aggregate components |
| `Search` | `@syncfusion/ej2-react-grids` | Global search | Search toolbar item |

### UI & Interaction Modules

| Module | Import | Purpose | Required For |
|--------|--------|---------|---------------|
| `Toolbar` | `@syncfusion/ej2-react-grids` | Toolbar functionality | `toolbar={[...]}` |
| `Edit` | `@syncfusion/ej2-react-grids` | Row editing | `editSettings={{...}}` |
| `ContextMenu` | `@syncfusion/ej2-react-grids` | Right-click context menu | `contextMenuItems={[...]}` |
| `Clipboard` | `@syncfusion/ej2-react-grids` | Copy/paste operations | Copy/paste functionality |

### Display & Layout Modules

| Module | Import | Purpose | Required For |
|--------|--------|---------|---------------|
| `VirtualScroll` | `@syncfusion/ej2-react-grids` | Virtual scrolling | `enableVirtualization={true}` |
| `InfiniteScroll` | `@syncfusion/ej2-react-grids` | Infinite scrolling | `enableInfiniteScrolling={true}` |
| `DetailRow` | `@syncfusion/ej2-react-grids` | Master-detail hierarchy | `detailTemplate={...}` |
| `ColumnMenu` | `@syncfusion/ej2-react-grids` | Column header menu | `showColumnMenu={true}` |
| `ColumnChooser` | `@syncfusion/ej2-react-grids` | Column visibility toggle | Column chooser toolbar |
| `Resize` | `@syncfusion/ej2-react-grids` | Column resizing | `allowResizing={true}` |
| `Reorder` | `@syncfusion/ej2-react-grids` | Column reordering | `allowReordering={true}` |
| `CommandColumn` | `@syncfusion/ej2-react-grids` | Command buttons (Edit/Delete/Save/Cancel) in a column | `commands={[...]}` on a column |
| `ForeignKey` | `@syncfusion/ej2-react-grids` | Foreign key column lookup | `foreignKeyField`, `foreignKeyValue`, `dataSource` on a column |
| `LazyLoadGroup` | `@syncfusion/ej2-react-grids` | Lazy load grouping (inject with `Group`) | `groupSettings={{ enableLazyLoading: true }}` |

### Export & Print Modules

| Module | Import | Purpose | Required For |
|--------|--------|---------|---------------|
| `ExcelExport` | `@syncfusion/ej2-react-grids` | Excel export | `allowExcelExport={true}` |
| `PdfExport` | `@syncfusion/ej2-react-grids` | PDF export | `allowPdfExport={true}` |
| `Print` | `@syncfusion/ej2-react-grids` | Grid printing | Print toolbar item |

### Advanced Modules

| Module | Import | Purpose | Required For |
|--------|--------|---------|---------------|
| `RowDD` | `@syncfusion/ej2-react-grids` | Row drag & drop | `allowRowDragAndDrop={true}` |
| `Freeze` | `@syncfusion/ej2-react-grids` | Frozen columns/rows/headers | `frozenColumns`, `frozenRows`, `column.freeze`, `isFrozen` |
| `DomVirtualization` | `@syncfusion/ej2-react-grids` | DOM-pool virtualization (see [dom-virtualization.md](dom-virtualization.md)) | `enableDomVirtualization={true}` |

> There is no `RowPinning` module or `allowRowPinning` property. Row pinning uses `isRowPinned`, `pinRows()` and `unpinRows()` and needs an `isPrimaryKey` column.

### Tooling, Formula & Highlight Modules

| Module | Import | Purpose | Required For |
|--------|--------|---------|---------------|
| `SideBar` | `@syncfusion/ej2-react-grids` | Tool panel side bar | `enableToolPanel={true}` (plus modules of each panel) |
| `Formula` | `@syncfusion/ej2-react-grids` | Spreadsheet-style formulas | `allowFormula` on columns |
| `Find` | `@syncfusion/ej2-react-grids` | Find and highlight matches | `toolbar={['Find']}` |
| `Highlight` | `@syncfusion/ej2-react-grids` | Flash changed cells | `enableHighlightOnDataChange={true}` |
| `AdvancedFilter` | `@syncfusion/ej2-react-grids` | Query Builder filter dialog | `allowAdvancedFiltering={true}` |
| `StatusBar` | `@syncfusion/ej2-react-grids` | Status bar panels | `enableStatusBar={true}` |

See [tool-panel.md](tool-panel.md), [formula.md](formula.md), [find-and-highlight.md](find-and-highlight.md), [highlight-changes.md](highlight-changes.md) and [filter-types.md](filter-types.md#4-advanced-filter).

## Module Dependencies

Some modules require other modules to function properly:

```
Edit ──> Toolbar only when you use toolbar Add/Edit/Delete/Update/Cancel items
Find, AdvancedFilter ──> Toolbar (their toolbar items)
CommandColumn ──> Edit (for edit commands)
Group + LazyLoadGroup ──> inject together
SideBar ──> plus the module of each panel (ColumnChooser, Filter, Edit)

VirtualScroll, InfiniteScroll, DomVirtualization ──> use one scrolling mode at a time
Sort, Filter, Page, ExcelExport, PdfExport, DetailRow, ColumnMenu, Reorder, Resize ──> independent
```

### Edit Mode Dependencies

```tsx
// Toolbar edit items require the Toolbar module
const editSettings = {
  allowEditing: true,
  allowAdding: true,
  mode: 'Dialog'
};

<GridComponent
  dataSource={data}
  editSettings={editSettings}
  toolbar={['Add', 'Edit', 'Delete', 'Update', 'Cancel']}
>
  {/* columns */}
  <Inject services={[Edit, Toolbar]} />  // Both required
</GridComponent>
```

## Bundle Optimization

### Minimal Bundle (Core Only)

Includes only basic grid display:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective } from '@syncfusion/ej2-react-grids';

// No Inject needed = smallest bundle
<GridComponent dataSource={data}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
  </ColumnsDirective>
</GridComponent>
```

### Read-Only Grid with Pagination

```tsx
import { GridComponent, Inject, Page } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} allowPaging={true}>
  {/* columns */}
  <Inject services={[Page]} />  // Only 1 module
</GridComponent>
```

### Full-Featured Grid

```tsx
import {
  GridComponent,
  Inject,
  Page,
  Sort,
  Filter,
  Group,
  Edit,
  Toolbar,
  ExcelExport,
  PdfExport,
  DetailRow,
  Selection,
  Aggregate,
  ColumnMenu,
  Resize,
  Reorder,
  ContextMenu,
  Clipboard,
  Print
} from '@syncfusion/ej2-react-grids';

<GridComponent
  dataSource={data}
  allowPaging={true}
  allowSorting={true}
  allowFiltering={true}
  allowGrouping={true}
  allowSelection={true}
  editSettings={{ mode: 'Dialog', allowEditing: true, allowAdding: true, allowDeleting: true }}
  toolbar={['Add', 'Edit', 'Delete', 'ExcelExport', 'PdfExport', 'Print', 'Search']}
  contextMenuItems={['Copy', 'ExcelExport', 'PdfExport']}
  showColumnMenu={true}
  allowExcelExport={true}
  allowPdfExport={true}
  allowResizing={true}
  allowReordering={true}
  detailTemplate={detailTemplate}
>
  {/* columns */}
  <Inject services={[
    Page, Sort, Filter, Group, Edit, Toolbar, ExcelExport, PdfExport,
    DetailRow, Selection, Aggregate, ColumnMenu, Resize, Reorder,
    ContextMenu, Clipboard, Print
  ]} />
</GridComponent>
```

### Estimated Bundle Sizes

```
Core Grid Only:          ~45 KB
+ Paging:               ~55 KB
+ Paging + Sorting:     ~65 KB
+ Paging + All Data Ops: ~90 KB
+ All Modules:          ~200 KB
```

## Feature-Module Mapping

### Table: Which Module for Which Feature

| Feature | Module | Optional | Notes |
|---------|--------|----------|-------|
| Display data | None | No | Core grid only |
| Pagination | `Page` | Yes | |
| Sorting | `Sort` | Yes | |
| Column Filtering | `Filter` | Yes | |
| Global Search | `Search` | Yes | Requires Toolbar |
| Row Grouping | `Group` | Yes | |
| Row/Cell Selection | `Selection` | Yes | Inject for selection API/cell and checkbox selection |
| Aggregates (Sum, Avg) | `Aggregate` | Yes | |
| Inline Editing | `Edit` | Yes | |
| Dialog Editing | `Edit` (+ `Toolbar` for toolbar items) | Yes | |
| Batch Editing | `Edit` | Yes | |
| Add/Delete Toolbar | `Toolbar` | Yes | Usually with Edit |
| Excel Export | `ExcelExport` | Yes | |
| PDF Export | `PdfExport` | Yes | |
| Print | `Print` | Yes | Usually with Toolbar |
| Virtual Scrolling | `VirtualScroll` | Yes | Alternative to pagination |
| Infinite Scrolling | `InfiniteScroll` | Yes | Cannot use with VirtualScroll |
| Master-Detail | `DetailRow` | Yes | |
| Right-Click Menu | `ContextMenu` | Yes | |
| Column Resizing | `Resize` | Yes | |
| Column Reordering | `Reorder` | Yes | |
| Column Menu | `ColumnMenu` | Yes | |
| Column Chooser | `ColumnChooser` | Yes | Usually in toolbar |
| Row Drag & Drop | `RowDD` | Yes | |
| Row Pinning | None (`isRowPinned`, `pinRows`) | Yes | Needs `isPrimaryKey` column |
| Frozen Columns/Rows | `Freeze` | Yes | |
| DOM Virtualization | `DomVirtualization` | Yes | `enableDomVirtualization` |
| Status Bar | `StatusBar` | Yes | `enableStatusBar` |
| Copy/Paste | `Clipboard` | Yes | |
| Tool Panel | `SideBar` + panel modules | Yes | Columns: `ColumnChooser`; Filters: `Filter`; Edit: `Edit, Selection` |
| Formula Cells | `Formula` | Yes | Add `Edit` for the formula editor |
| Find and Highlight | `Find, Toolbar` | Yes | Doesn't filter rows |
| Highlight Changes | `Highlight` | Yes | Needs `isPrimaryKey` column |
| Advanced Filter | `AdvancedFilter, Toolbar` | Yes | |
| Command Column | `CommandColumn` (+ `Edit` for edit commands) | Yes | |
| Foreign Key Column | `ForeignKey` | Yes | |
| Lazy Load Grouping | `Group, LazyLoadGroup` | Yes | |

### Common Feature Combinations

#### Read-Only Grid with Search & Paging
```tsx
<Inject services={[Page, Search, Toolbar]} />
```

#### Data Entry Grid (Inline Editing)
```tsx
<Inject services={[Edit]} />
```

#### Data Entry Grid (Dialog Editing with Validation)
```tsx
<Inject services={[Edit, Toolbar]} />
```

#### Analytics Grid (Grouping with Aggregates)
```tsx
<Inject services={[Group, Aggregate, Page, Sort, Filter]} />
```

#### Master-Detail Reporting
```tsx
<Inject services={[DetailRow, Page, Sort, Filter, Aggregate]} />
```

#### Exportable Data Grid
```tsx
<Inject services={[Page, Sort, Filter, ColumnMenu, Resize, Reorder, ExcelExport, PdfExport, Print, Toolbar]} />
```

#### Real-Time Data Grid
```tsx
<Inject services={[VirtualScroll, Page, Sort, Filter]} />
```

#### Mobile-Optimized Grid
```tsx
<Inject services={[ColumnChooser, ColumnMenu, Resize, Reorder, Page, Sort, Filter]} />
```

## Advanced Scenarios

### Lazy Module Loading

```tsx
import React, { useState, useEffect } from 'react';
import { GridComponent, Inject } from '@syncfusion/ej2-react-grids';

function App() {
  const [modules, setModules] = useState([]);

  useEffect(() => {
    const loadModules = async () => {
      const Page = (await import('@syncfusion/ej2-react-grids')).Page;
      setModules([Page]);
    };
    loadModules();
  }, []);

  return (
    <GridComponent dataSource={data}>
      {/* columns */}
      {modules.length > 0 && <Inject services={modules} />}
    </GridComponent>
  );
}

export default App;
```

### Dynamic Module Management

```tsx
import React, { useRef, useState } from 'react';
import { GridComponent, Inject, Page, Sort, Filter, Edit, Toolbar } from '@syncfusion/ej2-react-grids';

function App() {
  const gridRef = useRef(null);
  const [enableEdit, setEnableEdit] = useState(false);

  const toggleEditMode = () => {
    const modules = enableEdit ? [Page, Sort, Filter] : [Page, Sort, Filter, Edit, Toolbar];
    setEnableEdit(!enableEdit);
    // Re-inject would require re-rendering
  };

  return (
    <div>
      <button onClick={toggleEditMode}>
        {enableEdit ? 'Disable' : 'Enable'} Edit
      </button>
      
      <GridComponent
        ref={gridRef}
        dataSource={data}
        allowPaging={true}
        allowSorting={true}
        allowFiltering={true}
        editSettings={enableEdit ? { mode: 'Dialog', allowEditing: true } : {}}
        toolbar={enableEdit ? ['Add', 'Edit', 'Delete', 'Update', 'Cancel'] : []}
      >
        {/* columns */}
        <Inject services={enableEdit ? [Page, Sort, Filter, Edit, Toolbar] : [Page, Sort, Filter]} />
      </GridComponent>
    </div>
  );
}

export default App;
```

### Check if Module is Injected

```tsx
const gridRef = useRef<GridComponent>(null);

useEffect(() => {
  console.log('Edit injected:', gridRef.current?.ensureModuleInjected(Edit)); // boolean
}, []);
```
