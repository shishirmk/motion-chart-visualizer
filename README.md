# Motion Chart Visualizer

A Gapminder-style animated bubble chart visualizer that transforms CSV time-series data into engaging motion graphics.

![Motion Chart Demo](https://img.shields.io/badge/Demo-Live-success)
![D3.js](https://img.shields.io/badge/D3.js-v7-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

## 🎯 Features

- **📊 Gapminder-Style Animation** - Bubbles move smoothly through time periods
- **4D Visualization** - X-axis, Y-axis, bubble size, and bubble color
- **🎮 Interactive Controls** - Play, pause, restart with keyboard shortcuts
- **📁 CSV Upload** - Drag and drop or click to upload
- **🎨 Color Scale** - Intuitive red-yellow-green gradient
- **📖 Dynamic Legend** - Auto-generated from your data
- **⚡ High Performance** - Smooth 60fps animation with D3.js v7
- **📱 Responsive** - Works on desktop browsers

## 🚀 Quick Start

### Option 1: View Demo Instantly (NEW!)

1. Download `index.html`
2. Open `index.html` in your browser
3. **Demo loads automatically!** Gapminder World Development Data (2000-2020)
4. Click "Play" to start the animation

The chart now loads with real Gapminder-style data showing 8 countries (USA, China, India, Germany, Brazil, Nigeria, Japan, Indonesia) across 5 time periods (2000-2020).

### Option 2: Upload Your Own Data

1. Open `index.html` in your browser
2. Click "Upload CSV File" and select your CSV file
3. Click "Play" to start the animation

### Option 3: Try the Sample Business Data

```bash
# Clone or download this repository
open index.html
# Click "Upload CSV File" → select sample-data.csv → Click Play
```

## 📋 CSV Format

Your CSV must have these exact column names:

```csv
Entity,Time,Metric1,Metric2,Metric3,Metric4
USA,Q1-2024,100000,60000,40000,40
USA,Q2-2024,120000,65000,55000,45.8
UK,Q1-2024,80000,50000,30000,37.5
UK,Q2-2024,85000,52000,33000,38.8
```

### Column Mapping

| Column | Purpose | Chart Element |
|--------|---------|---------------|
| `Entity` | Entity name (e.g., USA, Product A) | Bubble label |
| `Time` | Time period (e.g., Q1-2024, 2020) | Animation frames |
| `Metric1` | First metric (e.g., Revenue) | **X-axis** |
| `Metric2` | Second metric (e.g., Costs) | **Y-axis** |
| `Metric3` | Third metric (e.g., Profit) | **Bubble size** |
| `Metric4` | Fourth metric (e.g., Margin %) | **Bubble color** |

### Requirements

- **Each entity** must have data for **every time period**
- **Time periods** will be sorted alphabetically
- **Numeric values** for Metric1-4 (decimals OK)
- **4-20 entities** recommended for best visualization
- **3-50 time periods** supported

## 🎮 Controls

### Mouse Controls
- **Upload CSV** - Click the upload button to select a file
- **Play** - Start the animation
- **Pause** - Stop the animation (maintains current position)
- **Restart** - Reset to the first time period

### Keyboard Shortcuts
- **Spacebar** - Play/Pause toggle
- **R** - Restart animation

## 📊 Example Use Cases

### Business Metrics
```csv
Entity,Time,Revenue,Costs,Profit,Margin
East,Q1-2024,1000000,600000,400000,40
East,Q2-2024,1200000,650000,550000,45.8
West,Q1-2024,800000,500000,300000,37.5
West,Q2-2024,850000,520000,330000,38.8
```

### Country Comparison
```csv
Entity,Time,GDP,Population,GDP_Per_Capita,Life_Expectancy
USA,2020,21000000000000,331000000,63000,78.9
USA,2021,23000000000000,332000000,69000,79.1
China,2020,14700000000000,1439000000,10300,76.9
China,2021,17700000000000,1443000000,12300,77.1
```

### Product Performance
```csv
Entity,Time,Units_Sold,Marketing_Spend,Revenue,ROI
iPhone,Q1-2023,50000000,1000000000,100000000000,100
iPhone,Q2-2023,55000000,1200000000,110000000000,91.7
Galaxy,Q1-2023,40000000,800000000,80000000000,100
Galaxy,Q2-2023,42000000,900000000,84000000000,93.3
```

## 🏗️ Architecture

### Technology Stack
- **D3.js v7** - Data visualization and animation
- **PapaParse** - CSV parsing
- **Vanilla JavaScript** - No framework dependencies
- **Single HTML file** - Easy deployment

### Modules

```
index.html
├── CSVParser - Parse and validate CSV data
├── BubbleChart - Render D3.js bubble chart with animations
├── AnimationController - Control playback (play/pause/restart)
├── Legend - Generate dynamic legend
└── App - Main application logic
```

### Performance
- **60fps animation** - Smooth D3 transitions
- **Supports 20 entities** - Without performance degradation
- **50 time periods** - Tested and optimized

## 🧪 Testing Checklist

### Manual Testing (MVP)

**CSV Upload**
- [ ] Valid CSV uploads successfully
- [ ] Invalid CSV shows error message
- [ ] Empty file shows error
- [ ] Missing columns shows descriptive error

**Chart Rendering**
- [ ] Chart displays with correct dimensions
- [ ] All entities appear as bubbles
- [ ] Bubbles positioned correctly on X/Y axes
- [ ] Bubble sizes proportional to Metric3
- [ ] Bubble colors match Metric4 (green=high, red=low)
- [ ] Entity labels visible and readable

**Animation**
- [ ] Play button starts animation
- [ ] Animation cycles through all time periods
- [ ] Bubbles move smoothly (no jumps)
- [ ] Time label updates each frame
- [ ] Animation stops at last time period
- [ ] Pause button stops mid-animation
- [ ] Restart button resets to first time period

**Controls**
- [ ] Spacebar toggles play/pause
- [ ] R key restarts animation
- [ ] Buttons enable/disable correctly

**Legend**
- [ ] Displays X-axis = Metric1
- [ ] Displays Y-axis = Metric2
- [ ] Shows bubble size = Metric3
- [ ] Shows color gradient with min/max values
- [ ] Lists all entities with color indicators

**Browser Compatibility**
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

## 🎨 Customization

### Change Animation Speed

Edit `CONFIG.TRANSITION_DURATION` in `index.html`:

```javascript
const CONFIG = {
    TRANSITION_DURATION: 2000, // 2 seconds per time period (default: 1000)
    ...
};
```

### Change Bubble Size Range

```javascript
const CONFIG = {
    BUBBLE_SIZE_RANGE: [5, 100], // Min/max bubble radius (default: [10, 50])
    ...
};
```

### Change Chart Dimensions

```javascript
const CONFIG = {
    CHART_WIDTH: 1200, // Default: 1000
    CHART_HEIGHT: 800, // Default: 600
    ...
};
```

### Change Color Scale

Replace `d3.interpolateRdYlGn` with another D3 color scheme:

```javascript
this.colorScale = d3.scaleSequential(d3.interpolateViridis) // Colorblind-friendly
    .domain(colorExtent.reverse());
```

**Available schemes**: `interpolateViridis`, `interpolatePlasma`, `interpolateInferno`, `interpolateMagma`, `interpolateRdYlBu`, `interpolateSpectral`

## 📚 Documentation

- **Architecture**: `docs/architecture/ADR-MOTION-CHART.md`
- **Code Skeleton**: `docs/architecture/code-skeleton.html`
- **Sample Data**: `sample-data.csv`

## 🐛 Troubleshooting

### "CSV file is empty"
- Ensure the file has content
- Check for proper line endings (LF or CRLF)

### "Missing required columns"
- Column names must be exactly: `Entity`, `Time`, `Metric1`, `Metric2`, `Metric3`, `Metric4`
- Column names are case-sensitive

### Bubbles don't appear
- Check browser console for errors
- Ensure numeric values in Metric1-4 (not text)
- Verify each entity has data for all time periods

### Animation is choppy
- Close other browser tabs
- Test with fewer entities (<20)
- Reduce time periods (<50)

### Colors look wrong
- Color scale: Green = high values, Red = low values
- Check Metric4 values are numeric
- Ensure min/max range is reasonable

## 🚧 Known Limitations (MVP)

1. **Fixed Metric Mapping** - X=Metric1, Y=Metric2, Size=Metric3, Color=Metric4
   - *Future*: Configurable with dropdowns

2. **Fixed Animation Speed** - 1 time period = 1 second
   - *Workaround*: Edit `CONFIG.TRANSITION_DURATION`

3. **No Tooltips** - Can't hover for exact values
   - *Future*: Interactive tooltips

4. **No Export** - Can't save as image/video
   - *Future*: Export to PNG/GIF

5. **Client-Side Only** - No data persistence
   - *Future*: Save/share URLs

## 🔮 Future Enhancements

- [ ] Configurable metric mapping (drag-drop assignment)
- [ ] Animation speed slider (0.5x to 5x)
- [ ] Interactive tooltips on hover
- [ ] Export as PNG/SVG/GIF
- [ ] Zoom and pan controls
- [ ] Support for >4 metrics
- [ ] Time period scrubber (timeline control)
- [ ] Dark mode
- [ ] Save/share visualization URLs

## 📄 License

MIT License - Feel free to use, modify, and distribute.

## 🙏 Credits

- Inspired by **Hans Rosling's Gapminder** visualizations
- Built with **D3.js** by Mike Bostock
- CSV parsing by **PapaParse**

## 📞 Support

For issues, questions, or feature requests:
- Create an issue in the repository
- Review the architecture docs in `docs/architecture/`

---

**Built with ❤️ using Test-Driven Development**

**Version**: 1.0.0 (MVP)
**Last Updated**: 2026-01-29
