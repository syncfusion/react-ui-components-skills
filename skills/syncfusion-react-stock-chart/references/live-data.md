# Live / Real-Time Stock Chart

The Stock Chart can stream real-time OHLCV data by pushing updates into a series at runtime. Use the series-level `setData()` and `addPoint()` methods (available on every series, including candle, line, and area) to mutate the chart without rebuilding it. This is the recommended pattern for tickers, trading dashboards, simulated streams, WebSocket feeds, or any data source that produces records faster than the user can re-render.

> Reference API: [references/api.md](./api.md)

## Table of Contents

- [Overview](#overview)
- [Core Concepts](#core-concepts)
  - [series.setData()](#seriessetdata)
  - [series.addPoint()](#seriesaddpoint)
- [End-to-End Example: Simulated Live Candlestick](#end-to-end-example-simulated-live-candlestick)
- [Step-by-Step Walkthrough](#step-by-step-walkthrough)
  - [1. Seed the data](#1-seed-the-data)
  - [2. Start the update loop in the `load` event](#2-start-the-update-loop-in-the-load-event)
  - [3. Update the current candle with `setData`](#3-update-the-current-candle-with-setdata)
  - [4. Append a new candle with `addPoint`](#4-append-a-new-candle-with-addpoint)
  - [5. Clean up the interval on unmount](#5-clean-up-the-interval-on-unmount)
- [Pattern Variants](#pattern-variants)
  - [Update Existing Candle Only](#update-existing-candle-only)
  - [Append-Only Stream (Tick → New Candle)](#append-only-stream-tick--new-candle)
  - [Bulk Refresh from a WebSocket](#bulk-refresh-from-a-websocket)
  - [Pause and Resume](#pause-and-resume)
- [Configuration Tips](#configuration-tips)
- [Performance and Pitfalls](#performance-and-pitfalls)
- [Accessing the Series Instance](#accessing-the-series-instance)
- [Data Grouping](#data-grouping)

## Overview

Real-time stock charts typically need two runtime mutations:

| Operation | Method | When to use |
|-----------|--------|-------------|
| **Replace the current (active) data point** | `series.setData(point, animationDuration)` | The latest tick belongs to the same timestamp as the last candle (open/close/high/low/volume refresh). |
| **Append a new data point** | `series.addPoint(point, animationDuration)` | A new minute/bar started and a fresh record must be drawn at the end of the series. |

Both methods are available on the series instance retrieved from the chart. Animations are typically disabled (`duration: 0`) for frequent `setData` calls and enabled briefly (`duration: 100`) for `addPoint` so the user notices new candles.

## Core Concepts

### series.setData()

Replaces the last point of the series with a new point object. Use this when the timestamp is unchanged (intracandle updates, bid/ask refreshes, volume ticks).

```typescript
// signature
series.setData(point: Object, animationDuration?: number): void
```

- `point` — full OHLCV object matching the series' `xName`, `open`, `high`, `low`, `close`, `volume` mappings.
- `animationDuration` — set to `0` for live ticking, or a small value (e.g., `100`) if the chart is updating infrequently.

### series.addPoint()

Appends a new point to the end of the series, redraws the axis range, and triggers a short animation. Use this when a new bar/timestamp begins.

```typescript
// signature
series.addPoint(point: Object, animationDuration?: number): void
```

- `point` — a complete OHLCV object with a **newer** `x` value than the last point.
- `animationDuration` — keep small (50–200 ms) to keep the chart responsive; large values look laggy under heavy tick streams.

## End-to-End Example: Simulated Live Candlestick

The example below mirrors the Syncfusion **"Live Candlestick"** sample: it generates 120 historical one-minute candles, then continuously updates the active candle or appends a new one every 100 ms using a `setInterval` driven by `setData` and `addPoint`.

```typescript
import * as React from "react";
import { useEffect } from "react";
import {
    StockChartComponent, StockChartSeriesCollectionDirective, StockChartSeriesDirective,
    Inject, IStockChartEventArgs,
    DateTime, Export, CandleSeries, LastValueLabel
} from '@syncfusion/ej2-react-charts';

/* ---------------------------------------------
 * Tunables for the simulated stream
 * ------------------------------------------- */
const ONE_MINUTE_MS = 60 * 1000;
const UPDATE_INTERVAL_MS = 100;          // tick frequency
const UPDATES_PER_CANDLE = 10;            // every Nth tick → new candle
const UPDATE_ANIMATION_DURATION = 0;      // setData: no animation
const ADD_ANIMATION_DURATION = 100;       // addPoint: short animation
const PRICE_MOVEMENT_MULTIPLIER = 2;
const INITIAL_CANDLE_COUNT = 120;
const INITIAL_PRICE = 375;

/* ---------------------------------------------
 * Module-level mutable state
 * ------------------------------------------- */
let stockData: object[] = createInitialLocalData();
let updateTimer: number | null = null;
let updateIndex = 0;
let isPageClosing = false;

/* ---------------------------------------------
 * Helpers
 * ------------------------------------------- */
const correctFloat = (v: number) => Number(v.toFixed(4));
const randomBetween = (min: number, max: number) => min + Math.random() * (max - min);

const getCurrentMinute = (): number =>
    Math.floor(Date.now() / ONE_MINUTE_MS) * ONE_MINUTE_MS;

function createHistoricalCandle(timestamp: number, openingPrice: number): object {
    const close = correctFloat(Math.max(1, openingPrice + randomBetween(-1.5, 1.5)));
    return {
        x: new Date(timestamp),
        open: correctFloat(openingPrice),
        high: correctFloat(Math.max(openingPrice, close) + randomBetween(0.05, 0.7)),
        low: correctFloat(Math.max(1, Math.min(openingPrice, close) - randomBetween(0.05, 0.7))),
        close,
        volume: correctFloat(randomBetween(1, 30))
    };
}

function createInitialLocalData(): object[] {
    const currentMinute = getCurrentMinute();
    const start = currentMinute - (INITIAL_CANDLE_COUNT - 1) * ONE_MINUTE_MS;
    let price = INITIAL_PRICE;
    const candles: object[] = [];
    for (let i = 0; i < INITIAL_CANDLE_COUNT; i++) {
        const candle = createHistoricalCandle(start + i * ONE_MINUTE_MS, price);
        candles.push(candle);
        price = (candle as any).close;
    }
    return candles;
}

function createUpdatedCandle(current: any): object {
    const movement = correctFloat((Math.random() - 0.5) * PRICE_MOVEMENT_MULTIPLIER);
    const close = correctFloat(Math.max(1, current.close + movement));
    return {
        x: current.x,
        open: current.open,
        high: correctFloat(Math.max(current.high, close)),
        low: correctFloat(Math.min(current.low, close)),
        close,
        volume: correctFloat(current.volume + randomBetween(0.01, 0.3))
    };
}

function createNewCandle(prev: any): object {
    return {
        x: new Date(prev.x.getTime() + ONE_MINUTE_MS),
        open: prev.close,
        high: prev.close,
        low: prev.close,
        close: prev.close,
        volume: correctFloat(randomBetween(0.1, 1))
    };
}

function getCandleSeries(chart: any): any {
    if (
        chart && chart.series && chart.series.length &&
        typeof chart.series[0].setData === 'function' &&
        typeof chart.series[0].addPoint === 'function'
    ) {
        return chart.series[0];
    }
    return null;
}

function updateCurrentPoint(chart: any, candle: object) {
    const series = getCandleSeries(chart);
    series?.setData(candle, UPDATE_ANIMATION_DURATION);
}

function addNewPoint(chart: any, candle: object) {
    const series = getCandleSeries(chart);
    series?.addPoint(candle, ADD_ANIMATION_DURATION);
}

/* ---------------------------------------------
 * Update loop
 * ------------------------------------------- */
function processDynamicUpdate(chart: any) {
    if (isPageClosing || !stockData.length) return;

    const lastIndex = stockData.length - 1;
    const current = stockData[lastIndex] as any;
    const shouldAddNew = updateIndex > 0 && updateIndex % UPDATES_PER_CANDLE === 0;

    if (shouldAddNew) {
        const newCandle = createNewCandle(current);
        stockData.push(newCandle);
        addNewPoint(chart, newCandle);
    } else {
        const updated = createUpdatedCandle(current);
        stockData[lastIndex] = updated;
        updateCurrentPoint(chart, updated);
    }
    updateIndex++;
}

function startDynamicUpdates(chart: any) {
    if (updateTimer !== null) return;
    updateTimer = window.setInterval(() => processDynamicUpdate(chart), UPDATE_INTERVAL_MS);
}

function stopDynamicUpdates() {
    if (updateTimer !== null) {
        window.clearInterval(updateTimer);
        updateTimer = null;
    }
}

/* ---------------------------------------------
 * React component
 * ------------------------------------------- */
const LiveCandlestickChart = () => {
    // Start the update timer once the chart has rendered.
    const load = (args: IStockChartEventArgs): void => {
        const chart: any = args.stockChart;
        if (chart && chart.series && chart.series[0]) {
            startDynamicUpdates(chart);
        }
    };

    // Cleanup on unmount / page close.
    useEffect(() => {
        isPageClosing = false;
        const handleBeforeUnload = () => {
            isPageClosing = true;
            stopDynamicUpdates();
        };
        window.addEventListener('beforeunload', handleBeforeUnload);
        return () => {
            isPageClosing = true;
            window.removeEventListener('beforeunload', handleBeforeUnload);
            stopDynamicUpdates();
        };
    }, []);

    return (
        <StockChartComponent
            id='stockChart'
            width='100%'
            height='100%'
            title='Real-Time Stock Market Data'
            chartArea={{ border: { width: 0 } }}
            primaryXAxis={{
                valueType: 'DateTime',
                intervalType: 'Auto',
                labelFormat: 'HH:mm',
                lineStyle: { color: 'transparent' },
                majorGridLines: { width: 1, color: '#e5e7eb' },
                crosshairTooltip: { enable: false }
            }}
            primaryYAxis={{
                labelPosition: 'Outside',
                lineStyle: { color: 'transparent' },
                majorTickLines: { color: 'transparent', height: 0 },
                majorGridLines: { width: 0.5, color: '#e5e7eb' },
                crosshairTooltip: { enable: false }
            }}
            crosshair={{ enable: false }}
            tooltip={{ enable: false }}
            load={load}
            seriesType={[]}
            indicatorType={[]}
            trendlineType={[]}
            periods={[
                { text: '15m', interval: 15, intervalType: 'Minutes' },
                { text: '1h', interval: 1, intervalType: 'Hours', selected: true },
                { text: 'All' }
            ]}
            enableCustomRange={false}
        >
            <Inject services={[DateTime, Export, CandleSeries, LastValueLabel]} />
            <StockChartSeriesCollectionDirective>
                <StockChartSeriesDirective
                    dataSource={stockData}
                    type='Candle'
                    xName='x'
                    open='open'
                    high='high'
                    low='low'
                    close='close'
                    volume='volume'
                    name='Local dynamic data'
                    bullFillColor='#90EE90'
                    bearFillColor='#FF7F7F'
                    enableSolidCandles={true}
                    border={{ width: 1 }}
                    animation={{ enable: false }}
                    lastValueLabel={{
                        enable: true,
                        background: '#FF7F7F',
                        dashArray: '3,2',
                        lineWidth: 0.5,
                        font: { color: '#ffffff', size: '11px' }
                    }}
                />
            </StockChartSeriesCollectionDirective>
        </StockChartComponent>
    );
};

export default LiveCandlestickChart;
````

## Step-by-Step Walkthrough

### 1. Seed the data

Generate historical candles once at module load so the chart has something to render before the first tick arrives. The chart receives the data through `dataSource` on `StockChartSeriesDirective`.

```typescript
let stockData: object[] = createInitialLocalData(); // 120 historical one-minute candles
```

### 2. Start the update loop in the `load` event

The `load` event fires before the chart renders. By the time it returns, `chart.series[0]` is available, so you can grab the series instance and start the `setInterval`. **Do not** start timers in `useEffect` — at that point React state may not match the rendered chart, and starting too early can cause the first batch of updates to be lost.

```typescript
const load = (args: IStockChartEventArgs): void => {
    const chart: any = args.stockChart;
    if (chart?.series?.[0]) startDynamicUpdates(chart);
};
```

> **Tip:** Use the `loaded` event instead of `load` if you need the chart to be fully painted (axes, titles, range selector) before kicking off updates.

### 3. Update the current candle with `setData`

When the new tick shares the same timestamp as the last candle, replace the last point in-place. Animation is disabled because the chart updates frequently.

```typescript
function updateCurrentPoint(chart: any, candle: object) {
    const series = getCandleSeries(chart);
    series?.setData(candle, 0); // duration = 0 → no animation
}
```

### 4. Append a new candle with `addPoint`

When the timestamp crosses into a new bar, push a fresh point. A short animation makes the new candle obvious without slowing the chart.

```typescript
function addNewPoint(chart: any, candle: object) {
    const series = getCandleSeries(chart);
    series?.addPoint(candle, 100); // 100 ms animation
}
```

### 5. Clean up the interval on unmount

Real-time charts must always clear their timers when the component unmounts or the page unloads — otherwise they keep running and leak memory.

```typescript
useEffect(() => {
    return () => stopDynamicUpdates();
}, []);
```

## Pattern Variants

### Update Existing Candle Only

Use when the dataset is fixed and only the active candle mutates (e.g., bid updates within the same minute).

```typescript
function tick(chart: any, lastCandle: any, price: number) {
    const updated = {
        ...lastCandle,
        close: price,
        high: Math.max(lastCandle.high, price),
        low: Math.min(lastCandle.low, price),
        volume: lastCandle.volume + 1
    };
    chart.series[0].setData(updated, 0);
}
```

### Append-Only Stream (Tick → New Candle)

Use when each tick represents a new bar (e.g., tick charts, event-driven streams). Always pass a **newer** `x` value than the last point.

```typescript
function append(chart: any, ts: number, price: number) {
    chart.series[0].addPoint({
        x: new Date(ts),
        open: price, high: price, low: price, close: price, volume: 1
    }, 100);
}
```

### Bulk Refresh from a WebSocket

When the server pushes many points at once (snapshots, historical catch-up), use `setData` on a fresh series array rather than calling `addPoint` in a loop. This is dramatically faster for hundreds of records.

```typescript
ws.onmessage = (msg) => {
    const newPoints: object[] = JSON.parse(msg.data);
    chart.series[0].setData(newPoints, 300); // one repaint for the whole batch
};
```

### Pause and Resume

Expose pause/resume controls by guarding the interval start/stop with React state.

```typescript
const [streaming, setStreaming] = React.useState(true);

useEffect(() => {
    if (!chartRef.current) return;
    if (streaming) startDynamicUpdates(chartRef.current);
    else stopDynamicUpdates();
}, [streaming]);
```

## Configuration Tips

- **Disable animations on the series itself** for `setData` calls: `animation={{ enable: false }}`. Add animation only on `addPoint` for new candles.
- **Disable the default tooltip and crosshair** for high-frequency streams to avoid repaints that fight the timer:
  ```typescript
  tooltip={{ enable: false }}
  crosshair={{ enable: false }}
  ```
- **Use a tight `intervalType: 'Auto'` axis** so the labels adapt as new candles push the range.
- **Set `enableCustomRange={false}`** when you do not want the user to drag a custom range into the future.
- **Inject `LastValueLabel`** to display the latest price as a trailing dashed line at the right edge — it moves with every `setData` call automatically.
- **Pass the data through `dataSource`** at construction time. Once initialized, the chart's internal series is the source of truth — do **not** re-assign `dataSource` for live updates.

## Performance and Pitfalls

- **Don't mutate the React state for every tick.** Updating React state on every `setData` call causes the entire component to re-render, which is wasteful and slow. The pattern above mutates module-level `stockData` directly and only calls the imperative `series.setData` / `series.addPoint` API.
- **Coalesce rapid ticks.** If your data source emits faster than 60 fps, batch updates with `requestAnimationFrame` or a small `setTimeout` debounce so the chart has at most one repaint per frame.
- **Avoid recreating the series array.** Always mutate the last record (with `setData`) or push onto the existing array (with `addPoint`). Replacing the entire `dataSource` resets selection, axes, and animations.
- **Beware of timezone-sensitive axes.** The default `DateTime` axis uses the user's local time. When generating timestamps, anchor them to `Date.now()` rounded to the minute to keep candles aligned with the wall clock.
- **Cap the visible range.** For very long streams, the chart can slow down. Pair the stream with the period selector (`periods`) so users can zoom out to historical data and zoom into the latest ticks.
- **Don't forget cleanup.** Always clear the `setInterval` and remove event listeners in the React effect cleanup function (or in `window.beforeunload`).

## Accessing the Series Instance

There are three common ways to reach the series instance. Pick whichever fits the component lifecycle.

**1. From the `load` event (recommended for live data):**

```typescript
const load = (args: IStockChartEventArgs) => {
    const chart: any = args.stockChart; // full chart instance
    const series = chart.series[0];      // imperative series
};
```

**2. From the `loaded` event (after the chart is fully painted):**

```typescript
const loaded = (args: IStockChartEventArgs) => {
    const chart: any = args.stockChart;
    chart.series[0].addPoint(/* … */);
};
```

**3. From a `ref` (best when external code triggers updates):**

```typescript
const chartRef = React.useRef<StockChartComponent>(null);

const pushTick = () => {
    const series = (chartRef.current as any)?.series?.[0];
    series?.addPoint(/* … */);
};

<StockChartComponent ref={chartRef} {...props} />
```

All three approaches yield the same series instance — the methods `setData` and `addPoint` are defined on every chart series type (candle, line, area, hilo, etc.).

## Data Grouping

Data grouping combines dense time-series points (for example one-minute data) into larger time intervals such as 5 minutes, 30 minutes, or 1 hour so the chart stays readable and responsive. Inject the `DataGrouping` module into `StockChartComponent` and set `dataGrouping` on the series.

| Property | Description |
|---|---|
| `enabled` | Turns grouping on or off. When off, every raw point is drawn and the other grouping properties have no effect. |
| `forced` | Groups even when all visible points already fit in the plot area. By default, grouping happens only when points would crowd the chart. |
| `groupAll` | Groups the complete series first, then crops to the visible range. By default, the chart crops first and then groups, so groups can change as the visible range changes. |
| `groupPixelWidth` | Target width, in pixels, of each grouped point. Smaller values give shorter time units; larger values give fewer, wider groups. |
| `approximation` | How values in a group combine into one point: `Average`, `Open`, `Close`, `High`, `Low`, or `Sum`. |
| `units` | Time intervals available for grouping, such as `[{ intervalType: 'Minutes', intervals: [30] }]`. The chart picks a unit that fits the `groupPixelWidth` target. |
| `anchor` | Where each grouped point sits inside its interval: `Start`, `Middle`, or `End`. |
| `firstAnchor` | Anchor for the first grouped point only: `Start`, `Middle`, `End`, or `FirstPoint` (aligns with the first raw point). `null` inherits `anchor`. |
| `lastAnchor` | Anchor for the last grouped point only: `Start`, `Middle`, `End`, or `LastPoint` (aligns with the last raw point). `null` inherits `anchor`. |

```tsx
import { StockChartComponent, Inject, DateTime, LineSeries, DataGrouping } from '@syncfusion/ej2-react-charts';

const series = [{
    dataSource: oneMinuteData, // [{ x: Date, close: number }]
    xName: 'x',
    yName: 'close',
    type: 'Line',
    dataGrouping: {
        enabled: true,
        groupPixelWidth: 80,
        approximation: 'Average',
        units: [{ intervalType: 'Minutes', intervals: [30] }],
        anchor: 'Start'
    }
}];

<StockChartComponent
    primaryXAxis={{ valueType: 'DateTime' }}
    series={series}
    enableSelector={false}
    enablePeriodSelector={false}>
    <Inject services={[DateTime, LineSeries, DataGrouping]} />
</StockChartComponent>
```

> Without `DataGrouping` in `Inject`, `dataGrouping` has no effect. When settings come from React state, build the `series` array from that state (as in a `useMemo`) so changes re-render the chart.
