# Editing in React Grid

## Table of Contents
- [Rules](#rules)
- [Overview](#overview)
- [Setup Editing](#setup-editing)
- [Edit Modes](#edit-modes)
- [Edit Configuration](#edit-configuration)
- [Validation](#validation)
- [Advanced Editing](#advanced-editing)

## Rules

> ⚠️ Do not use `allowEditing` on `<GridComponent>`.

## Overview

Editing enables users to create, update, and delete records directly in the grid with multiple edit modes and validation support.

## Setup Editing

### Inject Edit Module

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Edit, Toolbar } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data}>
  <Inject services={[Edit]} />
</GridComponent>
```

### Enable Editing

```tsx
const editSettings = {
  allowEditing: true,
  allowAdding: true,
  allowDeleting: true,
  mode: 'Dialog'
};

<GridComponent
  dataSource={data}
  editSettings={editSettings}
  toolbar={['Add', 'Edit', 'Delete', 'Update', 'Cancel']}
>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='100' isPrimaryKey={true} />
    <ColumnDirective field='CustomerID' headerText='Customer' width='120' />
    <ColumnDirective field='Freight' headerText='Freight' width='100' format='C2' />
  </ColumnsDirective>
  <Inject services={[Edit, Toolbar]} />
</GridComponent>
```

## Edit Modes

### Inline Editing

Edit single row inline:

```tsx
const editSettings = {
  mode: 'Normal',
  allowEditing: true,
  allowAdding: true,
  allowDeleting: true
};

<GridComponent editSettings={editSettings}>
  {/* columns */}
  <Inject services={[Edit]} />
</GridComponent>
```

### Batch Editing

Edit multiple rows at once:

```tsx
const editSettings = {
  mode: 'Batch',
  allowEditing: true,
  allowAdding: true,
  allowDeleting: true
};

<GridComponent editSettings={editSettings}>
  {/* columns */}
  <Inject services={[Edit]} />
</GridComponent>
```

### Cell Editing

`editSettings.mode` is `Normal` (inline editing, default), `Batch` or `Dialog` in the public docs. The 35.2.x package also accepts `'Cell'` (typings and `CellEdit` in the compiled edit module), but the docs do not describe it, so this skill does not rely on it. For documented cell-level editing use `mode: 'Batch'` (cells edit on double-click; call `grid.editCell(rowIndex, field)` to start from code, see Single-Click Cell Editing).

```tsx
const editSettings = { mode: 'Batch', allowEditing: true };
<GridComponent editSettings={editSettings}>
  {/* columns */}
  <Inject services={[Edit]} />
</GridComponent>
```

### Batch Confirmation, Cancel and New Row Position

```tsx
// showConfirmDialog (default true): confirm on Update/Cancel; showDeleteConfirmDialog (default false): confirm on delete
const editSettings = { mode: 'Batch', allowEditing: true, allowAdding: true, allowDeleting: true,
  showConfirmDialog: false, showDeleteConfirmDialog: true,
  newRowPosition: 'Bottom' }; // 'Top' (default) | 'Bottom'; Normal and Batch modes only

// Block operations per row in batch mode (set args.cancel = true)
<GridComponent editSettings={editSettings}
  cellEdit={(args) => { if (args.rowData.Role === 'Admin') args.cancel = true; }}
  beforeBatchAdd={(args) => { if (!canAdd) args.cancel = true; }}
  beforeBatchDelete={(args) => { if (args.rowData.Role === 'Admin') args.cancel = true; }} />
```

With `newRowPosition: 'Bottom'`, pressing Tab in the last cell adds another row. Customize the delete dialog text with `L10n.load({'en-US': {grid: {OKButton, CancelButton, ConfirmDelete}}})` and set `grid.editModule.dialogObj.header` in `toolbarClick`.

### Dialog Editing

Edit in a modal dialog:

```tsx
const editSettings = {
  mode: 'Dialog',
  allowEditing: true,
  allowAdding: true,
  allowDeleting: true
};

<GridComponent editSettings={editSettings}>
  {/* columns */}
  <Inject services={[Edit]} />
</GridComponent>
```

## Edit Configuration

### Edit Triggers

- Double-click a row: starts editing in the configured mode (on by default; disable with `allowEditOnDblClick: false`)
- Toolbar buttons: Click Edit/Add/Delete buttons
- Keyboard: Press F2 to edit, Insert for add, Delete to remove
- Programmatic: `addRecord`, `startEdit`, `deleteRecord`, `endEdit`, `closeEdit`

> ⚠️ If editing/deleting only works on the first row, no column has `isPrimaryKey={true}`.

```tsx
const editSettings = {
  allowEditOnDblClick: true,  // default true
  allowEditing: true,
  mode: 'Dialog'
};

<GridComponent editSettings={editSettings}>
  {/* columns */}
</GridComponent>
```

Other `editSettings` options: `allowNextRowEdit` (default false; Tab/Enter moves editing to the next row), `showAddNewRow` (default false; shows a permanent add-row form), `template`/`headerTemplate`/`footerTemplate` (Dialog mode), `dialog` (dialog `IDialogUI` options such as `params`, `closeOnEscape`), `enableBatchUndoRedo` (undo/redo of committed batch saves; needs `enableUndoRedo`).

### Primary Key Requirement

```tsx
<ColumnDirective
  field='OrderID'
  headerText='Order ID'
  width='100'
  isPrimaryKey={true}  // Mark as primary key for CRUD
/>
```

### Read-Only Columns

```tsx
<ColumnDirective
  field='OrderID'
  headerText='Order ID'
  width='100'
  isPrimaryKey={true}
  allowEditing={false}  // Can't edit primary key
/>
```

## Validation

### Column Validation Rules

Always match the validation rule to the column's data type. Using the wrong rule causes incorrect validation messages (e.g., applying `min`/`max` to a string column shows a number-based message like "ShipName must be at least 3" instead of "must have at least 3 characters").

```tsx
{/* ✅ Number column — use min/max */}
<ColumnDirective
  field='Freight'
  headerText='Freight'
  width='100'
  type='number'
  validationRules={{ required: true, min: 0, max: 10000 }}
/>

{/* ✅ String column — use minLength/maxLength, NOT min/max */}
<ColumnDirective
  field='CustomerID'
  headerText='Customer ID'
  width='120'
  type='string'
  validationRules={{ required: true, minLength: 5, maxLength: 5 }}
/>

{/* ✅ Date column — only required applies */}
<ColumnDirective
  field='OrderDate'
  headerText='Order Date'
  width='130'
  type='date'
  format='yMd'
  validationRules={{ required: true }}
/>

{/* ❌ Wrong — min/max applied to a string column produces wrong message */}
{/* <ColumnDirective field='ShipName' validationRules={{ min: 3 }} /> */}

{/* ❌ Wrong — minLength/maxLength applied to a number column produces wrong message */}
{/* <ColumnDirective field='Freight' validationRules={{ minLength: 1 }} /> */}
```

### Validation Rules Reference

| Rule | Applies to | Description | Example |
|------|-----------|-------------|---------|
| `required` | All types | Field must not be empty | `{ required: true }` |
| `minLength` | **String only** | Minimum character count | `{ minLength: 3 }` |
| `maxLength` | **String only** | Maximum character count | `{ maxLength: 50 }` |
| `min` | **Number only** | Minimum numeric value | `{ min: 0 }` |
| `max` | **Number only** | Maximum numeric value | `{ max: 10000 }` |

### Custom Validation

Pass `[fn, message]` as a rule value inside `validationRules` (there is no `customValidate` column property):

```tsx
const customFn = (args) => {
  return args['value'].length >=5;
};
const customerIDRules = {
  minLength: [customFn, 'Need atleast 5 letters'],
  required: true
};
<ColumnDirective
  field='CustomerID'
  validationRules={customerIDRules}
/>
```

## Advanced Editing

### Custom Edit Dialog Templates

```tsx
import React, { useRef } from 'react';

function GridWithCustomEditDialog() {
  const gridRef = useRef(null);

  const dialogTemplate = (props) => {
    return (
      <div style={{ padding: '20px' }}>
        <div>
          <label>Order ID:</label>
          <input
            type='text'
            value={props.OrderID}
            disabled
            style={{ width: '100%', padding: '8px', marginTop: '5px' }}
          />
        </div>
        <div style={{ marginTop: '15px' }}>
          <label>Customer:</label>
          <input
            type='text'
            value={props.CustomerID}
            onChange={(e) => props.CustomerID = e.target.value}
            style={{ width: '100%', padding: '8px', marginTop: '5px' }}
          />
        </div>
        <div style={{ marginTop: '15px' }}>
          <label>Freight:</label>
          <input
            type='number'
            value={props.Freight}
            onChange={(e) => props.Freight = parseFloat(e.target.value)}
            style={{ width: '100%', padding: '8px', marginTop: '5px' }}
          />
        </div>
      </div>
    );
  };

  return (
    <GridComponent
      ref={gridRef}
      dataSource={data}
      editSettings={{
        mode: 'Dialog',
        template: dialogTemplate,
        allowEditing: true,
        allowAdding: true,
        allowDeleting: true
      }}
    >
      {/* columns */}
      <Inject services={[Edit, Toolbar]} />
    </GridComponent>
  );
}

export default GridWithCustomEditDialog;
```

### Batch Editing with Validation

```tsx
import React, { useRef } from 'react';

function GridWithBatchEditing() {
  const gridRef = useRef(null);

  const batchAdd = () => {
    // addRecord(data?, index?) takes a single record; call it once per row
    gridRef.current.addRecord({ OrderID: 10251, CustomerID: 'VICTE', Freight: 41.34 });
    gridRef.current.addRecord({ OrderID: 10252, CustomerID: 'SUPRD', Freight: 51.30 });
  };

  const batchSave = () => {
    const changedRecords = gridRef.current.getBatchChanges();
    console.log('Changed Records:', changedRecords);
    // Send to server
  };

  return (
    <div>
      <button onClick={batchAdd}>Add Multiple</button>
      <button onClick={batchSave}>Save Changes</button>

      <GridComponent
        ref={gridRef}
        dataSource={data}
        editSettings={{
          mode: 'Batch',
          allowEditing: true,
          allowAdding: true,
          allowDeleting: true
        }}
        actionComplete={(args) => {
          if (args.requestType === 'save') {
            console.log('Batch save completed');
          }
        }}
      >
        <ColumnsDirective>
          <ColumnDirective field='OrderID' headerText='Order ID' isPrimaryKey={true} />
          <ColumnDirective
            field='Freight'
            headerText='Freight'
            validationRules={{ required: true, min: 0 }}
          />
        </ColumnsDirective>
        <Inject services={[Edit, Toolbar]} />
      </GridComponent>
    </div>
  );
}

export default GridWithBatchEditing;
```

### Undo/Redo for Batch Editing

It automatically tracks all changes (cell edits, row additions, and row deletions) and allows users to revert or reapply them before saving.

- **Undo**: Reverts the last change (edit, add, or delete operation) — Press **Ctrl + Z** (**Cmd + Z** on macOS)
- **Redo**: Restores an undo action — Press **Ctrl + Y** or **Ctrl + Shift + Z** (**Cmd + Shift + Z** on macOS)
- Works when `editSettings.enableUndoRedo: true` is set. This property is in `editSettings`, not on the grid.
- Undo/Redo buttons appear in the toolbar when the `'Undo'` and `'Redo'` items are added
- `undoEdit()` and `redoEdit()` run the same actions from code. They need `enableUndoRedo`; `enableBatchUndoRedo` is not required.
- Default stack limit: 20 actions (controlled by `undoRedoLimit` property)
- `enableBatchUndoRedo: true` (with `enableUndoRedo`) also makes committed batch saves (after **Update**) undoable. Undo of a remote save is best-effort, not atomic: a failing request stops the replay and leaves earlier replayed records changed.
- Keyboard undo is ignored while a single-row editor is open, except in Batch mode.

#### Enable Undo/Redo

```tsx
import React from 'react';
function GridWithUndoRedo() {
    const editOptions: EditSettingsModel = { allowEditing: true, mode: 'Batch', enableUndoRedo: true};
    const toolbarOptions: ToolbarItems[] = ['Add', 'Delete', 'Update', 'Cancel', 'Undo', 'Redo'];
    return (
        <GridComponent dataSource={inventoryStoreData} editSettings={editOptions} allowPaging={true} toolbar={toolbarOptions} height={265}>
            <ColumnsDirective>
                <ColumnDirective field='ID' headerText='ID' width='120' textAlign="Right" isPrimaryKey={true}/>
                <ColumnDirective field='VendorA' headerText='Vendor A (units)' width='160' textAlign='Right' editType='numericedit'/>
            </ColumnsDirective>
            <Inject services={[Edit, Toolbar, Page]} />
        </GridComponent>
    );
}
export default GridWithUndoRedo;
```

#### Control Undo/Redo Stack Limit

The `undoRedoLimit` property (in `editSettings`) controls the maximum number of undo and redo actions stored in the stack. Default value is `20` actions.

```tsx
const editOptions: EditSettingsModel = { allowEditing: true, mode: 'Batch', enableUndoRedo: true, undoRedoLimit: 50 }; // Increase to 50 actions (default is 20)
```

### Cancel Cell Editing Based on Condition

Cancel the edit operations for a particular cell based on specific conditions. In Batch mode use the `cellEdit` event (`args.rowData`, `args.columnName`, `args.cancel`); `actionBegin` does not fire per cell.

```tsx
function GridWithCancelEditing() {
  const handleCellEdit = (args) => {
    // Prevent editing completed orders
    if (args.rowData['Status'] === 'Completed') {
      args.cancel = true;
    }
    // Prevent editing specific columns
    if (args.columnName === 'OrderID') {
      args.cancel = true;
    }
  };
  return (
    <GridComponent dataSource={data} editSettings={{ mode: 'Batch', allowEditing: true }} cellEdit={handleCellEdit}>
      {/* columns */}
      <Inject services={[Edit]} />
    </GridComponent>
  );
}
```

### Single-Click Cell Editing

Enable cell editing with a single click instead of double-click:

```tsx
import React, { useRef } from 'react';
function GridWithSingleClickEditing() {
  const gridRef = useRef(null);
  const onClick = (args) => {
    if (args.target.classList.contains('e-rowcell')) {
      const rowIndex = parseInt(args.target.getAttribute('data-index'));
      const colIndex = parseInt(args.target.getAttribute('aria-colindex')) - 1;
      gridRef.current.editModule.editCell(rowIndex, gridRef.current.getColumnByIndex(colIndex).field);
    }
  };
  return (
    <GridComponent ref={gridRef} dataSource={data} editSettings={{ mode: 'Batch', allowEditing: true }} onClick={onClick}>
      {/* columns */}
      <Inject services={[Edit]} />
    </GridComponent>
  );
}
```

### Edit Events

Handle edit lifecycle events:

```tsx
function GridWithEditEvents() {
  const handleActionBegin = (args) => {
    if (args.requestType === 'save') {
      console.log('Before save:', args.data);
    } else if (args.requestType === 'beginEdit') {
      console.log('Edit started:', args.rowData);
    } else if (args.requestType === 'add') {
      console.log('Add started');
    }
  };

  const handleActionComplete = (args) => {
    if (args.requestType === 'save') {
      console.log('Save completed');
    } else if (args.requestType === 'cancel') {
      console.log('Edit cancelled');
    }
  };

  const handleActionFailure = (args) => {
    console.error('Action failed:', args.error);
  };

  return (
    <GridComponent
      dataSource={data}
      editSettings={{ mode: 'Dialog', allowEditing: true }}
      actionBegin={handleActionBegin}
      actionComplete={handleActionComplete}
      actionFailure={handleActionFailure}
    >
      {/* columns */}
      <Inject services={[Edit]} />
    </GridComponent>
  );
}
```

### Remote Editing with Server Persistence

```tsx
import { DataManager, UrlAdaptor } from '@syncfusion/ej2-data';

function GridWithRemoteEditing() {
  const data = new DataManager({
    url: 'url',
    adaptor: new UrlAdaptor(),
    insertUrl: 'url',
    updateUrl: 'url',
    removeUrl: 'url',
    batchUrl: 'url/batch'
  });

  return (
    <GridComponent
      dataSource={data}
      editSettings={{
        allowEditing: true,
        allowAdding: true,
        allowDeleting: true,
        mode: 'Batch'
      }}
      actionFailure={(args) => {
        console.error('Server error:', args.error);
      }}
    >
      {/* columns */}
      <Inject services={[Edit, Toolbar, Page]} />
    </GridComponent>
  );
}
```

### Edit Row Selection

Customize which rows can be edited:

```tsx
function GridWithConditionalEditing() {
  const handleActionBegin = (args) => {
    if (args.requestType === 'beginEdit') {
      const data = args.rowData;
      
      // Prevent editing of completed orders
      if (data.Status === 'Completed') {
        args.cancel = true;
        alert('Cannot edit completed orders');
      }
    }
  };

  return (
    <GridComponent
      dataSource={data}
      editSettings={{ mode: 'Dialog', allowEditing: true }}
      actionBegin={handleActionBegin}
    >
      {/* columns */}
      <Inject services={[Edit]} />
    </GridComponent>
  );
}
```

### Editor Components

Official pattern for `editTemplate` (enum/foreign-key columns, e.g. `DropDownListComponent`/`ComboBoxComponent` with `id` = field name): copy the row in `actionBegin` (`beginEdit`/`add`: `orderData = {...args.rowData}`), bind `value={orderData.Field}`, and on `save` copy the editor value back (`args.data.Field`). Foreign-key columns need the `ForeignKey` module injected.

Use custom editor components for different data types:

```tsx
const dropdownTemplate = (props) => {
  return (
    <select
      value={props.Status}
      onChange={(e) => props.Status = e.target.value}
    >
      <option value='Pending'>Pending</option>
      <option value='Processing'>Processing</option>
      <option value='Completed'>Completed</option>
      <option value='Cancelled'>Cancelled</option>
    </select>
  );
};

const dateTemplate = (props) => {
  return (
    <input
      type='date'
      value={props.OrderDate?.toISOString().split('T')[0] || ''}
      onChange={(e) => props.OrderDate = new Date(e.target.value)}
    />
  );
};

<GridComponent editSettings={{ mode: 'Dialog', allowEditing: true }}>
  <ColumnsDirective>
    <ColumnDirective
      field='Status'
      headerText='Status'
      editTemplate={dropdownTemplate}
    />
    <ColumnDirective
      field='OrderDate'
      headerText='Order Date'
      editTemplate={dateTemplate}
    />
  </ColumnsDirective>
  <Inject services={[Edit]} />
</GridComponent>
```

### Grid State Persistence with Editing

> 🔒 **Security Warning:** `localStorage` and `sessionStorage` store data **unencrypted** in the browser. **Never store sensitive data** (passwords, tokens, PII, payment info, user secrets, authentication credentials) in persisted Grid state. State persistence is safe for **UI state only** (expand/collapse state, page number, sort order, column visibility, filter selections). For sensitive configuration or user data, use secure server-side session storage instead.

Save and restore grid UI state (edits are not persisted this way; for built-in persistence set `enablePersistence` or use `getPersistData()`). Assumes `useEffect` is imported from React:

```tsx
function GridWithStatePersistence() {
  const gridRef = useRef(null);

  const saveGridState = () => {
    const state = {
      pageSettings: gridRef.current.pageSettings,
      sortSettings: gridRef.current.sortSettings,
      filterSettings: gridRef.current.filterSettings,
      groupSettings: gridRef.current.groupSettings
    };
    localStorage.setItem('gridState', JSON.stringify(state));
  };

  const restoreGridState = () => {
    const state = JSON.parse(localStorage.getItem('gridState'));
    if (state) {
      gridRef.current.pageSettings = state.pageSettings;
      gridRef.current.sortSettings = state.sortSettings;
      gridRef.current.filterSettings = state.filterSettings;
      gridRef.current.groupSettings = state.groupSettings;
    }
  };

  useEffect(() => {
    restoreGridState();
  }, []);

  return (
    <div>
      <button onClick={saveGridState}>Save State</button>
      <GridComponent
        ref={gridRef}
        dataSource={data}
        editSettings={{ allowEditing: true }}
      >
        {/* columns */}
      </GridComponent>
    </div>
  );
}
```

### Handle Edit Events

```tsx
const onActionBegin = (args) => {
  if (args.requestType === 'save') {
    console.log('Saving record:', args.data);
  }
  if (args.requestType === 'delete') {
    console.log('Deleting record:', args.data);
  }
};

const onActionComplete = (args) => {
  if (args.requestType === 'save') {
    console.log('Record saved successfully');
  }
};

<GridComponent
  dataSource={data}
  actionBegin={onActionBegin}
  actionComplete={onActionComplete}
  editSettings={{ mode: 'Dialog', allowEditing: true }}
>
  {/* columns */}
  <Inject services={[Edit]} />
</GridComponent>
```

### Server-Side Editing

```tsx
const editSettings = {
  mode: 'Dialog',
  allowEditing: true
};

const dataManager = new DataManager({
  url: 'url',
  updateUrl: 'url',
  insertUrl: 'url',
  removeUrl: 'url'
});

<GridComponent
  dataSource={dataManager}
  editSettings={editSettings}
>
  {/* columns */}
  <Inject services={[Edit]} />
</GridComponent>
```
