# Find and Highlight in React Grid

## Table of Contents
- [Overview](#overview)
- [Enable Find and Highlight](#enable-find-and-highlight)
- [Find Settings](#find-settings)
- [Programmatic Find](#programmatic-find)
- [Find vs Search](#find-vs-search)

## Overview

Find locates text matches in grid data **without filtering or removing records**. It highlights matching cells, shows a match count, and lets users move between matches.

## Enable Find and Highlight

Add the `Find` item to the grid `toolbar`, then inject the `Find` module (together with `Toolbar`). The toolbar shows "Previous" and "Next" buttons to navigate matches.

```tsx
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Toolbar, Find } from '@syncfusion/ej2-react-grids';

<GridComponent dataSource={data} toolbar={['Find']} height={350}>
  <ColumnsDirective>
    <ColumnDirective field='OrderID' headerText='Order ID' width='120' />
    <ColumnDirective field='CustomerID' headerText='Customer' width='140' />
  </ColumnsDirective>
  <Inject services={[Toolbar, Find]} />
</GridComponent>
```

## Find Settings

| `findSettings` property | Description |
|---|---|
| `key` | Current Find text. An empty string clears the Find state |
| `currentPageOnly` | Restrict find to records on the current page (default `false`; otherwise all client-enumerable filtered records are searched and navigation may change the page) |
| `caseSensitive` | Whether character casing is considered (default `false`; matching is accent-sensitive) |

Events: `findChange` (query, active match or count changed; informational) and `findNavigate` (after Next/Previous/`goToMatch` changes the active match).

```tsx
<GridComponent dataSource={data} toolbar={['Find']} allowPaging={true}
  findSettings={{ caseSensitive: true, currentPageOnly: true }}>
  <Inject services={[Toolbar, Find, Page]} /> {/* import Page too */}
</GridComponent>
```

## Programmatic Find

| Method | Description |
|---|---|
| `find(query)` | Finds and highlights every occurrence. Empty string clears Find |
| `findNext()` | Next match, wrapping last → first |
| `findPrevious()` | Previous match, wrapping first → last |
| `goToMatch(matchNumber)` | Activates the match at a 1-based position; invalid values leave the active match unchanged |
| `clearActiveMatch()` | Clears only the active-match marker; other matches stay highlighted |
| `clearFind()` | Clears the query, highlights, match count and active match. Doesn't change Search, filter, sort or selection |
| `getTotalMatches()` | Number of occurrences found in the client-enumerable result set |
| `getActiveMatch()` | The active match (`matchNumber`, `totalMatches`, `rowIndex`, `field`, ...), or `null` when none is active |

```tsx
gridRef.current.find('Germany');
gridRef.current.findNext();
gridRef.current.goToMatch(3);
gridRef.current.clearFind();
```

## Find vs Search

| | Find | Search |
|---|---|---|
| Effect on rows | Keeps all visible records, highlights matches | Filters records to those matching |
| Navigation | Next / Previous / `goToMatch` | None |
| Toolbar item | `Find` | `Search` |

The two operate independently.
