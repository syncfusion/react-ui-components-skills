# WebGL Boost Reference

This reference covers the WebGL Boost module for the React Chart: setup, settings, boostable series, events, and limits.

> WebGL Boost requires version 36.1.28 or later of `@syncfusion/ej2-react-charts`.

## Table of Contents

- [Module Injection](#module-injection)
- [Quick Start](#quick-start)
- [Chart Settings](#chart-settings)
- [Series Threshold](#series-threshold)
- [Boostable Series Types](#boostable-series-types)
- [Features That Stay on SVG](#features-that-stay-on-svg)
- [Events](#events)
- [Fallback](#fallback)
- [Level of Detail](#level-of-detail)

## Module Injection

Import `Boost` from the React package and add it to the `Inject` services:

```tsx
import { ChartComponent, LineSeries, DateTime, Boost, Inject } from '@syncfusion/ej2-react-charts';

<ChartComponent id="chart">
  <Inject services={[LineSeries, DateTime, Boost]} />
</ChartComponent>
```

## Quick Start

```tsx
import * as React from 'react';
import {
  ChartComponent, SeriesCollectionDirective, SeriesDirective, Inject,
  LineSeries, DateTime, Legend, Tooltip, Boost
} from '@syncfusion/ej2-react-charts';

export default function LargeLineChart({ data }: { data: { x: Date; y: number }[] }) {
  return (
    <ChartComponent
      id="webgl-chart"
      primaryXAxis={{ valueType: 'DateTime' }}
      boostSettings={{ enable: true, seriesThreshold: 50 }}
    >
      <Inject services={[LineSeries, DateTime, Legend, Tooltip, Boost]} />
      <SeriesCollectionDirective>
        <SeriesDirective
          dataSource={data}
          xName="x"
          yName="y"
          type="Line"
          boostThreshold={5000}
        />
      </SeriesCollectionDirective>
    </ChartComponent>
  );
}
```

## Chart Settings

Set `boostSettings` on `ChartComponent`.

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `enable` | boolean | `false` | Must be `true`. The module must also be injected. |
| `seriesThreshold` | number | `50` | When this many boostable series exist, all of them are boosted, whatever their point count. |
| `useGPUTranslation` | boolean | `true` | Converts values to pixels in the vertex shader. Applies to Line and Scatter on linear axes without empty points. |
| `chunkSize` | number | `3000` | Points processed per frame when the hover index is built. Values of 0 or less use 3000. |
| `pixelRatio` | number | `null` | `null` uses `window.devicePixelRatio`. |

## Series Threshold

Set `boostThreshold` on `SeriesDirective` (default `5000`). A series with at least that many points is drawn with WebGL when Boost is enabled. Setting `boostThreshold` to `0` keeps that series on SVG.

## Boostable Series Types

- Line, StepLine, Spline
- Scatter
- Column, Bar
- Area, StepArea, SplineArea
- RangeColumn, RangeArea, RangeStepArea, SplineRangeArea
- Hilo, HiloOpenClose
- Bubble
- Candle
- Histogram
- Waterfall
- Pareto
- StackingColumn, StackingColumn100, StackingBar, StackingBar100
- StackingArea, StackingArea100, StackingStepArea
- StackingLine, StackingLine100
- MultiColoredLine, MultiColoredArea

## Features That Stay on SVG

These cases are not boosted. The series draws as usual:
- Trendlines and technical indicators
- Stock charts
- `enableCanvas`
- `PolarRadar` charts
- `pointColorMapping`
- Visible marker data labels
- `showNormalDistribution`
- Category, datetime-category, and logarithmic x-axes
- Y-axes that are not Double
- Some drag and error-bar cases

## Events

`boostStateChanged` fires when a series switches between WebGL and SVG.
- Arguments: `series`, `isBoosted`, `reason`.
- Reasons: `Disabled`, `UnsupportedFeature`, `BelowThreshold`, `Threshold`, `SeriesThreshold`, `NoWebGL`, `ContextLost`, `GPUMemory`.

`boostFallback` fires when the whole chart falls back to SVG, or when it draws fewer points to stay within the GPU memory budget.
- Arguments: `reason`, `message`.
- Reasons: `NoWebGL`, `ContextLost`, `GPUMemory`.

Set both events as props on `ChartComponent`.

## Fallback

- `NoWebGL` and `ContextLost`: the chart draws with SVG.
- `GPUMemory`: the data exceeds the GPU memory budget. The chart draws fewer points and stays on WebGL.

The chart stays usable in every case, and `boostFallback` reports the reason.

## Level of Detail

Level of detail applies only when all of these are true:
- The series is Line.
- The data is sorted by x.
- The data has no gaps.
- The series has at least 20000 rows.
