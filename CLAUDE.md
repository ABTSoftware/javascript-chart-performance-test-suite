# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A JavaScript charting library performance benchmark suite that stress-tests and compares 7 charting libraries (SciChart.js, Highcharts, Chart.js, Apache ECharts, Plotly.js, uPlot, ChartGPU) across 13 test scenarios including millions of data points, real-time streaming, 3D charts, and heatmaps.

## Commands

```bash
npm start              # Start Vite dev server at http://localhost:5173
npm test               # Run Playwright tests (headless, auto-starts dev server)
npm run test:headed    # Run Playwright tests with visible browser
npm run test:ui        # Interactive Playwright UI mode
```

There is no build step — libraries are pre-bundled and served directly from `public/`.

## Architecture

### Test Execution Flow

Each charting library has its own directory under `public/` with an HTML harness and a `*_tests.js` file. The shared test infrastructure works as follows:

1. **`public/before.js`** — Defines `G_TEST_GROUPS` (13 test suites with escalating parameters), the `fastRandom()` XorShift32 RNG, and shared configuration (5-second test duration, 240 FPS cap).
2. **`public/<library>/<library>_tests.js`** — Implements the standard test interface for each library.
3. **`public/after.js`** — Runs all tests sequentially, measures FPS/memory/timing, and persists results to IndexedDB (`ChartPerformanceResults` database).
4. **`public/index.html` + `index.js`** — Homepage that displays a results matrix of all libraries × test cases and provides "RUN" buttons.

### Standard Test Interface

Every `*_tests.js` file must export these functions:
- `eLibName()` / `eLibVersion()` — Library identification
- `getSupportedTests()` — Array of supported `G_TEST_GROUP_NAME` values
- Test functions (e.g., `eLinePerformanceTest(seriesNum, pointsNum)`) that return an object with: `createChart()`, `generateData()`, `appendData()`, `updateChart()`, `deleteChart()`

### Playwright Automation

- `tests/global-setup.js` — Discovers test URLs dynamically from the homepage
- `tests/chart-performance.spec.js` — Runs each library's tests sequentially (1 worker), 300s timeout per test, persists IndexedDB state between runs via `storage-state.json`, generates PDF reports
- Tests wait for `.results-table-ready` selector to know when a test page is complete

### Naming Conventions

- Global state variables use `G_` prefix (e.g., `G_TEST_GROUPS`, `G_RESULT`)
- Library test functions use `e` prefix (e.g., `eLinePerformanceTest`, `eLibName`)

## Code Style

Prettier: single quotes, tab width 4, print width 120 (see `.prettierrc.json`).
