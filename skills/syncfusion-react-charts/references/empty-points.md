# Empty Points

## Table of Contents
- [Overview](#overview)
- [Property Reference](#property-reference)
- [mode: Empty Y Values](#mode-empty-y-values)
- [xValueMode: Empty X Values](#xvaluemode-empty-x-values)
- [How mode and xValueMode Interact](#how-mode-and-xvaluemode-interact)
- [Category Axis Only](#category-axis-only)
- [mode Drop Removes Categories](#mode-drop-removes-categories)
- [Complete Sample](#complete-sample)
- [Expected Output](#expected-output)
- [Runtime Update](#runtime-update)
- [Removing the Settings](#removing-the-settings)
- [Common Mistakes](#common-mistakes)
- [API Links](#api-links)

## Overview

An empty point is a data point whose y value or x value is `null`, `undefined` or `NaN` (y only). Configure empty points on each series with the `emptyPointSettings` prop of `SeriesDirective`. The prop type is `EmptyPointSettingsModel` from `@syncfusion/ej2-react-charts`.

`emptyPointSettings` exists on the series only. It is not an axis property and not a chart property. Technical indicators do not have it.

No extra module is required. You still inject the series module (for example `ColumnSeries`) and `Category` for a category axis.

## Property Reference

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `mode` | `EmptyPointMode` | `'Gap'` | `'Gap'`, `'Zero'`, `'Drop'`, `'Average'`. Applies to points whose **y** is null, undefined or NaN. |
| `xValueMode` | `EmptyXValueMode` | `'Gap'` | `'Gap'`, `'Drop'`, `'Show'`. Applies to points whose **x** is null or undefined. Category axis only. |
| `xValueText` | `string` | `''` | Axis label for null-x points. Used only when `xValueMode` is `'Show'`. |
| `fill` | `string` | `''` | Fill color of empty points. |
| `border` | `BorderModel` | `{ color: '', width: 0 }` | Border of empty points. |

## mode: Empty Y Values

| Value | Behaviour |
|-------|-----------|
| `'Gap'` (default) | The point is not drawn. The series breaks at that point. |
| `'Zero'` | The point is drawn with y = 0. |
| `'Drop'` | The point is hidden and not joined to its neighbours. On a Category or DateTimeCategory axis the category can be removed. See [mode Drop Removes Categories](#mode-drop-removes-categories). |
| `'Average'` | The point is drawn with the average of the previous and next y values. |

## xValueMode: Empty X Values

These values apply only when `primaryXAxis.valueType` is `'Category'`.

| Value | Behaviour |
|-------|-----------|
| `'Gap'` (default) | All null-x points share one blank category slot. The series breaks there. The points are not drawn. This matches earlier versions. |
| `'Drop'` | Null-x points are removed. No category slot is added. |
| `'Show'` | Null-x points are drawn with their y value in one category labelled `xValueText`. All null-x points of the axis share this category. |

Details for `'Show'`:
- An empty `xValueText` gives a blank axis label.
- The tooltip shows `xValueText` as the x value. A shared tooltip lists every null-x point in that category.
- The point aria-label and `${point.x}` in `accessibility.accessibilityDescriptionFormat` use `xValueText`. If `xValueText` is empty, they show `null` or `undefined`.

## How mode and xValueMode Interact

- With `xValueMode: 'Gap'` or `'Drop'`, `mode` does not apply to null-x points.
- With `xValueMode: 'Show'`, a null-x point whose y is also empty follows `mode`.
- With `xValueMode: 'Show'` and `mode: 'Drop'`, the `xValueText` category is kept.

## Category Axis Only

- On `Double`, `DateTime`, `DateTimeCategory` and `Logarithmic` axes, `xValueMode` and `xValueText` are ignored. A null-x point is skipped and the line stays continuous.
- `xValueMode` does not apply to Polar, Radar, 3D charts, AccumulationChart or StockChart.

## mode Drop Removes Categories

On a Category or DateTimeCategory axis, `mode: 'Drop'` works like this:
- The empty-y point is hidden and not joined to its neighbours.
- A category is removed from the axis only when every visible series with `mode: 'Drop'` on that axis is empty there. One valid value keeps the category.
- The remaining categories close up. No blank slot is left.
- For side-by-side Column, Bar, RangeColumn, StackingColumn and StackingBar series, the remaining columns in that category close the gap and are centred on it. A series with `'Gap'`, `'Zero'` or `'Average'` keeps its slot.
- Category removal does not happen when the axis has `isIndexed: true`, in Polar or Radar series, or in StockChart.
- Switching back to `mode: 'Gap'` and calling `dataBind()` restores the categories.

## Complete Sample

```tsx
import * as React from 'react';
import {
  ChartComponent,
  SeriesCollectionDirective,
  SeriesDirective,
  Inject,
  ColumnSeries,
  Category,
  Tooltip,
  EmptyPointSettingsModel
} from '@syncfusion/ej2-react-charts';

export default function EmptyPointsChart() {
  const data = [
    { month: 'Jan', sales: 35 },
    { month: null, sales: 28 },
    { month: 'Mar', sales: 34 },
    { month: 'Apr', sales: null },
    { month: 'May', sales: 40 }
  ];

  const emptyPointSettings: EmptyPointSettingsModel = {
    mode: 'Drop',
    xValueMode: 'Show',
    xValueText: 'Unknown',
    fill: '#e0e0e0',
    border: { color: '#9e9e9e', width: 1 }
  };

  return (
    <ChartComponent
      id='empty-points-chart'
      primaryXAxis={{ valueType: 'Category' }}
      tooltip={{ enable: true }}
      title='Monthly Sales'
    >
      <Inject services={[ColumnSeries, Category, Tooltip]} />
      <SeriesCollectionDirective>
        <SeriesDirective
          dataSource={data}
          xName='month'
          yName='sales'
          type='Column'
          name='Sales'
          emptyPointSettings={emptyPointSettings}
        />
      </SeriesCollectionDirective>
    </ChartComponent>
  );
}
```

## Expected Output

Column series on a Category axis with the sample data above:

| mode | xValueMode | xValueText | Axis labels | Columns |
|------|------------|------------|-------------|---------|
| Gap | Gap | – | Jan, (blank), Mar, Apr, May | Jan, Mar, May |
| Gap | Show | 'Unknown' | Jan, Unknown, Mar, Apr, May | Jan, Unknown(28), Mar, May |
| Gap | Drop | – | Jan, Mar, Apr, May | Jan, Mar, May |
| Drop | Show | 'Unknown' | Jan, Unknown, Mar, May | Jan, Unknown(28), Mar, May |

## Runtime Update

Change the settings through the chart instance and call `dataBind()`. The categories are rebuilt.

```tsx
import * as React from 'react';
import { useRef } from 'react';
import {
  ChartComponent,
  SeriesCollectionDirective,
  SeriesDirective,
  Inject,
  ColumnSeries,
  Category,
  Tooltip
} from '@syncfusion/ej2-react-charts';

export default function RuntimeEmptyPoints() {
  const chartRef = useRef<ChartComponent>(null);
  const data = [
    { month: 'Jan', sales: 35 },
    { month: null, sales: 28 },
    { month: 'Mar', sales: 34 },
    { month: 'Apr', sales: null },
    { month: 'May', sales: 40 }
  ];

  const dropNullX = () => {
    const chart = chartRef.current;
    if (chart) {
      chart.series[0].emptyPointSettings.xValueMode = 'Drop';
      chart.dataBind();
    }
  };

  return (
    <div>
      <button onClick={dropNullX}>Drop null-x points</button>
      <ChartComponent id='runtime-empty-chart' ref={chartRef} primaryXAxis={{ valueType: 'Category' }} tooltip={{ enable: true }}>
        <Inject services={[ColumnSeries, Category, Tooltip]} />
        <SeriesCollectionDirective>
          <SeriesDirective
            dataSource={data}
            xName='month'
            yName='sales'
            type='Column'
            emptyPointSettings={{ xValueMode: 'Show', xValueText: 'Unknown' }}
          />
        </SeriesCollectionDirective>
      </ChartComponent>
    </div>
  );
}
```

`addPoint` and `removePoint` work with null-x points, for example `chart.series[0].addPoint({ month: null, sales: 30 })`.

## Removing the Settings

Remove the `emptyPointSettings` prop, or set the values back to the defaults:

```tsx
emptyPointSettings={{ mode: 'Gap', xValueMode: 'Gap', xValueText: '' }}
```

At runtime, set `mode = 'Gap'` and `xValueMode = 'Gap'` and call `dataBind()`. Dropped categories come back.

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| `xValueMode` on `primaryXAxis` or directly on `SeriesDirective` | Put it inside `emptyPointSettings`. |
| `xValueMode` on a Double or DateTime axis | Use `primaryXAxis={{ valueType: 'Category' }}`. Other axes ignore it. |
| `xValueText` without `xValueMode: 'Show'` | Set `xValueMode: 'Show'`. Otherwise `xValueText` is not used. |
| `Category` module not injected | Add `Category` to `<Inject services={[...]} />`. |
| Expecting `mode: 'Drop'` to remove a category while another Drop series has a value there | A category is removed only when every visible Drop series is empty there. |
| Expecting `xValueMode` in AccumulationChart | Not supported. It is a Cartesian Category axis feature. |

## API Links

- https://ej2.syncfusion.com/react/documentation/api/chart/emptyPointSettingsModel/ (lists `mode`, `fill`, `border`; `xValueMode` and `xValueText` are not listed yet)
- https://ej2.syncfusion.com/react/documentation/api/chart/emptyPointMode/
- https://ej2.syncfusion.com/react/documentation/api/chart/seriesModel/#emptypointsettings
- https://ej2.syncfusion.com/react/documentation/api/chart/axisModel/#valuetype
