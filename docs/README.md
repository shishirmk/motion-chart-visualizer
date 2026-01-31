# Motion Chart Visualizer - Architecture Documentation

**Project**: Gapminder-Style Motion Chart Visualizer
**Version**: 1.0 (MVP)
**Last Updated**: 2026-01-29

---

## Quick Start for Developers

### 1. Review Architecture Decisions
Read: [`ADR-MOTION-CHART.md`](./ADR-MOTION-CHART.md)

### 2. Test the Code Skeleton
Open [`code-skeleton.html`](./code-skeleton.html) in your browser and upload [`sample-data.csv`](./sample-data.csv)

### 3. Start Development
Use the code skeleton as your starting point. All modules are ready to implement.

---

## Architecture Overview

### System Type
**Client-Side Web Application** - Single HTML file with embedded JavaScript

### Technology Stack
- **Visualization**: D3.js v7
- **CSV Parsing**: PapaParse v5
- **Styling**: Vanilla CSS
- **Deployment**: Static HTML file (no server required)

---

## Key Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Architecture** | Single HTML file | Simplest deployment |
| **Visualization Library** | D3.js v7 | Best for motion charts, smooth animations |
| **CSV Parser** | PapaParse | Robust, handles edge cases |
| **Data Structure** | Nested by time period | O(1) lookup for animation |
| **Animation** | D3 transitions + setTimeout | Smooth 60fps, easy control |
| **Color Scale** | Red-Yellow-Green | Intuitive for business metrics |

See [ADR-MOTION-CHART.md](./ADR-MOTION-CHART.md) for full details.

---

## File Structure

```
motion-chart-visualizer/
├── index.html              # Final deliverable (to be built)
├── docs/
│   └── architecture/
│       ├── README.md                 # This file
│       ├── ADR-MOTION-CHART.md       # Architecture decisions
│       ├── code-skeleton.html        # Starter template
│       └── sample-data.csv           # Test data
```

---

## CSV Format

### Required Columns
- `Entity`: Name of the entity (e.g., USA, UK)
- `Time`: Time period (e.g., Q1-2024, Q2-2024)
- `Metric1`: First metric (e.g., Revenue) → **X-axis**
- `Metric2`: Second metric (e.g., Costs) → **Y-axis**
- `Metric3`: Third metric (e.g., Profit) → **Bubble size**
- `Metric4`: Fourth metric (e.g., Margin%) → **Bubble color**

### Example
```csv
Entity,Time,Metric1,Metric2,Metric3,Metric4
USA,Q1-2024,100000,60000,40000,40
USA,Q2-2024,120000,65000,55000,45.8
UK,Q1-2024,80000,50000,30000,37.5
UK,Q2-2024,85000,52000,33000,38.8
```

---

## Module Architecture

### 1. CSVParser Module
**Responsibility**: Parse and validate CSV data

**Key Functions**:
- `parse(csvText)` → Returns promise with data structure
- `validate(data)` → Checks for required columns
- `transformData(rawData)` → Converts to nested structure

### 2. BubbleChart Module
**Responsibility**: Render and update D3.js bubble chart

**Key Functions**:
- `init(containerId, data)` → Initialize chart
- `createScales()` → Set up X/Y/Size/Color scales
- `createAxes()` → Render axes
- `renderBubbles(timePeriod)` → Render/update bubbles
- `transitionTo(timePeriod)` → Animate to new time period

### 3. AnimationController Module
**Responsibility**: Control animation playback

**Key Functions**:
- `play()` → Start animation
- `pause()` → Stop animation
- `restart()` → Reset to beginning
- `animate()` → Animation loop (internal)

### 4. App Module
**Responsibility**: Application initialization and event handling

**Key Functions**:
- `handleUploadClick()` → Trigger file input
- `handleFileSelect(event)` → Process uploaded CSV
- `handlePlay/Pause/Restart()` → Control button handlers
- `updateTimeLabel(time)` → Update UI

---

## Data Flow

```
User uploads CSV
    ↓
CSVParser.parse()
    ↓
Data Structure: { entities, timePeriods, dataByTime }
    ↓
BubbleChart.init() → Render first frame
    ↓
User clicks Play
    ↓
AnimationController.play()
    ↓
Loop: BubbleChart.transitionTo(nextTime)
    ↓
D3 transitions animate bubbles
```

---

## Performance Specifications

| Metric | Target | Notes |
|--------|--------|-------|
| Initial render | <100ms | From CSV load to first frame |
| Animation FPS | 60fps | During transitions |
| Max entities | 20 | Smooth performance |
| Max time periods | 50 | CSV parsing + rendering |
| Transition duration | 1000ms | 1 time period = 1 second |

---

## Browser Compatibility

| Browser | Minimum Version | Notes |
|---------|----------------|-------|
| Chrome | 90+ | Primary target |
| Firefox | 88+ | Tested |
| Safari | 14+ | Tested |
| Edge | 90+ | Chromium-based |

**Requirements**: ES6+, SVG support, FileReader API

---

## Testing Checklist

### Functional Testing
- [ ] Upload valid CSV → Chart renders correctly
- [ ] Upload invalid CSV → Shows error message
- [ ] Play button → Animation starts
- [ ] Pause button → Animation stops mid-transition
- [ ] Restart button → Chart resets to first time period
- [ ] Keyboard shortcuts work (Spacebar, R)
- [ ] Time label updates during animation
- [ ] Bubbles move smoothly (no jumps)

### Data Testing
- [ ] 4 entities × 4 time periods
- [ ] 20 entities × 10 time periods
- [ ] Missing values in CSV (handled gracefully)
- [ ] Negative values (renders correctly)
- [ ] Zero values (renders correctly)

### Browser Testing
- [ ] Chrome (Windows/Mac)
- [ ] Firefox (Windows/Mac)
- [ ] Safari (Mac)
- [ ] Edge (Windows)

### Performance Testing
- [ ] Animation runs at 60fps (check DevTools)
- [ ] No memory leaks after multiple uploads
- [ ] CSV parsing completes in <200ms

---

## Implementation Checklist (for `/fe`)

### Phase 1: Setup (User Story 1.1)
- [ ] Create HTML structure from skeleton
- [ ] Add file upload button
- [ ] Implement FileReader API
- [ ] Add CDN links (D3.js, PapaParse)
- [ ] Write basic CSS

### Phase 2: CSV Parsing (User Story 1.2)
- [ ] Implement CSVParser.parse()
- [ ] Implement CSVParser.validate()
- [ ] Implement CSVParser.transformData()
- [ ] Test with sample-data.csv
- [ ] Handle error cases

### Phase 3: Static Chart (User Story 1.3)
- [ ] Implement BubbleChart.init()
- [ ] Implement BubbleChart.createScales()
- [ ] Implement BubbleChart.createAxes()
- [ ] Implement BubbleChart.renderBubbles()
- [ ] Test with first time period

### Phase 4: Animation (User Story 1.4)
- [ ] Implement AnimationController.play()
- [ ] Implement AnimationController.animate()
- [ ] Implement BubbleChart.transitionTo()
- [ ] Add D3 transitions
- [ ] Test smooth animation

### Phase 5: Controls (User Story 1.5)
- [ ] Wire up Play button
- [ ] Wire up Pause button
- [ ] Wire up Restart button
- [ ] Add keyboard shortcuts
- [ ] Update time label

### Phase 6: Polish (User Stories 1.6, 1.7)
- [ ] Add legend (axes, size, color)
- [ ] Add entity labels on bubbles
- [ ] Final styling
- [ ] Cross-browser testing
- [ ] Performance optimization

---

## Known Limitations (MVP)

1. **Fixed Metric Mapping**: X=Metric1, Y=Metric2, Size=Metric3, Color=Metric4
   - *Future*: Configurable with dropdowns

2. **Fixed Animation Speed**: 1 time period = 1 second
   - *Future*: Speed slider

3. **No Tooltips**: Can't hover for exact values
   - *Future*: Interactive tooltips

4. **No Export**: Can't save as image/video
   - *Future*: Export to PNG/GIF

5. **No Zoom/Pan**: Can't explore specific regions
   - *Future*: D3 zoom behavior

---

## Security Notes

1. **Client-Side Only**: No data transmitted to server
2. **Safe Parsing**: PapaParse handles untrusted CSV safely
3. **XSS Protection**: D3 uses safe DOM manipulation
4. **TODO**: Add SRI hashes to CDN links for production

---

## Questions?

- Review the [ADR document](./ADR-MOTION-CHART.md) for detailed rationale
- Test the [code skeleton](./code-skeleton.html) to see architecture in action
- Contact Solution Architect for clarifications

---

**Ready for Development** ✅

Hand off to **Frontend Developer** (`/fe`) to implement using TDD approach.
