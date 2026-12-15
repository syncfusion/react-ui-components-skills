# Context Menu in React Grid

## Table of Contents
- [Overview](#overview)
- [Built-in Context Menu](#built-in-context-menu)
- [Custom Context Menu](#custom-context-menu)
- [Event Handling](#event-handling)

## Overview

Context menu provides quick access to common operations when right-clicking on grid cells or rows.

## Built-in Context Menu

### Enable Context Menu

```tsx
import { GridComponent, Inject, ContextMenu } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} contextMenuItems={['Copy', 'ExcelExport', 'PdfExport']}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
  </ColumnsDirective>
  <Inject services={[ContextMenu]} />
</GridComponent>
```

### Built-in Menu Items

| Area | Items |
|---|---|
| Header | `AutoFit`, `AutoFitAll`, `Group`, `Ungroup`, `SortAscending`, `SortDescending` |
| Content | `Edit`, `Delete`, `Save`, `Cancel`, `Copy`, `PdfExport`, `ExcelExport`, `CsvExport`, `PinRow`, `UnpinRow` (plus chart types) |
| Pager | `FirstPage`, `PrevPage`, `LastPage`, `NextPage` |

There is no `CopyWithHeader` built-in; add a custom item calling `grid.copy(true)`. Inject the modules each item needs (`Edit`, `Sort`, `Group`, `Resize`, `Page`, `ExcelExport`, `PdfExport`) and enable the matching props (`allowSorting`, `allowGrouping`, `allowExcelExport`, `allowPdfExport`, `editSettings.allowEditing/allowDeleting`). Set `isPrimaryKey` for Edit/Delete.

```tsx
<GridComponent contextMenuItems={['AutoFit', 'SortAscending', 'Copy', 'Edit', 'Delete', 'Save', 'Cancel', 'ExcelExport', 'NextPage']}
  editSettings={{ allowEditing: true, allowDeleting: true }} allowSorting allowPaging allowExcelExport>
  {/* columns */}
  <Inject services={[ContextMenu, Edit, Sort, Page, Resize, ExcelExport]} />
</GridComponent>
```

## Custom Context Menu

### Add Custom Menu Items

```tsx
const customContextMenu = [
  {
    text: 'Copy',
    target: '.e-content',
    id: 'grid-copy'
  },
  {
    text: 'View Details',
    target: '.e-content',
    id: 'grid-details'
  },
  {
    text: 'Send Email',
    target: '.e-content',
    id: 'grid-email'
  },
  {
    text: 'Generate Report',
    target: '.e-content',
    id: 'grid-report'
  }
];

<GridComponent
  dataSource={data}
  contextMenuItems={customContextMenu}
  contextMenuClick={handleContextMenuClick}
>
  {/* columns */}
  <Inject services={[ContextMenu]} />
</GridComponent>
```

### Context Menu with Icons

```tsx
const contextMenuItems = [
  {
    text: 'Copy',
    iconCss: 'e-icons e-copy',
    target: '.e-content',
    id: 'grid-copy'
  },
  {
    text: 'Edit',
    iconCss: 'e-icons e-edit',
    target: '.e-content',
    id: 'grid-edit'
  },
  {
    text: 'Delete',
    iconCss: 'e-icons e-delete',
    target: '.e-content',
    id: 'grid-delete'
  }
];

<GridComponent contextMenuItems={contextMenuItems}>
  {/* columns */}
</GridComponent>
```

### Submenu Items

```tsx
const contextMenuItems = [
  {
    text: 'Export',
    id: 'grid-export',
    items: [
      { text: 'Excel', id: 'grid-excel' },
      { text: 'PDF', id: 'grid-pdf' },
      { text: 'CSV', id: 'grid-csv' }
    ]
  },
  {
    text: 'Tools',
    id: 'grid-tools',
    items: [
      { text: 'Sort', id: 'grid-sort' },
      { text: 'Filter', id: 'grid-filter' }
    ]
  }
];

<GridComponent contextMenuItems={contextMenuItems}>
  {/* columns */}
</GridComponent>
```

## Event Handling

### Handle Context Menu Click

```tsx
const contextMenuClick = (args) => {
  if (args.item.id === 'grid-copy') {
    // Custom copy logic
    console.log('Copying selected data...');
  }
  
  if (args.item.id === 'grid-details') {
    // Show details dialog
    const selectedRecord = gridRef.current.getSelectedRecords()[0];
    showDetailsDialog(selectedRecord);
  }

  if (args.item.id === 'grid-email') {
    // Send email logic
    const selectedRecord = gridRef.current.getSelectedRecords()[0];
    sendEmailTo(selectedRecord.CustomerID);
  }
};

<GridComponent
  dataSource={data}
  contextMenuItems={customMenu}
  contextMenuClick={contextMenuClick}
>
  {/* columns */}
  <Inject services={[ContextMenu]} />
</GridComponent>
```

### Context Menu Before Open

The grid event is `contextMenuOpen` (not `beforeOpen`); set `args.cancel = true` to suppress the menu.

```tsx
const contextMenuOpen = (args) => {
  // args.items, args.element, args.rowInfo, args.event
  if (args.rowInfo?.rowData?.Status === 'Locked') args.cancel = true;
};

<GridComponent
  dataSource={data}
  contextMenuOpen={contextMenuOpen}
  contextMenuItems={contextMenuItems}
>
  {/* columns */}
  <Inject services={[ContextMenu]} />
</GridComponent>
```

### Enable/Disable and Show/Hide Items

Use the inner menu: `grid.contextMenuModule.contextMenu`. Default items are matched by rendered text (e.g. `'Edit Record'`, `'Delete Record'`, `'Copy'`).

```tsx
grid.contextMenuModule.contextMenu.enableItems(['Copy'], false); // disable
grid.contextMenuModule.contextMenu.hideItems(['Edit Record', 'Delete Record']);
grid.contextMenuModule.contextMenu.showItems(['Edit Record', 'Delete Record']);
```

### Open on Left Click

(Relies on the non-public `contextMenuBeforeOpen`; unsupported pattern.) Cancel the right-click open and call `open(top, left)` from a click handler:

```tsx
let lastClick;
const created = () => {
  grid.contextMenuModule.contextMenu.beforeOpen = (args) => {
    if (args.event instanceof MouseEvent && args.event.which === 3) args.cancel = true;
    args.event = lastClick;
    grid.contextMenuModule.contextMenuBeforeOpen(args);
  };
};
// useEffect: document.getElementById('Grid').onclick = (e) => { lastClick = e;
//   grid.contextMenuModule.contextMenu.open(e.pageY + pageYOffset, e.pageX + pageXOffset); };
<GridComponent id='Grid' created={created} ref={g => grid = g} contextMenuItems={items} />
```

### Event args

- `contextMenuClick`: `item`, `column`, `rowInfo`, `element`, `event`.
- `contextMenuOpen`: `items`, `element`, `column`, `rowInfo`, `event`, `cancel`.
