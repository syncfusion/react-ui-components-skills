# Smart Labels Reference

This reference covers how Smart Labels place, relocate, and hide data labels on cartesian series in the React Chart.

## Table of Contents

- [How Smart Labels Work](#how-smart-labels-work)
- [Chart Property](#chart-property)
- [Series Label Path](#series-label-path)
- [labelIntersectAction](#labelintersectaction)
- [smartLabelSettings](#smartlabelsettings)
- [Range Series](#range-series)
- [Supported and Unsupported Charts](#supported-and-unsupported-charts)
- [Interaction and Updates](#interaction-and-updates)
- [Path Conflict Note](#path-conflict-note)

## How Smart Labels Work

Each label starts at its default position. If that position overlaps another label or a series element, the chart checks other positions in this order: Top, Bottom, Left, Right, Outer, Inner. Each search step uses a larger offset. The chart picks the first free position.

A relocated label gets a connector line to its point when the gap between the label and the point is more than 12 px. A label with no free position is not drawn. This keeps the chart readable rather than showing overlapping text.

## Chart Property

`enableSmartLabels` is a chart-level boolean. It turns the collision logic on for the data labels of all cartesian series.

```tsx
<ChartComponent id="chart" enableSmartLabels={true} />
```

Default: `false`. The source default is `false`. Do not rely on the `api.json` entry, which lists `true`.

## Series Label Path

Smart Label settings live on the data label settings object for a series. In the React wrapper, that object is reached through the series marker:

```tsx
<SeriesDirective
  dataSource={data}
  xName="x"
  yName="y"
  type="Column"
  marker={{
    visible: true,
    dataLabel: {
      visible: true,
      labelIntersectAction: 'Hide',
      smartLabelSettings: { pointerShape: 'None' }
    }
  }}
/>
```

Source check (ej2-chart-components, `src/chart/series/chart-series.ts`):
- `MarkerSettings` (lines 377 to 499) declares `dataLabel: DataLabelSettingsModel` at line 492.
- `Series` (line 2297) declares `marker: MarkerSettingsModel` at line 2505.
- `DataLabelSettings` (line 194) declares `labelIntersectAction` at line 359 and `smartLabelSettings` at line 368.

So the verified path is `series.marker.dataLabel`. The `series.dataLabel` path does not exist in the source.

## labelIntersectAction

| Value | Effect |
|-------|--------|
| `None` | Labels are not changed. Overlaps stay. Default. |
| `Hide` | An overlapping label is hidden. |
| `Trim` | An overlapping label is shortened. |
| `RelocateVertically` | The label moves up or down to a free position. |
| `RelocateHorizontally` | The label moves left or right to a free position. |

`RelocateVertically` and `RelocateHorizontally` are the two values that use the Smart Label search and the connector line.

## smartLabelSettings

Set these on `dataLabel.smartLabelSettings`.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `background` | string or null | `null` | Fill colour of the label shape. A label with a background or border is drawn as a shape with 4 px padding. |
| `border` | object | width `1` | `color` and `width` of the label shape border. |
| `connectorLineStyle` | object | - | `color`, `width`, `dashArray`. Set `color: 'transparent'` or `width: 0` to hide the line. |
| `pointerShape` | string | `'Arrow'` | `'Arrow'` or `'None'`. |
| `offset` | number | `0.5` | Range 0 to 1. Documented for `RelocateVertically`. |
| `seriesOverlapAction` | string | `'None'` | `'Hide'` hides a label that overlaps any series element. The label's own point column or bar is excluded. |

Example with a shaped label and a hidden connector:

```tsx
dataLabel: {
  visible: true,
  labelIntersectAction: 'RelocateVertically',
  smartLabelSettings: {
    background: '#ffffff',
    border: { color: '#999', width: 1 },
    connectorLineStyle: { color: 'transparent', width: 0 },
    pointerShape: 'None',
    offset: 0.5,
    seriesOverlapAction: 'Hide'
  }
}
```

## Range Series

For `RangeArea`, `SplineRangeArea`, `RangeStepArea`, and `RangeColumn`:
- The upper label goes above the range.
- The lower label goes below the range.
- On an inverted axis the sides swap.

## Supported and Unsupported Charts

Supported: cartesian series, including Line, Column, Bar, Area, Spline, Scatter, and the range types above.

Not supported:
- `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100`. These keep the regular stacking path.
- `PolarRadar` charts.

Accumulation charts (pie, doughnut, funnel, pyramid) have their own `enableSmartLabels`, which defaults to `true`. That setting belongs to the accumulation docs, not this reference.

## Interaction and Updates

- Highlight and selection in Point and Cluster modes apply to Smart Labels with shapes.
- `addPoint`, `removePoint`, and `setData` place pending labels again after the redraw.

## Path Conflict Note

The existing `syncfusion-react-charts` skill shows data label settings under `marker.dataLabel` for series labels. This reference uses the same path, `series.marker.dataLabel`, which the source supports. The existing skill was not changed.

Do not use `series.dataLabel`. That property does not exist on the series class in the source. The `dataLabel` declaration at chart-series.ts line 492 belongs to `MarkerSettings`.
