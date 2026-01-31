# Architecture Decision Record - Motion Chart Visualizer

**Date**: 2026-01-29
**Status**: Approved
**Architect**: Solution Architect
**Context**: Design architecture for Gapminder-style motion chart visualizer

---

## Summary

This ADR documents all architectural decisions for the Motion Chart Visualizer MVP.

---

## ADR-001: Single HTML File Architecture

**Context**: Need simple deployment without build tools or server infrastructure.

**Decision**: Deliver as single `index.html` file with embedded CSS and JavaScript.

**Alternatives Considered**:
1. Multi-file SPA with build step (Vite/Webpack)
2. Separate HTML/CSS/JS files
3. Framework-based (React/Vue)

**Consequences**:
- ✅ Simplest deployment: Just open file in browser
- ✅ No build step, no dependencies, no npm
- ✅ Easy to share (email, download, USB)
- ⚠️ Harder to unit test modules independently
- ⚠️ Code organization via comments and module pattern
- ⚠️ Manual dependency management (CDN links)

**Implementation**:
```html
<!DOCTYPE html>
<html>
<head>
    <script src="CDN..."></script>
    <style>/* Embedded CSS */</style>
</head>
<body>
    <!-- UI -->
    <script>
        // Module 1
        // Module 2
        // Module 3
    </script>
</body>
</html>
```

---

## ADR-002: D3.js v7 for Visualization

**Context**: Need library for animated bubble chart (Gapminder-style) with smooth 60fps transitions.

**Decision**: Use D3.js v7 as the visualization library.

**Alternatives Considered**:

| Library | Pros | Cons | Verdict |
|---------|------|------|---------|
| **D3.js** | Full control, excellent transitions, Gapminder heritage | Steeper learning curve | ✅ **Selected** |
| **Chart.js** | Simple API, easy to learn | Limited animation capabilities | ❌ Too limited |
| **Plotly.js** | Built-in bubble charts, good animations | 3MB bundle size, heavy | ❌ Too heavy |
| **Recharts** | React-friendly, declarative | Requires React, less flexible | ❌ Adds framework |

**Rationale**:
1. D3.js was used for original Gapminder visualizations (Hans Rosling)
2. Best-in-class `.transition()` API for smooth interpolation
3. Full control over bubble positioning, sizing, coloring
4. Excellent scale/axis support (`d3.scaleLinear`, `d3.scaleSqrt`, etc.)
5. Future-proof for post-MVP features (zoom, tooltips, interactions)

**Consequences**:
- ✅ Smooth 60fps animations with object constancy
- ✅ Full customization of visual appearance
- ✅ Rich ecosystem and documentation
- ⚠️ Requires D3 learning (data join pattern, transitions)
- ⚠️ More code to write than Chart.js

**Technical Details**:
- **Version**: D3.js v7 (latest stable)
- **CDN**: `https://d3js.org/d3.v7.min.js`
- **Bundle Size**: ~250KB minified
- **Key APIs**: `d3.select`, `d3.transition`, `d3.scaleLinear`, `d3.scaleSequential`

---

## ADR-003: PapaParse for CSV Parsing

**Context**: Need robust CSV parsing with header detection and type conversion.

**Decision**: Use PapaParse library for CSV parsing.

**Alternatives Considered**:
1. Custom regex-based parser
2. CSV.js library
3. Browser-native CSV parsing (not standardized)

**Rationale**:
1. Handles edge cases: quotes, commas in values, line breaks
2. Auto-detects headers
3. Type conversion (string → number)
4. Small bundle size (12KB minified)
5. Well-maintained, widely used

**Consequences**:
- ✅ Robust parsing without custom code
- ✅ Saves development time
- ✅ Handles malformed CSVs gracefully
- ⚠️ External dependency (via CDN)

**Technical Details**:
- **Version**: PapaParse v5
- **CDN**: `https://cdn.jsdelivr.net/npm/papaparse@5`
- **Bundle Size**: 12KB minified

---

## ADR-004: Data Structure Design

**Context**: Need efficient data structure for animation (O(1) time period lookup).

**Decision**: Use nested structure with pre-computed data grouped by time period.

**Structure**:
```javascript
{
  entities: ['USA', 'UK', 'Germany', 'France'],
  timePeriods: ['Q1-2024', 'Q2-2024', 'Q3-2024', 'Q4-2024'],
  metrics: {
    metric1: { name: 'Revenue', unit: 'USD' },
    metric2: { name: 'Costs', unit: 'USD' },
    metric3: { name: 'Profit', unit: 'USD' },
    metric4: { name: 'Margin', unit: '%' }
  },
  dataByTime: {
    'Q1-2024': [
      { entity: 'USA', x: 100000, y: 60000, size: 40000, color: 40 },
      { entity: 'UK', x: 80000, y: 50000, size: 30000, color: 37.5 },
      ...
    ],
    'Q2-2024': [ ... ],
    ...
  }
}
```

**Rationale**:
1. **O(1) lookup** by time period: `data.dataByTime[currentTime]`
2. Pre-computed for fast animation (no filtering per frame)
3. Clear separation: metadata vs data
4. Easy to extend with additional metrics

**Alternatives Considered**:
1. Flat array with filtering per frame: O(n) lookup, slow
2. Array of arrays: Less readable, no semantic keys

**Consequences**:
- ✅ Fast animation (no per-frame filtering)
- ✅ Clean separation of concerns
- ⚠️ Slightly more memory (data duplication by time)

---

## ADR-005: Animation Strategy

**Context**: Need smooth 60fps animation with configurable speed.

**Decision**: Use D3 transitions with `setTimeout` for frame sequencing.

**Implementation**:
```javascript
class AnimationController {
    animate() {
        if (!this.isPlaying) return;

        const currentTime = this.timePeriods[this.currentIndex];
        this.bubbleChart.transitionTo(currentTime);

        this.currentIndex++;

        setTimeout(() => {
            this.animate();
        }, this.transitionDuration); // 1000ms default
    }
}
```

**D3 Transition**:
```javascript
bubbles.enter()
    .append('circle')
    .merge(bubbles)
    .transition()
    .duration(1000)
    .attr('cx', d => xScale(d.x))
    .attr('cy', d => yScale(d.y))
    .attr('r', d => sizeScale(d.size))
    .attr('fill', d => colorScale(d.color));
```

**Rationale**:
1. D3 transitions handle interpolation automatically
2. `setTimeout` allows controllable frame rate
3. Easy to implement play/pause/restart
4. Smooth easing functions built-in

**Alternatives Considered**:
1. `requestAnimationFrame`: More complex state management
2. CSS animations: Less control, harder to synchronize

**Consequences**:
- ✅ Smooth transitions with D3's interpolation
- ✅ Simple play/pause logic
- ✅ Configurable speed (change `transitionDuration`)
- ⚠️ `setTimeout` not frame-perfect (acceptable for 1s intervals)

---

## ADR-006: Color Scale Strategy

**Context**: Need intuitive color mapping for Metric4 (e.g., margin %).

**Decision**: Use D3 sequential color scale with Red-Yellow-Green gradient.

**Implementation**:
```javascript
const colorScale = d3.scaleSequential(d3.interpolateRdYlGn)
    .domain([maxMetric4, minMetric4]); // Reversed: green=high, red=low
```

**Color Schemes Evaluated**:
1. **RdYlGn** (Red-Yellow-Green): ✅ Intuitive (green=good, red=bad)
2. **Viridis**: Colorblind-friendly but less intuitive for business metrics
3. **Blues**: Single hue, less contrast
4. **Custom gradient**: More work, not necessary for MVP

**Rationale**:
1. Business users expect green=positive, red=negative
2. RdYlGn is reasonably colorblind-friendly (yellow provides mid-range)
3. Built-in D3 interpolator (no custom code)

**Consequences**:
- ✅ Intuitive for business users
- ✅ Clear visual distinction between high/low values
- ⚠️ Consider Viridis for post-MVP accessibility improvement

---

## ADR-007: Module Organization (Single File)

**Context**: Single HTML file requires clear code organization.

**Decision**: Use module pattern with clear section comments.

**Structure**:
```javascript
// ===== CONFIGURATION =====
const CONFIG = { ... };

// ===== MODULE: CSVParser =====
const CSVParser = { ... };

// ===== MODULE: BubbleChart =====
const BubbleChart = { ... };

// ===== MODULE: AnimationController =====
const AnimationController = { ... };

// ===== MODULE: Main App =====
const App = { ... };
```

**Rationale**:
1. Clear separation of concerns
2. Each module has single responsibility
3. Easy to navigate with code folding
4. Testable structure (modules can be extracted later)

**Consequences**:
- ✅ Maintainable code despite single file
- ✅ Clear boundaries between modules
- ⚠️ Global namespace (use object namespaces)

---

## Technical Stack Summary

| Component | Technology | Version | Source |
|-----------|-----------|---------|--------|
| **Visualization** | D3.js | v7 | CDN |
| **CSV Parsing** | PapaParse | v5 | CDN |
| **Styling** | Vanilla CSS | - | Embedded |
| **Build Tool** | None | - | Single file |
| **Framework** | None | - | Vanilla JS |

---

## Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Initial render** | <100ms | Time from data load to first frame |
| **Animation FPS** | 60fps | During D3 transitions |
| **Max entities** | 20 | Smooth animation with no lag |
| **Max time periods** | 50 | CSV parsing + rendering |
| **CSV parse time** | <200ms | PapaParse processing |

---

## Browser Compatibility

| Browser | Minimum Version |
|---------|----------------|
| Chrome | 90+ |
| Firefox | 88+ |
| Safari | 14+ |
| Edge | 90+ |

**Rationale**: Modern browsers with ES6+ support, D3.js v7 compatibility.

---

## File Structure

```
motion-chart-visualizer/
├── index.html              # Single deliverable file
├── README.md               # Usage instructions
├── sample-data.csv         # Example CSV
└── docs/
    └── architecture/
        ├── ADR-MOTION-CHART.md       # This file
        ├── code-skeleton.html        # Starter template
        └── sample-data.csv           # Test data
```

---

## Testing Strategy

### MVP (Manual Testing)
- [ ] Upload valid CSV → Chart renders
- [ ] Upload invalid CSV → Error message
- [ ] Play animation → Smooth transitions
- [ ] Pause animation → Stops correctly
- [ ] Restart → Resets to first time period
- [ ] Test with 4 entities × 4 time periods
- [ ] Test with 20 entities × 10 time periods
- [ ] Cross-browser testing (Chrome, Firefox, Safari)

### Post-MVP (Automated Testing)
- Unit tests for CSVParser
- Unit tests for data transformation
- Visual regression tests (Playwright/Puppeteer)

---

## Security Considerations

1. **CSV Parsing**: PapaParse handles untrusted input safely
2. **XSS**: No `innerHTML` used, D3 uses safe DOM manipulation
3. **File Upload**: Client-side only, no server transmission
4. **Dependencies**: CDN with Subresource Integrity (SRI) hashes (TODO)

---

## Future Enhancements (Post-MVP)

1. **Configurable Metric Mapping**: Dropdowns to assign metrics to X/Y/Size/Color
2. **Animation Speed Slider**: 0.5x to 5x speed control
3. **Interactive Tooltips**: Hover to see exact values
4. **Export**: Save as PNG/SVG/GIF
5. **Zoom/Pan**: D3 zoom behavior
6. **Multiple Charts**: Side-by-side comparison
7. **SRI Hashes**: Secure CDN dependencies

---

## Approval

✅ **Architecture Approved**
**Date**: 2026-01-29
**Approver**: Solution Architect
**Status**: Ready for Implementation

**Blocker Removed**: Task 1.3.1 (Set up charting library) is now UNBLOCKED.

---

## Next Steps

1. **Frontend Developer** (`/fe`): Implement based on `code-skeleton.html`
2. **UI Designer** (`/ui`): Create visual mockups (optional, can proceed without)
3. **Scrum Master** (`/sm`): Track sprint progress in `SPRINT-STATUS.md`

---

**End of ADR**
