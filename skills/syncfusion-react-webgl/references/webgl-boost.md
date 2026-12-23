# WebGL Boost Reference

This reference covers the WebGL Boost module for the React Chart: setup, settings, boostable series, events, and limits.

## Table of Contents

- [Module Injection](#module-injection)
- [Chart Settings](#chart-settings)
- [Series Threshold](#series-threshold)
- [Boostable Series Types](#boostable-series-types)
- [Features That Stay on SVG](#features-that-stay-on-svg)
- [Events](#events)
- [Fallback](#fallback)
- [Level of Detail](#level-of-detail)
- [Wrapper Status](#wrapper-status)

## Module Injection

The source exports `Boost` from `src/chart/boost/boost.ts`, and `src/chart/index.ts` re-exports it. The React wrapper injects modules through `Inject`:

```tsx
import { ChartComponent, LineSeries, Category, Boost, Inject } from '@syncfusion/ej2-react-charts';

<ChartComponent id="chart">
  <Inject services={[LineSeries, Category, Boost]} />
</ChartComponent>
```

Unverified for React: confirm that `Boost` appears in the React package typings before you use it.

## Chart Settings

`boostSettings` is a chart property (`BoostSettings`, `src/chart/boost/boost-settings.ts`).

| Property | Type | Default | Notes |
|----------|------|---------|-------|
| `enable` | boolean | `false` | Must be `true`. The module must also be injected. |
| `seriesThreshold` | number | `50` | When this many boostable series exist, all of them are boosted, whatever their point count. |
| `useGPUTranslation` | boolean | `true` | Converts values to pixels in the vertex shader. Applies to Line and Scatter on linear axes without empty points. |
| `chunkSize` | number | `3000` | Points processed per frame when the hover index is built. Values of 0 or less use 3000. |
| `pixelRatio` | number | `null` | `null` uses `window.devicePixelRatio`. |

Unverified for React: the wrapper prop name. The source name is `boostSettings`.

## Series Threshold

Each series has a `boostThreshold` (default `5000`). A series with more points than the threshold is drawn with WebGL when Boost is enabled. Setting `boostThreshold` to `0` keeps that series on SVG.

Unverified for React: the wrapper prop name `boostThreshold` on `SeriesDirective`.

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

`boostFallback` fires when the chart falls back to SVG for the whole chart.
- Arguments: `reason`, `message`.
- Reasons: `NoWebGL`, `ContextLost`, `GPUMemory`.

Unverified for React: the event prop names on `ChartComponent` (`boostStateChanged`, `boostFallback`). Check the wrapper typings first.

## Fallback

When WebGL is not available, or the GL context is lost, or GPU memory runs out, the chart draws with SVG. The chart stays usable, and `boostFallback` reports the reason.

## Level of Detail

Level of detail applies only when all of these are true:
- The series is Line.
- The data is sorted by x.
- The data has no gaps.
- The series has at least 20000 rows.

## Wrapper Status

As of this release, `boostSettings`, `boostThreshold`, `boostStateChanged`, and `boostFallback` are not in `api.json` in the chart source. The React wrapper does not declare them. Until the wrapper exposes them, treat every React prop and event name in this reference as unverified. Do not describe Boost as working in React until the wrapper support lands.
