---
name: syncfusion-react-smart-labels
description: "Configure Smart Labels in the Syncfusion React Chart to avoid overlapping data labels on cartesian series. Use this when data labels collide, when the user asks about enableSmartLabels, smartLabelSettings, labelIntersectAction, RelocateVertically, RelocateHorizontally, connector lines, label backgrounds, or hiding labels that overlap other series. Covers the React wrapper syntax and the marker.dataLabel path."
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Charts"
---

# Syncfusion React Chart: Smart Labels

Smart Labels move or hide data labels that would overlap. The chart keeps each label in its default position when that position is free. When it is not free, the chart searches other positions and draws a connector line to the point when the label moves far enough.

## When to Use This Skill

Use this skill when you need to:
- Stop data labels from overlapping on dense line, column, bar, area, or range charts
- Turn on `enableSmartLabels` on a React Chart
- Choose how overlapping labels are handled with `labelIntersectAction`
- Style relocated labels: background, border, connector line, pointer shape, and offset
- Hide labels that overlap another series with `seriesOverlapAction`
- Check which chart types Smart Labels do not support

For the general chart setup, use the `syncfusion-react-charts` skill. For basic data label formatting, see its appearance reference.

## API Summary

| Name | Level | Type | Default | Purpose |
|------|-------|------|---------|---------|
| `enableSmartLabels` | Chart | boolean | `false` | Turns on collision avoidance for cartesian series labels |
| `marker.dataLabel` | Series | DataLabelSettings | - | Data label settings for the series (see note below) |
| `labelIntersectAction` | Data label | string | `'None'` | `'None'`, `'Hide'`, `'Trim'`, `'RelocateVertically'`, `'RelocateHorizontally'` |
| `smartLabelSettings.background` | Data label | string or null | `null` | Fill of the label shape |
| `smartLabelSettings.border` | Data label | object | width `1` | Border colour and width of the label shape |
| `smartLabelSettings.connectorLineStyle` | Data label | object | - | `color`, `width`, `dashArray` of the connector line |
| `smartLabelSettings.pointerShape` | Data label | string | `'Arrow'` | `'Arrow'` or `'None'` |
| `smartLabelSettings.offset` | Data label | number | `0.5` | 0 to 1. Used by `RelocateVertically` |
| `smartLabelSettings.seriesOverlapAction` | Data label | string | `'None'` | `'None'` or `'Hide'` |

Note: the source declares `labelIntersectAction` and `smartLabelSettings` on `DataLabelSettings`. The React path for a series label is `series.marker.dataLabel` (see the note in the reference file). Do not use `series.dataLabel`; the property does not exist on the series class.

## Quick Start

```tsx
import * as React from 'react';
import {
  ChartComponent, SeriesCollectionDirective, SeriesDirective, Inject,
  LineSeries, Category, Legend, Tooltip, DataLabel
} from '@syncfusion/ej2-react-charts';

const data = [
  { x: 'Jan', y: 30, z: 28 },
  { x: 'Feb', y: 31, z: 29 },
  { x: 'Mar', y: 30, z: 30 },
  { x: 'Apr', y: 32, z: 31 }
];

export default function SmartLabelsChart() {
  return (
    <ChartComponent
      id="smart-labels-chart"
      enableSmartLabels={true}
      primaryXAxis={{ valueType: 'Category' }}
      primaryYAxis={{ minimum: 25, maximum: 35 }}
      tooltip={{ enable: true }}
    >
      <Inject services={[LineSeries, Category, Legend, Tooltip, DataLabel]} />
      <SeriesCollectionDirective>
        <SeriesDirective
          dataSource={data}
          xName="x"
          yName="y"
          type="Line"
          marker={{
            visible: true,
            dataLabel: {
              visible: true,
              labelIntersectAction: 'RelocateVertically',
              smartLabelSettings: {
                pointerShape: 'Arrow',
                connectorLineStyle: { color: '#888', width: 1 }
              }
            }
          }}
        />
        <SeriesDirective
          dataSource={data}
          xName="x"
          yName="z"
          type="Line"
          marker={{
            visible: true,
            dataLabel: {
              visible: true,
              labelIntersectAction: 'RelocateVertically'
            }
          }}
        />
      </SeriesCollectionDirective>
    </ChartComponent>
  );
}
```

## Notes and Pitfalls

- Set `labelIntersectAction` on each series that should react. A series with `'None'` keeps its labels in place.
- `enableSmartLabels` is a chart property. Turning it on without `labelIntersectAction` changes nothing for labels that stay at `'None'`.
- Smart Labels do not apply to `StackingColumn`, `StackingColumn100`, `StackingBar`, `StackingBar100`, or `PolarRadar` charts. Stacked series keep the regular stacking path.
- Pie, doughnut, funnel, and pyramid charts have their own `enableSmartLabels`, which defaults to `true`. This skill does not cover them.
- The `api.json` entry for `enableSmartLabels` lists the default as `true`. The source default is `false`. Set it explicitly.
- Labels with no free position are not drawn.
- `addPoint`, `removePoint`, and `setData` place pending labels again after the redraw.

## Reference

For the full property list, placement rules, range series behaviour, and the path conflict note, read [references/smart-labels.md](references/smart-labels.md).
