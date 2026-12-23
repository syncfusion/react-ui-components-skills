# Axis Break in React Charts

Axis breaks collapse an unused or large empty range on an axis into a small visual gap. Use them when a few values are much larger than the rest, so smaller values stay readable on the same chart.

## Table of Contents

- [Properties](#properties)
- [Basic Configuration](#basic-configuration)
- [Break Line Types](#break-line-types)
- [Appearance Customization](#appearance-customization)
- [Repeating Axis Breaks](#repeating-axis-breaks)
- [DateTime Axis](#datetime-axis)
- [Best Practices](#best-practices)
- [Common Issues](#common-issues)

## Properties

Configure breaks through the `breaks` array on an `AxisModel` passed to `primaryXAxis` or `primaryYAxis`. No extra service needs to be injected.

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | boolean | `false` | Enables the break. When `false`, the range stays on the axis. |
| `start` | number / Date / string | `null` | Start of the hidden range. On a DateTime axis it accepts a `Date`, an ISO string, or a timestamp. |
| `end` | number / Date / string | `null` | End of the hidden range. Must be greater than `start`. |
| `gap` | number | `10` | Width in pixels of the gap between the two axis segments. `0` joins the segments with only the marker lines. |
| `lineType` | `'Wave'` \| `'ZigZag'` \| `'Straight'` \| `'Curve'` \| `'None'` | `'Wave'` | Shape of the two marker lines at the edges of the gap. |
| `amplitude` | number | `4` | Height in pixels of a wave or zigzag. Ignored for `Straight`, `Curve`, and `None`. |
| `frequency` | number | `null` | Number of waves or zigzag peaks across the plot area. When `null`, one cycle per 20 px is used. |
| `fill` | string | `null` | Fill color of the gap. `null` or transparent removes the gap: the series is clipped and the chart background covers labels and markers. When set, the fill is drawn above the series at `opacity`. |
| `opacity` | number | `0.9` | Opacity of the gap fill. Applies only when `fill` is set. |
| `border` | `{ color, width }` | `{ color: null, width: 1 }` | Stroke of the marker lines. A `null` color uses the theme's axis line color. |
| `isRepeat` | boolean | `false` | Repeats the break at a fixed interval. |
| `repeatEvery` | number | `null` | Interval between repeats in axis units. On a DateTime axis the value is in milliseconds. |
| `repeatUntil` | number | `null` | Last value at which a repeat may start. When `null`, the break repeats up to the axis maximum. |

## Basic Configuration

Set `enable`, `start`, `end`, and `gap` on a break.

```tsx
import * as React from "react";
import * as ReactDOM from "react-dom";
import { AxisModel, ChartComponent, SeriesCollectionDirective, SeriesDirective, Inject, ColumnSeries, Category, Legend, Tooltip } from '@syncfusion/ej2-react-charts';

function App() {
  const data: Object[] = [
    { month: 'Jan', sales: 20 },
    { month: 'Feb', sales: 35 },
    { month: 'Mar', sales: 90 },
    { month: 'Apr', sales: 110 },
    { month: 'May', sales: 130 },
    { month: 'Jun', sales: 145 }
  ];
  const primaryxAxis: AxisModel = { valueType: 'Category', title: 'Month' };
  const primaryyAxis: AxisModel = {
    title: 'Sales',
    minimum: 0,
    maximum: 150,
    interval: 20,
    breaks: [
      { enable: true, start: 40, end: 80, gap: 12 }
    ]
  };

  return <ChartComponent id='charts'
    primaryXAxis={primaryxAxis}
    primaryYAxis={primaryyAxis}
    title='Axis Break'
    legendSettings={{ visible: false }}
    tooltip={{ enable: true }}>
    <Inject services={[ColumnSeries, Category, Legend, Tooltip]} />
    <SeriesCollectionDirective>
      <SeriesDirective dataSource={data} xName='month' yName='sales' name='Sales' type='Column' fill='#4F46E5'>
      </SeriesDirective>
    </SeriesCollectionDirective>
  </ChartComponent>
};
export default App;
ReactDOM.render(<App />, document.getElementById("charts"));
```

For JavaScript (`.jsx`) files, drop the `AxisModel` type; the `breaks` configuration is identical. The remaining examples show only the `primaryyAxis` object.

## Break Line Types

Use `lineType`, `amplitude`, and `frequency` to shape the marker lines.

```tsx
const primaryyAxis: AxisModel = {
  title: 'Sales',
  minimum: 0,
  maximum: 150,
  interval: 20,
  breaks: [
    {
      enable: true,
      start: 40,
      end: 80,
      gap: 12,
      lineType: 'ZigZag',   // 'Wave' | 'ZigZag' | 'Straight' | 'Curve' | 'None'
      amplitude: 6,
      frequency: 10
    }
  ]
};
```

## Appearance Customization

Use `fill`, `opacity`, and `border` to style the gap and its marker lines.

```tsx
const primaryyAxis: AxisModel = {
  title: 'Sales',
  minimum: 0,
  maximum: 150,
  interval: 20,
  breaks: [
    {
      enable: true,
      start: 40,
      end: 80,
      gap: 12,
      lineType: 'Wave',
      fill: '#FCE7F3',
      opacity: 0.9,
      border: { color: '#FF4081', width: 2 }
    }
  ]
};
```

## Repeating Axis Breaks

Use `isRepeat`, `repeatEvery`, and `repeatUntil` to repeat a break at a fixed interval. The example hides 30–40, 70–80, 110–120, and so on up to `repeatUntil`.

```tsx
const primaryyAxis: AxisModel = {
  title: 'Sales',
  minimum: 0,
  maximum: 150,
  interval: 20,
  breaks: [
    {
      enable: true,
      start: 30,
      end: 40,
      gap: 8,
      isRepeat: true,
      repeatEvery: 40,
      repeatUntil: 120
    }
  ]
};
```

## DateTime Axis

On a `DateTime` axis, `start` and `end` accept a `Date`, an ISO string, or a timestamp. `repeatEvery` is in milliseconds.

```tsx
const primaryxAxis: AxisModel = {
  valueType: 'DateTime',
  breaks: [
    { enable: true, start: new Date(2024, 0, 10), end: new Date(2024, 0, 20), gap: 10 }
  ]
};
```

## Best Practices

- Always set `enable: true`; the default is `false`.
- Keep `end` greater than `start`, and keep the range inside the axis `minimum` and `maximum`.
- Set `fill` when readers should still see the content behind the gap; leave it `null` to cut the range out cleanly.
- Pass `border.color` explicitly when the theme's axis line color has low contrast with the `fill`.
- Break only ranges that hold no data points, so no values are hidden.

## Common Issues

| Symptom | Cause | Fix |
|---|---|---|
| No break appears | `enable` is `false`, or `start`/`end` is `null` | Set `enable: true` with `start` and `end`. |
| Break is ignored | `end` is not greater than `start` | Correct the values. |
| Marker lines are flat | `lineType` is `Straight` or `None`, or `amplitude` is `0` | Use `Wave` or `ZigZag` with an `amplitude` above `0`. |
| Repeats do not appear | `isRepeat` is `false` or `repeatEvery` is `null` | Set both; `repeatEvery` is in milliseconds on DateTime axes. |

## See Also

- [Axes and Customization](axes-and-customization.md)
