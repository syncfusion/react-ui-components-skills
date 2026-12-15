# Columns in React Grid

## Table of Contents
- [Column Definition](#column-definition)
- [Column Types](#column-types)
- [Column Width](#column-width)
- [Column Templates](#column-templates)
- [Column Customization](#column-customization)
- [Advanced Column Features](#advanced-column-features)

## Column Definition

Columns are defined using `ColumnDirective` components within `ColumnsDirective`. Each column maps to a field in your data source.

### Basic Column Setup

```tsx
import { ColumnDirective, ColumnsDirective, GridComponent } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='OrderDate' headerText='Order Date' width='130' type='date' />
    <ColumnDirective field='Freight' headerText='Freight' width='120' format='C2' />
  </ColumnsDirective>
</GridComponent>
```

### Key Properties

| Property | Type | Purpose | Example |
|----------|------|---------|---------|
| `field` | string | Maps to data source field (required) | `field='OrderID'` |
| `headerText` | string | Column header label | `headerText='Order ID'` |
| `width` | string \| number | Column width | `width='100'` or `width='20%'` |
| `type` | string | Data type for formatting | `type='date'` |
| `format` | string | Number/date format | `format='C2'` |
| `textAlign` | string | Text alignment | `textAlign='Right'` |
| `allowSorting` | boolean | Enable sorting | `allowSorting={true}` |
| `allowFiltering` | boolean | Enable filtering | `allowFiltering={true}` |
| `isPrimaryKey` | boolean | Mark as primary key | `isPrimaryKey={true}` |
| `visible` | boolean | Show/hide column | `visible={true}` |
| `allowGrouping` | boolean | Enable grouping | `allowGrouping={true}` |

## Column Types

### String Type

Text values (default):

```tsx
<ColumnDirective field='CustomerID' headerText='Customer' type='string' />
```

### Number Type

Numeric values:

```tsx
<ColumnDirective field='Freight' headerText='Freight' type='number' format='C2' />
```

### Date Type

Date values:

```tsx
<ColumnDirective field='OrderDate' headerText='Order Date' type='date' format='yMd' />
```

### DateTime Type

Date and time values:

```tsx
<ColumnDirective field='OrderDate' headerText='Order Date' type='datetime' format='MM/dd/yyyy hh:mm a' />
```

### Boolean Type

True/false values:

```tsx
<ColumnDirective field='Verified' headerText='Verified' type='boolean' displayAsCheckBox={true} />
```

### Checkbox Type

Selection checkboxes:

```tsx
<ColumnDirective type='checkbox' width='50' />
```

## Column Width

### Pixel Width

Fixed width in pixels:

```tsx
<ColumnDirective field='OrderID' headerText='Order ID' width='100' />
```

### Percentage Width

Responsive width as percentage:

```tsx
<ColumnDirective field='OrderID' headerText='Order ID' width='20%' />
<ColumnDirective field='CustomerID' headerText='Customer' width='30%' />
<ColumnDirective field='Freight' headerText='Freight' width='25%' />
<ColumnDirective field='ShipCity' headerText='Ship City' width='25%' />
```

### Auto Width

`width` accepts pixels, `%` or a number; there is no `'auto'` keyword. To size to content, use the column `autoFit` property (below) or `grid.autoFitColumns(fieldNames?, startRowIndex?, endRowIndex?)`, e.g. in `dataBound`.

### Column Resize

Allow users to resize columns:

```tsx
<GridComponent allowResizing={true} resizeSettings={{ mode: 'Auto' }}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' minWidth='100' maxWidth='250' />
    <ColumnDirective field='Freight' width='100' allowResizing={false} />
  </ColumnsDirective>
  <Inject services={[Resize]} />
</GridComponent>
```

- Requires the `Resize` module. `minWidth`/`maxWidth` (px) limit resizing.
- `resizeSettings.mode`: `Normal` (fixed widths; empty space or horizontal scrollbar) or `Auto` (columns grow/shrink proportionally to fill the grid). Can be changed at runtime: `grid.resizeSettings.mode = 'Auto'`.
- Keyboard: when the resize handle is focused, Alt+→ decreases and Alt+← increases width by `resizeSettings.resizeStep`.
- Touch: tap the header's right edge, then drag the floating handler (appears on the left in RTL).
- Events: `resizeStart` (cancelable: `args.cancel = true`), `resizing`, `resizeStop` (`args.column`).
- Programmatic: `grid.getColumnByField('Freight').width = 200; grid.refreshColumns();`

### Auto-Fit Columns

Automatically fit columns to content:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Resize } from '@syncfusion/ej2-react-grids';

<GridComponent allowResizing={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' autoFit={true} />
  </ColumnsDirective>
  <Inject services={[Resize]} />
</GridComponent>
```

## Column Templates

### Cell Template

Custom cell rendering:

```tsx
const cellTemplate = (props) => {
  return (
    <div>
      <strong>${props.Freight}</strong>
    </div>
  );
};

<ColumnDirective field='Freight' headerText='Freight' template={cellTemplate} width='150' />
```

### Header Template

Custom header rendering:

```tsx
const headerTemplate = () => {
  return <div><strong>Freight Amount</strong></div>;
};

<ColumnDirective field='Freight' headerText='Freight' headerTemplate={headerTemplate} width='150' />
```

### Edit Template

Custom editor for inline editing:

```tsx
const editTemplate = (props) => {
  return (
    <input
      type='number'
      value={props.Freight}
      onChange={(e) => props.Freight = parseFloat(e.target.value)}
    />
  );
};

<ColumnDirective
  field='Freight'
  headerText='Freight'
  template={cellTemplate}
  editTemplate={editTemplate}
  width='150'
/>
```

## Column Customization

### Column Reordering

Allow users to reorder columns:

```tsx
<GridComponent allowReordering={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' allowReordering={false} />
  </ColumnsDirective>
  <Inject services={[Reorder]} />
</GridComponent>
```

- Requires the `Reorder` module; set column `allowReordering={false}` to pin a column's position.
- Events: `columnDragStart`, `columnDrag`, `columnDrop` (`ColumnDragEventArgs`: `column`, `target`).
- Methods (indexes are 0-based): `reorderColumnByIndex(fromIndex, toIndex)`, `reorderColumnByTargetIndex(fieldName | fieldName[], toIndex)`, `reorderColumns(fromFName, toFName)`, `reorderColumnByModel(fromColumn, toColumn)` (use for stacked headers).

### Column Spanning

Merge cells across columns:

```tsx
const gridRef = useRef(null);

const queryCellInfo = (args) => {
  if (args.data.OrderID === 10248) {
    args.colSpan = 2; // Span 2 columns
  }
};

<GridComponent ref={gridRef} queryCellInfo={queryCellInfo}>
  {/* columns */}
</GridComponent>

{/* Automatic: merges adjacent cells with identical values horizontally */}
<GridComponent dataSource={data} enableColumnSpan={true} />
```

`colSpan` is set on `queryCellInfo` args. Same limitations as row spanning (see Row Spanning).

### Frozen Columns

Keep columns visible while scrolling (inject `Freeze`; prefer `freeze='Left' | 'Right' | 'Fixed'`, see [frozen.md](frozen.md)):

```tsx
<ColumnDirective field='OrderID' headerText='Order ID' width='100' freeze='Left' />
<ColumnDirective field='CustomerID' headerText='Customer' width='120' />
```

### Hidden Columns

Hide columns from display:

```tsx
<ColumnDirective field='InternalNotes' headerText='Notes' visible={false} width='200' />
```

## Advanced Column Features

### Column Menu

Enable column operations menu with filtering, sorting, grouping:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Filter, Sort, Group, ColumnMenu } from '@syncfusion/ej2-react-grids';

<GridComponent showColumnMenu={true} allowFiltering={true} allowSorting={true} allowGrouping={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
  </ColumnsDirective>
  <Inject services={[Filter, Sort, Group, ColumnMenu]} />
</GridComponent>
```

**Column Menu Options:**
- Filter
- Sort Ascending/Descending
- Group by column
- AutoFit
- Column Chooser
- Custom menu items

```tsx
const columnMenuItems = [{ text: 'Clear Sorting', id: 'gridclearsorting' }]; // replaces default items
const columnMenuClick = (args) => { if (args.item.id === 'gridclearsorting') grid.clearSorting(); };
const columnMenuOpen = (args) => {            // per-column customization
  for (const item of args.items) {
    if (item.text === 'Filter' && args.column.field === 'OrderID') item.hide = true;
  }
};
<GridComponent showColumnMenu={true} columnMenuItems={columnMenuItems}
  columnMenuClick={columnMenuClick} columnMenuOpen={columnMenuOpen}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' showColumnMenu={false} /> {/* no menu for this column */}
  </ColumnsDirective>
</GridComponent>
```

### Foreign Key Column

Display related data from another source:

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, ForeignKey } from '@syncfusion/ej2-react-grids';

const employeeData = [
  { EmployeeID: 1, EmployeeName: 'Nancy Davolio' },
  { EmployeeID: 2, EmployeeName: 'Andrew Fuller' },
  { EmployeeID: 3, EmployeeName: 'Janet Leverling' }
];

function App() {
  return (
    <GridComponent dataSource={orders}>
      <ColumnsDirective>
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
        <ColumnDirective
          field='EmployeeID'
          headerText='Employee'
          foreignKeyField='EmployeeID'
          foreignKeyValue='EmployeeName'
          dataSource={employeeData}
          width='150'
        />
        <ColumnDirective field='Freight' headerText='Freight' format='C2' />
      </ColumnsDirective>
      <Inject services={[ForeignKey]} />
    </GridComponent>
  );
}

export default App;
```

**Foreign Key Features:**
- Edit with dropdown selection
- Display lookup value instead of ID
- Works with filtering and sorting
- Supports hierarchical data

**Foreign Key Scenarios:**
- `foreignKeyField` defaults to `field`; set it only when the foreign source key name differs. `foreignKeyValue` is the field displayed.
- **Remote data**: set column `dataSource` to a `DataManager` (e.g. `ODataV4Adaptor`/`UrlAdaptor`, `crossDomain: true`).
- **Custom edit control** (default is `DropDownList`): `edit={{ create, write, read, destroy }}`. `write(args)` gets `args.element`, `args.column`, `args.foreignKeyData`; `read` must return the *key* (e.g. EmployeeID), not the display text. Needs `isPrimaryKey` on a column and `Edit` injected.
- **Custom filter UI** (default is `AutoComplete`): `filter={{ ui: { create, write, read } }}`; in `read` call `args.fltrObj.filterByColumn(args.column.field, args.operator, value)`.
- **Filter bar template**: `filterBarTemplate={{ create, write }}`; filter via `grid.filterByColumn('EmployeeID','equal',v)` and clear with `grid.removeFilteredColsByField('EmployeeID')`.
- **Aggregates**: built-in types don't work on FK columns; use `type='Custom'` with `customAggregate` and `getForeignData(grid.getColumnByField(col.field), rowObj)[0]` (import from `@syncfusion/ej2-react-grids`); inject `Aggregate`.
- **Column template**: in `template`, the FK record is `props.foreignKeyData` (guard for undefined), e.g. `props.foreignKeyData.ContactName`.
- **Multiple FK columns** are allowed (each with its own `dataSource`); combine with `validationRules={{ required: true }}` when editing.

```tsx
const edit = {
  create: () => createElement('input'),
  write: (args: any) => {
    ac = new AutoComplete({ dataSource: new DataManager(employeeData),
      fields: { value: args.column.foreignKeyValue },
      value: args.foreignKeyData[0][args.column.foreignKeyValue] });
    ac.appendTo(args.element);
  },
  read: () => {
    const r = new DataManager(employeeData).executeLocal(new Query().where('FirstName', 'equal', ac.value));
    return r.length && getValue('EmployeeID', r[0]);
  },
  destroy: () => ac.destroy()
};
```

### Column Chooser

Allow users to show/hide columns dynamically:

```tsx
import { GridComponent, Inject, ColumnChooser, Toolbar } from '@syncfusion/ej2-react-grids';

<GridComponent toolbar={['ColumnChooser']} showColumnChooser={true}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='OrderDate' headerText='Order Date' width='130' />
  </ColumnsDirective>
  <Inject services={[ColumnChooser, Toolbar]} />
</GridComponent>
```

#### Column Chooser Modes

The Grid supports two column chooser modes that control how visibility changes are applied:

**Mode 1: Default Mode**
Changes apply only after clicking the "OK" button in the column chooser dialog:

```tsx
<GridComponent dataSource={data} toolbar={['ColumnChooser']} showColumnChooser={true} columnChooserSettings={{ mode: 'Default' }}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
    <ColumnDirective field='CustomerName' headerText='Customer Name' width='150' />
  </ColumnsDirective>
  <Inject services={[ColumnChooser, Toolbar]} />
</GridComponent>
```

**Mode 2: Immediate Mode**
Column visibility changes apply automatically when checked/unchecked without clicking OK:

```tsx
function App() {
  const columnChooserSettings: ColumnChooserSettingsModel = { 
    mode: 'Immediate',
    immediateModeDelay: 500 // Optional: delay in ms before applying changes
  };

  return (
    <GridComponent dataSource={data} toolbar={['ColumnChooser']} showColumnChooser={true} columnChooserSettings={columnChooserSettings}>
      <ColumnsDirective>
        <ColumnDirective field='OrderID' headerText='Order ID' width='100' />
        <ColumnDirective field='CustomerName' headerText='Customer Name' width='150' />
      </ColumnsDirective>
      <Inject services={[ColumnChooser, Toolbar]} />
    </GridComponent>
  );
}
```

#### Hide Specific Column from Chooser

Prevent certain columns from appearing in the column chooser:

```tsx
<ColumnDirective 
  field='OrderID' 
  headerText='Order ID' 
  width='100' 
  showInColumnChooser={false} 
/>
```

#### Column Chooser Event and Templates

`beforeOpenColumnChooser` args (`ColumnChooserEventArgs`: `element`, `columns`, `dialogInstance`, `searchOperator`) allow customizing the list:

```tsx
const beforeOpenColumnChooser = (args) => {
  args.columns = args.columns.filter((c) => c.field !== 'Freight'); // change the listed columns
};
<GridComponent showColumnChooser={true} toolbar={['ColumnChooser']}
  beforeOpenColumnChooser={beforeOpenColumnChooser}
  columnChooserSettings={{ headerTemplate, template, footerTemplate }} />
```

- `columnChooserSettings.headerTemplate` / `template` (content, e.g. TreeView) / `footerTemplate` (replaces default OK/Cancel).
- Search box: `columnChooserSettings.enableSearching` (default `true`); default search `operator` is `startsWith` (set `operator: 'contains'` etc.). `ignoreAccent` (default `false`) ignores diacritics.
- `columnChooserSettings.allowReordering` (default `false`): reorder columns inside the chooser by drag/drop or Alt+Up/Down; needs grid `allowReordering` and `Reorder` injected. `renderCustomColumnChooser` replaces the default UI.
- Open externally: `grid.openColumnChooser(x, y)`.

### Multi-Column Header

Group columns under a single header:

```tsx
<GridComponent dataSource={data}>
  <ColumnsDirective>
    <ColumnDirective headerText='Order Details' columns={[
      { field: 'OrderID', headerText: 'Order ID', width: '100' },
      { field: 'OrderDate', headerText: 'Order Date', width: '130' }
    ]} />
    <ColumnDirective headerText='Shipping' columns={[
      { field: 'ShipCity', headerText: 'City', width: '120' },
      { field: 'ShipCountry', headerText: 'Country', width: '150' }
    ]} />
  </ColumnsDirective>
</GridComponent>
```

### Column Styling

Column has no `cssClass`/`customClass` property. Use `customAttributes` (applied to the column's cells) or `queryCellInfo`:

```tsx
<ColumnDirective
  field='Freight'
  headerText='Freight'
  customAttributes={{ class: 'freight-column' }}
  width='120'
/>

<style>{`
  .freight-column {
    background-color: #f0f0f0;
    font-weight: bold;
  }
`}</style>
```

### Format Columns

Apply number and date formatting:

```tsx
// Currency format
<ColumnDirective field='Freight' format='C2' />

// Date format
<ColumnDirective field='OrderDate' format='yMd' />

// Percent format
<ColumnDirective field='Percentage' format='P2' />

// Custom number format
<ColumnDirective field='Quantity' format='N3' /> {/* 1,234.567 */}
```

### Column Validation

Validate column data during editing:

```tsx
<GridComponent editSettings={{ mode: 'Dialog', allowEditing: true }}>
  <ColumnsDirective>
    <ColumnDirective
      field='OrderID'
      headerText='Order ID'
      isPrimaryKey={true}
      validationRules={{ required: true }}
    />
    <ColumnDirective
      field='Freight'
      headerText='Freight'
      validationRules={{ min: 0, max: 10000, required: true }}
    />
    <ColumnDirective
      field='CustomerID'
      headerText='Customer'
      validationRules={{ required: true, minLength: 3, maxLength: 5 }}
    />
  </ColumnsDirective>
</GridComponent>
```

### Row Spanning

Span a cell across multiple rows:

```tsx
const gridRef = useRef(null);

// rowSpan is set on queryCellInfo args (not rowDataBound)
const queryCellInfo = (args) => {
  if (args.data.OrderID === 10248 && args.column.field === 'CustomerID') {
    args.rowSpan = 2; // merge this cell with the next row's cell
  }
};

<GridComponent ref={gridRef} queryCellInfo={queryCellInfo}>
  {/* columns */}
</GridComponent>

{/* Automatic: merges adjacent cells with identical values */}
<GridComponent dataSource={data} enableRowSpan={true} />
```

Row/column spanning limitations: `updateCell` does not work on spanned cells; not compatible with virtualization, infinite scrolling, grouping, row drag and drop, autofill, editing (inline/batch/CRUD), detail template, export, foreign key, hierarchy grid.

### Column Lock

`lockColumn` (default `false`) prevents the column from being reordered and other columns from being dropped before it:

```tsx
<ColumnDirective field='OrderID' headerText='Order ID' lockColumn={true} />
```

### Stack Column

Stacked header: nest `columns` under a parent `headerText` (same mechanism as Multi-Column Header):

```tsx
<GridComponent dataSource={stackedHeaderData}>
  <ColumnsDirective>
    <ColumnDirective
      field="CustomerID"
      headerText="Customer ID"
      width="160"
      textAlign="Right"
      isPrimaryKey={true}
    ></ColumnDirective>
    <ColumnDirective
      field="CustomerName"
      headerText="Name"
      width="150"
      minWidth="120"
    ></ColumnDirective>
    <ColumnDirective
      columns={[
        {
          field: 'OrderID',
          headerText: 'ID',
          textAlign: 'Right',
          width: 110,
        },
        {
          field: 'OrderDate',
          headerText: 'Date',
          textAlign: 'Right',
          width: 110,
        },
      ]}
      headerText="Order Details"
      textAlign="Center"
    />
  </ColumnsDirective>
</GridComponent>
```
