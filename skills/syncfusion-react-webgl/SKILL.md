---
name: syncfusion-react-webgl
description: "Enable WebGL Boost rendering for large datasets in the Syncfusion React Chart. Use this when a chart is slow with many points, when the user asks about WebGL, boostSettings, boostThreshold, Boost.Inject, GPU rendering, boostStateChanged, boostFallback, or level of detail for Line series. Covers the opt-in module, thresholds, supported series types, fallback to SVG, and the React wrapper status."
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
  category: "Charts"
---

# Syncfusion React Chart: WebGL Boost

WebGL Boost draws large series on the GPU through a WebGL canvas. The chart keeps its SVG layer for axes, labels, and interaction. Boost is opt-in. You inject the module, enable it in settings, and the chart decides per series whether to use it.

## When to Use This Skill

Use this skill when you need to:
- Render series with tens of thousands of points without long redraws
- Turn on the Boost module and its chart settings
- Set per-series and chart-level thresholds
- Listen for state changes or fallback to SVG
- Check which series types and features Boost supports

For general chart setup, use the `syncfusion-react-charts` skill.

## Wrapper Status: Pending

The Boost properties and events are not yet in `api.json` in the chart source. The React wrapper in this repository does not declare `boostSettings`, `boostStateChanged`, or `boostFallback`. The module class (`Boost`) and its settings class (`BoostSettings`) exist in the chart source, and `src/chart/index.ts` exports them.

Until the React wrapper exposes these names, the snippets in this skill are not verified for React. Do not rely on them in a React app. Check the wrapper typings before you use them.

## API Summary

| Name | Level | Type | Default | Purpose |
|------|-------|------|---------|---------|
| `Boost` | Module | class | - | Module to inject with the chart |
| `boostSettings.enable` | Chart | boolean | `false` | Must be `true` to use WebGL |
| `boostSettings.seriesThreshold` | Chart | number | `50` | Boost all boostable series when this many exist |
| `boostSettings.useGPUTranslation` | Chart | boolean | `true` | GPU coordinate conversion for Line and Scatter |
| `boostSettings.chunkSize` | Chart | number | `3000` | Points per frame when building the hover index. 0 or less uses 3000 |
| `boostSettings.pixelRatio` | Chart | number | `null` | `null` uses `window.devicePixelRatio` |
| `boostThreshold` | Series | number | `5000` | Point count for this series. `0` disables Boost for the series |
| `boostStateChanged` | Event | args: series, isBoosted, reason | - | Fires when a series changes between Boost and SVG |
| `boostFallback` | Event | args: reason, message | - | Fires when Boost falls back to SVG |

## Quick Start

The following snippet shows the intended shape. It is not verified against the React wrapper. Confirm each name in the wrapper typings first.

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
      // UNVERIFIED for React: boostSettings may not be in the wrapper yet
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

## Notes and Pitfalls

- Pending wrapper support: `boostSettings`, `boostThreshold`, `boostStateChanged`, and `boostFallback` are not confirmed for React. Confirm against the wrapper before you ship.
- Injection: `Boost` must be injected with the chart. Without it, `boostSettings.enable` does nothing. The React wrapper injects modules with `<Inject services={[...]} />`, as in the charts skill. Confirm that `Boost` is exported from `@syncfusion/ej2-react-charts`.
- `enable` must be `true`. The default is `false`.
- Series below `boostThreshold` stay on SVG. Set `boostThreshold` to `0` to keep one series on SVG.
- Trendlines, indicators, stock charts, `enableCanvas`, `PolarRadar`, `pointColorMapping`, visible marker data labels, `showNormalDistribution`, category, datetime-category, and logarithmic x-axes, and non-Double y-axes stay on SVG.
- Hover, tooltip, crosshair, selection, highlight, legend selection, and point drag work on boosted series.
- Export and print include the WebGL snapshot.
- If WebGL is missing or the context is lost, the chart falls back to SVG and stays usable.
- Level of detail applies only to Line series that are sorted by x, have no gaps, and have at least 20000 rows.

## Reference

For the full list of boostable series, reasons for state and fallback events, and the level of detail rules, read [references/webgl-boost.md](references/webgl-boost.md).
