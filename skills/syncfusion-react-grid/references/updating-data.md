# Updating Data Programmatically in React Grid

## Table of Contents
- [Overview](#overview)
- [Cell Value Update](#cell-value-update)
- [Row Data Update](#row-data-update)
- [Data Transition (Add, Update, Delete)](#data-transition-add-update-delete)
- [High-Frequency Updates](#high-frequency-updates)

## Overview

The Grid can add, edit and delete data from code, without user interaction. Most methods have a synchronous form and an `Async` form that returns a `Promise` resolving after the update completes, including any remote data request.

Use the `Async` form when a following action must wait for the update to finish.

> ⚠️ Set `isPrimaryKey={true}` on the key column. `setCellValue`, `setRowData` and their async forms locate the row by primary key. `deleteRecord` needs `editSettings.allowDeleting`.

For push-based streams (WebSocket, SignalR) see [real-time-updates.md](real-time-updates.md). To flash updated cells see [highlight-changes.md](highlight-changes.md).

## Cell Value Update

| Method | Behavior |
|---|---|
| `setCellValue(key, field, value)` | Applies the change synchronously |
| `setCellValueAsync(key, field, value, delay)` | Returns a `Promise<void>` that resolves after the value is set and the optional `delay` (ms); pass `0` for no wait |
| `updateCell(rowIndex, field, value)` | Updates a cell by row index, without entering edit state |

```tsx
const gridRef = useRef<GridComponent>(null);

// Synchronous: one cell
gridRef.current?.setCellValue(8193042, 'Progress', 80);

// Asynchronous: several cells, wait for all
await Promise.all([
  gridRef.current?.setCellValueAsync(8193042, 'Progress', 80, 0),
  gridRef.current?.setCellValueAsync(8193043, 'Progress', 55, 0)
]);
```

## Row Data Update

| Method | Behavior |
|---|---|
| `setRowData(key, data)` | Applies the change synchronously |
| `setRowDataAsync(key, rowData?, delay?)` | Returns a `Promise<void>` resolved after the update and optional `delay` (ms) |
| `updateRow(index, data)` | Updates a row by row index, without entering edit state |

```tsx
gridRef.current?.setRowData('ITEM-1002', { Cost: 120 });

await gridRef.current?.setRowDataAsync('ITEM-1001', { Cost: 99 });
```

## Data Transition (Add, Update, Delete)

| Method | Purpose |
|---|---|
| `addRecord(data?, index?)` | Adds `data` at `index`; with no data, opens a blank form |
| `startEdit()` | Enables edit mode for the selected row |
| `deleteRecord(fieldname?, data?)` | Removes the record; with no arguments removes the selected row. `fieldname` is the primary key field name |
| `addRecordAsync(data?, index?)` | Async form of `addRecord` |
| `updateRowAsync(index, data)` | Updates a row by index asynchronously |
| `deleteRecordAsync(fieldname?, data?)` | Async form of `deleteRecord` |

```tsx
// Sync add, then async add and async update of row index 1
gridRef.current?.addRecord({ OrderID: 20001, CustomerID: 'ALFKI' });

await gridRef.current?.addRecordAsync({ OrderID: 20002, CustomerID: 'ANATR' });
await gridRef.current?.updateRowAsync(1, { OrderID: 10249, CustomerID: 'TOMSP' });
```

These methods need the `Edit` module (`<Inject services={[Edit]} />`).

## High-Frequency Updates

For rapid streams, update only the cells that changed (`setCellValue`) rather than replacing `dataSource`, and keep `isPrimaryKey` set on the key column.
