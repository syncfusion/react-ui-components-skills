# Smart Labels Reference

This reference covers how Smart Labels place, relocate, and hide data labels on cartesian series in the React Chart.

## Table of Contents

- [How Relocation Works](#how-relocation-works)
- [Placement Rules](#placement-rules)
- [Chart Property](#chart-property)
- [Series Label Path](#series-label-path)
- [labelIntersectAction](#labelintersectaction)
- [smartLabelSettings](#smartlabelsettings)
- [Range Series](#range-series)
- [Stacking, Polar and Accumulation Charts](#stacking-polar-and-accumulation-charts)
- [Interaction and Updates](#interaction-and-updates)

## How Relocation Works

The series type decides which setting relocates its labels.

| Series | Setting that relocates labels | Result |
|--------|-------------------------------|--------|
| `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100` | `labelIntersectAction` set to `RelocateVertically` or `RelocateHorizontally`. `enableSmartLabels` is not required. | Overlapping labels move in the chosen direction. |
| Other cartesian series | `enableSmartLabels` set to `true` on the chart. | The chart searches for a free position around the point, whatever the `labelIntersectAction` value. |

- On the four stacking types, `enableSmartLabels: true` also relocates overlapping labels. They move horizontally unless `labelIntersectAction` is `RelocateVertically`.
- On other series, `RelocateVertically` and `RelocateHorizontally` do not move labels unless `enableSmartLabels` is `true`.
- `enableSmartLabels` requires version 35.2.12 or later. Relocation on the stacking types requires 35.1.37 or later.

## Placement Rules

These rules apply to series other than the four stacking types when `enableSmartLabels` is `true`.

Each label starts at its default position. If that position overlaps another label or a series element, the chart checks other positions in this order: Top, Bottom, Left, Right, Outer, Inner. Each search step uses a larger offset. The chart picks the first free position.

A relocated label gets a connector line to its point when the gap between the label and the point is more than 12 px. A label with no free position is not drawn. This keeps the chart readable rather than showing overlapping text.

## Chart Property

`enableSmartLabels` is a chart-level boolean. It turns on collision avoidance for the data labels of cartesian series.

```tsx
<ChartComponent id="chart" enableSmartLabels={true} />
```

Default: `false`.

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

Do not use `series.dataLabel`. That property does not exist on a series.

## labelIntersectAction

| Value | Effect |
|-------|--------|
| `None` | Overlapping labels are all drawn. |
| `Hide` | Default. A label that overlaps another label is not drawn. |
| `Rotate90` | Overlapping labels are rotated by 90 degrees. |
| `RelocateVertically` | Moves overlapping labels up or down on the stacking column and bar types. |
| `RelocateHorizontally` | Moves overlapping labels left or right on the stacking column and bar types. |

When `enableSmartLabels` is `true`, every other cartesian series uses the [placement rules](#placement-rules) instead of this value.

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

## Stacking, Polar and Accumulation Charts

- `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100`: use `labelIntersectAction` to relocate their labels. See [How Relocation Works](#how-relocation-works).
- `PolarRadar` charts do not relocate labels.

Accumulation charts (pie, doughnut, funnel, pyramid) have their own `enableSmartLabels`, which defaults to `true`. That setting belongs to the accumulation docs, not this reference.

## Interaction and Updates

- Highlight and selection in Point and Cluster modes apply to Smart Labels with shapes.
- `addPoint`, `removePoint`, and `setData` place pending labels again after the redraw.
