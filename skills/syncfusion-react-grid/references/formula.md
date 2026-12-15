# Formula Cells in React Grid

## Table of Contents
- [Overview](#overview)
- [Enable Formula](#enable-formula)
- [Formula Settings](#formula-settings)
- [Formula Syntax](#formula-syntax)
- [Operators, Functions and Errors](#operators-functions-and-errors)
- [Custom Functions](#custom-functions)
- [Formula Editor](#formula-editor)

## Overview

Formula cells give spreadsheet-style calculations inside grid cells. Values recalculate when the cells they depend on change.

## Enable Formula

1. Set `allowFormula` on each formula column.
2. Put the formula text in the data source for that column.
3. Inject the **`Formula`** module.

```tsx
import { ColumnDirective, ColumnsDirective, GridComponent, Inject, Formula } from '@syncfusion/ej2-react-grids';

const productData = [
  {
    Id: 1, Product: 'Chai', Price: 45.25, Quantity: 4,
    GrossAmount: '=REF(COLUMN("Price"),ROW(1))*REF(COLUMN("Quantity"),ROW(1))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(1))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(1))+REF(COLUMN("TaxAmount"),ROW(1))'
  },
  {
    Id: 2, Product: 'Chang', Price: 22.75, Quantity: 6,
    GrossAmount: '=REF(COLUMN("Price"),ROW(2))*REF(COLUMN("Quantity"),ROW(2))',
    TaxAmount: '=REF(COLUMN("GrossAmount"),ROW(2))*0.7',
    TotalAmount: '=REF(COLUMN("GrossAmount"),ROW(2))+REF(COLUMN("TaxAmount"),ROW(2))'
  }
];

<GridComponent dataSource={productData}>
  <ColumnsDirective>
    <ColumnDirective field='Id' isPrimaryKey={true} width='80' />
    <ColumnDirective field='Product' width='120' />
    <ColumnDirective field='Price' format='C2' width='100' />
    <ColumnDirective field='Quantity' width='100' />
    <ColumnDirective field='GrossAmount' allowFormula={true} width='130' />
    <ColumnDirective field='TaxAmount' allowFormula={true} width='130' />
    <ColumnDirective field='TotalAmount' allowFormula={true} width='130' />
  </ColumnsDirective>
  <Inject services={[Formula]} />
</GridComponent>
```

## Formula Settings

`formulaSettings` options:

| Option | Description |
|---|---|
| `allowBuiltInFunctions` | Default `true`. Enables built-in functions (`SUM`, `AVERAGE`, `MIN`, `MAX`, `IF`, `CONCAT`, `TODAY`, ...). `false` allows only operators, references and registered custom functions |
| `calculationMode` | `Automatic` (default) recalculates dependents as soon as a referenced value changes. `Manual` requires calling `refreshFormulas()` after updating data |
| `customFunctions` | Registers custom functions (see below) |

## Formula Syntax

Formulas are text starting with `=`; they can contain references, functions, operators and constants (numbers, `"text"`, `TRUE`/`FALSE`). Use parentheses to control order.

**Cell references** combine a column label and row number (`A1`, `C3`, `AA10`). `$` makes a reference absolute:
- `=$A$1` locks column and row; `=A$1` locks the row; `=$A1` locks the column.

**Ranges** use `top-left:bottom-right`:

```
=B2+C2
=C2*D2
=IF(C2>100, "High", "Low")
=SUM(B2:B10)
=AVERAGE(C2:C10)
=MAX(D2:D25)
```

## Operators, Functions and Errors

**Operators:** `+ - * / ^ = <> < > <= >= %` (`50%` = `0.5`; `/` by zero gives `#DIV/0!`). Exponentiation and text concatenation are also available via `POWER` and `CONCAT`.

| Category | Functions |
|---|---|
| Aggregate / statistical | `SUM`, `AVERAGE`, `COUNT`, `COUNTA`, `COUNTBLANK`, `COUNTIF`, `SUMIF`, `MEDIAN`, `MIN`, `MAX`, `PRODUCT` |
| Math | `ABS`, `ROUND`, `MOD`, `POWER`, `SQRT`, `RAND` (aliases `RANDOM`, `RAN`) |
| Logical | `IF` |
| Text | `CONCAT` (alias `CONCATENATE`) |
| Date | `TODAY`, `NOW` |
| Reference | `REF(COLUMN("Field"),ROW(n))` (used in the data-source examples above) |

The typings' JSDoc also mention `AND`, `OR`, `NOT` and `LEN`, but they are not in the evaluator's function switch, so verify before relying on them.

| Error | Meaning |
|---|---|
| `#REF!` | Invalid or broken reference |
| `#VALUE!` | Incompatible data type |
| `#DIV/0!` | Division by zero |
| `#CIRCREF!` | Formula refers back to its own cell |
| `#PARSE!` | Expression can't be parsed |
| `#NAME?` | Unknown function name |
| `#ERROR!` | Unspecified evaluation error |

## Custom Functions

Register through `formulaSettings.customFunctions`. The key is the function name used in formulas. Each value is either a function or `{ func }`; it receives `{ values, args, context }` (`values` = arguments with ranges expanded) and returns the result.

```tsx
const formulaSettings = {
  customFunctions: {
    CUSTOMSUM: {
      func: ({ values }: { values: (number | string)[] }) =>
        values.reduce((total: number, v) => total + Number(v || 0), 0)
    }
  }
};

<GridComponent dataSource={productData} formulaSettings={formulaSettings}>
  {/* ... */}
  <Inject services={[Formula]} />
</GridComponent>
// In data: '=CUSTOMSUM(B2:B10)'
```

Add or remove functions at runtime:

```tsx
const discountedTotal = ({ values }: { values: any[] }) => {
  const [price, quantity, discount] = values;
  return Number(price || 0) * Number(quantity || 0) * (1 - Number(discount || 0));
};

gridRef.current.addFormula('DISCOUNTEDTOTAL', discountedTotal);
gridRef.current.removeFormula('DISCOUNTEDTOTAL');
```

In `Manual` calculation mode call `gridRef.current.refreshFormulas()` after changing data. `getCellFormula(pk, field)`, `setCellFormula(pk, field, formula)` and `getFormulaValue(pk, field)` also exist on the grid interface (primary key value + field); verify they are public before use.

## Formula Editor

Editing a formula cell opens the default formula editor, which shows the expression in column-letter/row-number notation (for example `=D1*E1`). Referenced cells and ranges are highlighted while editing, and selecting another cell inserts or updates a reference.

To enable it: inject `Edit`, set `editSettings.allowEditing` to `true`, and set `allowFormula` on the columns.

To make a formula column read-only (it still calculates), set `allowEditing={false}` on that column.

## Common Pitfalls

- Missing `Formula` module: formula text is shown as a plain string.
- The data source must contain the formula text for each `allowFormula` column.
- Function names are matched to the `customFunctions` key exactly; a mismatch returns `#NAME?`.
