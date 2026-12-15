# Testing Syncfusion React Grids

## Table of Contents
- [Overview](#overview)
- [Unit Testing](#unit-testing)
- [Integration Testing](#integration-testing)
- [Snapshot Testing](#snapshot-testing)
- [Best Practices](#best-practices)

---

## Overview

Test grids to ensure:
- Correct data rendering
- Feature operations (sort, filter, edit)
- Event handling
- User interactions
- Integration with backend

This guide uses **Jest** and **React Testing Library**.

---

## Unit Testing

Test individual grid features in isolation.

```tsx
import { render, screen, waitFor, fireEvent } from '@testing-library/react';
import '@testing-library/jest-dom';
import { GridComponent, ColumnsDirective, ColumnDirective, Inject, Page, Sort, Filter, Edit, Toolbar } from '@syncfusion/ej2-react-grids';

// The examples below render <GridComponent .../> for brevity. In a real test, add
// <ColumnsDirective>/<ColumnDirective> children and <Inject services={[...]} /> for each feature
// used (Page, Sort, Filter, Edit, Toolbar); without the module the feature does nothing.
// Header cells are located by text, e.g. screen.getByText('Order ID'), since they carry
// no data-field attribute (they have data-mappinguid and a generated uid).
// The filter bar input is `.e-filtertext`; the sort indicator is `.e-sortfilterdiv` with
// `.e-icon-ascending` / `.e-icon-descending`; the inline edit row is `.e-editedrow`.

describe('Grid Component - Unit Tests', () => {
  
  // Mock data
  const mockData = [
    { OrderID: 10248, CustomerID: 'VINET', Freight: 32.38 },
    { OrderID: 10249, CustomerID: 'TOMSP', Freight: 11.61 },
    { OrderID: 10250, CustomerID: 'HANAR', Freight: 65.83 },
  ];

  test('renders grid container', () => {
    const { container } = render(<GridComponent dataSource={mockData} />);
    expect(container.querySelector('.e-grid')).toBeInTheDocument();
  });

  test('displays correct number of rows', async () => {
    const { container } = render(<GridComponent dataSource={mockData} allowPaging={false} />);
    
    await waitFor(() => {
      const rows = container.querySelectorAll('.e-row');
      expect(rows).toHaveLength(mockData.length);
    });
  });

  test('renders all columns', () => {
    const { container } = render(<GridComponent dataSource={mockData} />);
    
    const headers = container.querySelectorAll('.e-headercell');
    expect(headers.length).toBeGreaterThan(0);
  });

  test('displays column headers correctly', () => {
    const { container } = render(<GridComponent dataSource={mockData} />);
    
    const headerText = container.querySelector('.e-headercell')?.textContent;
    expect(headerText).toBeTruthy();
  });

  test('displays data in cells', () => {
    const { container } = render(<GridComponent dataSource={mockData} />);
    
    const cells = container.querySelectorAll('.e-rowcell');
    const firstCellText = cells[0]?.textContent;
    expect(firstCellText).toBe(mockData[0].OrderID.toString());
  });

  test('paging works correctly', async () => {
    const largeData = Array.from({ length: 50 }, (_, i) => ({
      OrderID: 10248 + i,
      CustomerID: `CUST${i}`,
      Freight: Math.random() * 100
    }));

    const { container } = render(
      <GridComponent
        dataSource={largeData}
        allowPaging={true}
        pageSettings={{ pageSize: 10 }}
      />
    );

    await waitFor(() => {
      const rows = container.querySelectorAll('.e-row');
      expect(rows.length).toBeLessThanOrEqual(10);
    });
  });

  test('sorting toggles correctly', async () => {
    const { container } = render(
      <GridComponent dataSource={mockData} allowSorting={true} />
    );

    const orderIdHeader = screen.getByText('Order ID'); // header text from the column definition

    fireEvent.click(orderIdHeader);

    await waitFor(() => {
      expect(container.querySelector('.e-icon-ascending')).toBeInTheDocument();
    });

    fireEvent.click(orderIdHeader);

    await waitFor(() => {
      expect(container.querySelector('.e-icon-descending')).toBeInTheDocument();
    });
  });

  test('filtering works correctly', async () => {
    const { container } = render(
      <GridComponent dataSource={mockData} allowFiltering={true} />
    );

    // filterSettings type 'FilterBar' (default) renders .e-filtertext inputs; Enter applies the filter
    const filterInput = container.querySelector('.e-filtertext');
    fireEvent.change(filterInput, { target: { value: 'VINET' } });
    fireEvent.keyUp(filterInput, { key: 'Enter', keyCode: 13 });

    await waitFor(() => {
      const rows = container.querySelectorAll('.e-row');
      expect(rows.length).toBeLessThan(mockData.length);
    });
  });

  test('row selection works', async () => {
    const { container } = render(
      <GridComponent dataSource={mockData} allowSelection={true} />
    );

    const firstRow = container.querySelector('.e-row');
    fireEvent.click(firstRow);

    await waitFor(() => {
      expect(firstRow).toHaveClass('e-selectionbackground');
    });
  });

  test('edit mode activates', async () => {
    const { container } = render(
      <GridComponent
        dataSource={mockData}
        editSettings={{ mode: 'Normal', allowEditing: true }}
      />
    );

    const firstRow = container.querySelector('.e-row');
    fireEvent.doubleClick(firstRow);

    await waitFor(() => {
      expect(container.querySelector('.e-editedrow')).toBeInTheDocument();
    });
  });

  test('save button saves data', async () => {
    const mockSave = jest.fn();
    const { container } = render(
      <GridComponent
        dataSource={mockData}
        editSettings={{ mode: 'Normal', allowEditing: true }}
        actionComplete={mockSave}
      />
    );

    // Start edit
    const firstRow = container.querySelector('.e-row');
    fireEvent.doubleClick(firstRow);

    // Save with the toolbar 'Update' item (toolbar={['Update']} + Toolbar module) or the Enter key
    const input = container.querySelector('.e-editedrow input');
    fireEvent.keyDown(input, { key: 'Enter', keyCode: 13 });

    await waitFor(() => {
      expect(mockSave).toHaveBeenCalled();
    });
  });

  test('delete record removes row', async () => {
    const { container } = render(
      <GridComponent
        dataSource={mockData}
        editSettings={{ allowDeleting: true, showDeleteConfirmDialog: false }}
        toolbar={['Delete']}
      />
    );

    const initialRows = container.querySelectorAll('.e-row').length;

    fireEvent.click(container.querySelector('.e-row')); // select a row first
    fireEvent.click(screen.getByText('Delete')); // toolbar item

    await waitFor(() => {
      const finalRows = container.querySelectorAll('.e-row').length;
      expect(finalRows).toBeLessThan(initialRows);
    });
  });

});
```

---

## Integration Testing

Test multiple features working together.

```tsx
describe('Grid Component - Integration Tests', () => {

  const largeDataset = Array.from({ length: 100 }, (_, i) => ({
    OrderID: 10248 + i,
    CustomerID: `CUST${i % 10}`,
    Freight: Math.random() * 1000,
    Status: i % 2 === 0 ? 'Completed' : 'Pending'
  }));

  test('pagination, sorting, and filtering work together', async () => {
    const { container } = render(
      <GridComponent
        dataSource={largeDataset}
        allowPaging={true}
        pageSettings={{ pageSize: 10 }}
        allowSorting={true}
        allowFiltering={true}
      />
    );

    // Apply filter
    const filterInput = container.querySelector('.e-filtertext');
    fireEvent.change(filterInput, { target: { value: 'CUST0' } });
    fireEvent.keyUp(filterInput, { key: 'Enter', keyCode: 13 });

    // Sort by Freight
    const freightHeader = screen.getByText('Freight');
    fireEvent.click(freightHeader);

    // Navigate to page 2
    const nextPageBtn = container.querySelector('.e-nextpage');
    fireEvent.click(nextPageBtn);

    await waitFor(() => {
      const rows = container.querySelectorAll('.e-row');
      expect(rows.length).toBeGreaterThan(0);
    });
  });

  test('edit and save with validation', async () => {
    const onSave = jest.fn();
    const { container } = render(
      <GridComponent
        dataSource={largeDataset}
        editSettings={{
          mode: 'Dialog',
          allowEditing: true
        }}
        toolbar={['Edit']}
        actionComplete={onSave}
      />
    );

    // Select a row, then click the toolbar Edit item (toolbar={['Edit']})
    fireEvent.click(container.querySelector('.e-row'));
    fireEvent.click(screen.getByText('Edit'));

    // Wait for dialog
    await waitFor(() => {
      const dialog = container.querySelector('.e-dialog');
      expect(dialog).toBeInTheDocument();
    });

    // Modify data
    const input = container.querySelector('.e-dialog input');
    fireEvent.change(input, { target: { value: 'UpdatedValue' } });

    // Save
    const saveBtn = container.querySelector('.e-dialog .e-primary');
    fireEvent.click(saveBtn);

    await waitFor(() => {
      expect(onSave).toHaveBeenCalledWith(
        expect.objectContaining({
          requestType: expect.stringMatching(/save|update/)
        })
      );
    });
  });

  test('complex filter with sort and edit', async () => {
    const { container } = render(
      <GridComponent
        dataSource={largeDataset}
        allowFiltering={true}
        allowSorting={true}
        editSettings={{ allowEditing: true }}
      />
    );

    // Filter for 'Completed' status
    const filterInput = container.querySelector('.e-filtertext');
    fireEvent.change(filterInput, { target: { value: 'Completed' } });
    fireEvent.keyUp(filterInput, { key: 'Enter', keyCode: 13 });

    // Sort by Freight descending
    const header = screen.getByText('Freight');
    fireEvent.click(header);
    fireEvent.click(header); // Second click for descending

    // Edit first row
    const firstRow = container.querySelector('.e-row');
    fireEvent.doubleClick(firstRow);

    await waitFor(() => {
      const input = firstRow.querySelector('input');
      expect(input).toBeInTheDocument();
    });
  });

});
```

---

## Snapshot Testing

Test that grid structure doesn't change unexpectedly.

```tsx
test('grid renders with expected snapshot', () => {
  const { container } = render(<GridComponent dataSource={mockData} />);
  expect(container.firstChild).toMatchSnapshot();
});
```

---

## Best Practices

1. **Mock data**: Use consistent seed data for tests
   ```tsx
   const mockData = [ /* fixed data */ ];
   ```

2. **Test behaviors, not implementation**: Don't test internal class names
   ```tsx
   // ✅ GOOD
   expect(rows).toHaveLength(3);
   
   // ❌ BAD
   expect(container.querySelector('.e-row')).toBeDefined();
   ```

3. **Use `waitFor` for async operations**
   ```tsx
   await waitFor(() => {
     expect(element).toBeInTheDocument();
   });
   ```

4. **Test user interactions**, not APIs
   ```tsx
   // ✅ GOOD
   fireEvent.click(sortButton);
   expect(firstRow.textContent).toBe('Sorted value');
   
   // ❌ BAD (testing internal method)
   gridRef.current.sortColumn('Freight', 'Ascending');
   ```

5. **Test edge cases**
   ```tsx
   test('handles empty data', () => { /* ... */ });
   test('handles error response', () => { /* ... */ });
   test('handles very large dataset', () => { /* ... */ });
   ```

6. **Group related tests**
   ```tsx
   describe('Editing Feature', () => {
     test('edit starts on double-click', () => {});
     test('save persists changes', () => {});
     test('cancel discards changes', () => {});
   });
   ```

---
