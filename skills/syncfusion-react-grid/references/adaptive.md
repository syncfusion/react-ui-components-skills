# Adaptive Mode in React Grid

## Adaptive Dialogs

Enable `enableAdaptiveUI` to render filter, sort, and edit dialogs in full-screen mode. Apply `e-bigger` class to parent element.

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Filter, Sort, Edit, Toolbar, Page } from '@syncfusion/ej2-react-grids';

<div className="e-adaptive-demo e-bigger">
  <GridComponent 
    dataSource={data}
    enableAdaptiveUI={true}
    allowFiltering={true}
    allowSorting={true}
    allowPaging={true}
    editSettings={{ allowEditing: true, allowAdding: true, allowDeleting: true, mode: 'Dialog' }}
  >
    <ColumnsDirective>
      <ColumnDirective field='OrderID' headerText='Order ID' width='150' isPrimaryKey={true} />
      <ColumnDirective field='CustomerID' headerText='Customer Name' width='160' />
      <ColumnDirective field='Freight' headerText='Freight' width='150' format='C2' />
    </ColumnsDirective>
    <Inject services={[Filter, Sort, Edit, Toolbar, Page]} />
  </GridComponent>
</div>
```

Adaptive dialogs also cover column chooser (and column menu, Horizontal mode only). To render dialogs inside a container instead of full screen, set `adaptiveDlgTarget` in `load`:

```tsx
const load = () => {
  grid.adaptiveDlgTarget = document.getElementsByClassName('e-mobile-content')[0] as HTMLElement;
};
```

## Vertical Row Rendering

Set `rowRenderingMode="Vertical"` to display rows vertically (default is Horizontal). Requires `enableAdaptiveUI={true}`.

Supported Features: Paging, Sorting, Filtering, Selection, Dialog Editing, Aggregates, Infinite Scroll, Toolbar

Note: Column Menu (grouping, sorting, autofit, filter, column chooser) only works in Horizontal mode. In Vertical mode the toolbar shows Add/Edit/Delete/Search/Filter/Sort/`toolbarTemplate` when the feature is enabled, and ColumnChooser, Print, PdfExport, ExcelExport, CsvExport move into a three-dot overflow icon. Paging includes a page-size dropdown.

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Filter, Sort, Edit, Toolbar, Page } from '@syncfusion/ej2-react-grids';

<GridComponent 
  dataSource={data}
  enableAdaptiveUI={true}
  rowRenderingMode="Vertical"
  allowFiltering={true}
  allowSorting={true}
  allowPaging={true}
  editSettings={{ allowEditing: true, mode: 'Dialog' }}
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='150' isPrimaryKey={true} />
    <ColumnDirective field='CustomerID' headerText='Customer Name' width='160' />
    <ColumnDirective field='Freight' headerText='Freight' width='150' format='C2' />
  </ColumnsDirective>
  <Inject services={[Filter, Sort, Edit, Toolbar, Page]} />
</GridComponent>
```

## Adaptive UI Modes

Use `adaptiveUIMode` property:
- `'Both'` (default): Render on mobile and desktop
- `'Mobile'`: Render only on mobile screens
- `'Desktop'`: Render only on desktop screens

```tsx
<GridComponent 
  dataSource={data}
  enableAdaptiveUI={true}
  adaptiveUIMode="Mobile"
  allowFiltering={true}
  allowSorting={true}
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='150' isPrimaryKey={true} />
    <ColumnDirective field='CustomerID' headerText='Customer Name' width='160' />
  </ColumnsDirective>
  <Inject services={[Filter, Sort]} />
</GridComponent>
```
