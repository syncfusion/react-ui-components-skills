# How-To Recipes for React Grid

## Table of Contents
- [Empty Record Template](#empty-record-template)
- [Enable or Disable the Grid](#enable-or-disable-the-grid)
- [Resize the Grid by Its Container](#resize-the-grid-by-its-container)
- [Prevent Grid Refresh on React State Change](#prevent-grid-refresh-on-react-state-change)
- [Prevent Re-Rendering with Hooks](#prevent-re-rendering-with-hooks)
- [Custom Helper Inside a Column Template](#custom-helper-inside-a-column-template)

## Empty Record Template

Replace the default "No records to display" message with custom content. `emptyRecordTemplate` accepts an HTML element or a function that returns one.

```tsx
const emptyTemplate = () => (
  <div style={{ textAlign: 'center', padding: 24 }}>
    <img src='/empty.svg' alt='' width={64} />
    <p>No orders match your search.</p>
  </div>
);

<GridComponent dataSource={[]} emptyRecordTemplate={emptyTemplate}>
  {/* columns */}
</GridComponent>
```

## Enable or Disable the Grid

Toggle a CSS class on the grid.

```css
.is-disabled {
  pointer-events: none;
  opacity: 0.5;
}
```

```tsx
<GridComponent dataSource={data} cssClass={disabled ? 'is-disabled' : ''}>
  {/* columns */}
</GridComponent>
```

> CSS blocks UI interaction only. Programmatic calls (for example `updateRow()`) still work. To disable specific actions (editing, sorting, filtering) use the column-level `allow*` properties; see [columns.md](columns.md).

## Resize the Grid by Its Container

Give the grid `height='100%'` and change the width/height of its parent element. Column resizing additionally needs `allowResizing={true}` and the `Resize` module (the example below only keeps the injection for that purpose).

```tsx
const onResize = () => {
  const parent = document.getElementById('parent') as HTMLElement;
  parent.style.width = widthValue + 'px';
  parent.style.height = heightValue + 'px';
};

<div id='parent'>
  <GridComponent dataSource={data} height='100%' allowResizing={true}>
    {/* columns */}
    <Inject services={[Resize]} />
  </GridComponent>
</div>
```

## Prevent Grid Refresh on React State Change

In a **class component**, a state change re-renders the grid and discards its state. Override `shouldComponentUpdate` and use a flag.

```tsx
class App extends React.Component {
  gridRefresh = false;
  shouldComponentUpdate() {
    return !this.gridRefresh;
  }
  rowSelected = () => {
    this.gridRefresh = true;               // skip the next render
    this.setState({ selectedRecord: this.gridInstance.getSelectedRecords() });
  };
  actionBegin = (args: any) => {
    if (args.requestType === 'paging') {
      this.gridRefresh = false;            // allow render again
      this.setState({ currentPage: args.currentPage });
    }
  };
  // render(): <GridComponent rowSelected={this.rowSelected} actionBegin={this.actionBegin} ... />
}
```

## Prevent Re-Rendering with Hooks

In function components, wrap handlers in `useCallback` and bind derived data in `useEffect` so updates only occur when the selected record changes (master–detail example):

```tsx
const [rowIdx, setRowIdx] = useState<number | null>(null);
const [record, setRecord] = useState<any>(null);

const rowSelecting = (args: any) => setRowIdx(args.rowIndex);
const rowSelected = useCallback((args: any) => setRecord(args.data), [rowIdx]);

useEffect(() => {
  if (record && detailGrid) {
    detailGrid.dataSource = data.filter((r: any) => r.CustomerName === record.ContactName).slice(0, 5);
  }
}, [detailGrid, record]);
```

Use `selectedRowIndex` on the master grid to preselect a row so the detail grid is filled on first render. `useMemo` and `useCallback` help avoid further re-renders.

## Custom Helper Inside a Column Template

Call helper functions from a column `template` to build dynamic cell content, such as a star rating:

```tsx
const isRatingGreater = (rating: number, index: number) => rating > index;

const ratingTemplate = (props: any) => (
  <div className='rating'>
    {[0, 1, 2, 3, 4].map(i => (
      <span key={i} className={'star' + (isRatingGreater(props.Rating, i) ? ' checked' : '')} />
    ))}
  </div>
);

<ColumnDirective field='Rating' headerText='Customer Rating' template={ratingTemplate} />
```

```css
.e-grid .rating .star:before { content: '★'; }
.e-grid .rating .star { font-size: 132%; color: lightgrey; }
.e-grid .rating .star.checked { color: #ffa600; }
```

For Jest and React Testing Library setup see [testing-grids.md](testing-grids.md).
