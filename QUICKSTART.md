# Quick Start - Motion Chart Visualizer

**Get your motion chart running in 30 seconds!**

---

## 🚀 Three Simple Steps

### Step 1: Open the App
```bash
# Navigate to project directory
cd /path/to/AI-development-team

# Open in browser
open index.html
```

**Or**: Double-click `index.html` in Finder

---

### Step 2: Upload Sample Data
1. Click the green **"📁 Upload CSV File"** button
2. Select `sample-data.csv` from the project directory
3. Watch the chart appear!

---

### Step 3: Play Animation
1. Click the blue **"▶️ Play"** button
2. Watch the bubbles move through Q1-2024 → Q4-2024
3. Use **Spacebar** to pause/resume

---

## 🎮 Quick Controls Reference

| Action | Mouse | Keyboard |
|--------|-------|----------|
| **Play** | Click "▶️ Play" | `Spacebar` |
| **Pause** | Click "⏸ Pause" | `Spacebar` |
| **Restart** | Click "⏮ Restart" | `R` key |

---

## 📊 What You're Seeing

The sample data shows **4 countries** over **4 quarters**:

- **X-axis** (horizontal): Revenue (Metric1)
- **Y-axis** (vertical): Costs (Metric2)
- **Bubble Size**: Profit (Metric3)
- **Bubble Color**: Margin % (Metric4)
  - 🟢 Green = High margin (good)
  - 🟡 Yellow = Medium margin
  - 🔴 Red = Low margin (bad)

**As time progresses**, bubbles move to show how each country's metrics evolved.

---

## 📁 Using Your Own Data

### CSV Format
Your CSV must have these **exact column names**:

```csv
Entity,Time,Metric1,Metric2,Metric3,Metric4
MyCompany,2024-Q1,100000,60000,40000,40
MyCompany,2024-Q2,120000,65000,55000,45.8
CompetitorA,2024-Q1,80000,50000,30000,37.5
CompetitorA,2024-Q2,85000,52000,33000,38.8
```

### Column Meanings
- **Entity**: Name (e.g., USA, ProductA, Region1)
- **Time**: Period (e.g., 2024-Q1, Jan-2024, 2020)
- **Metric1**: X-axis value (e.g., Revenue)
- **Metric2**: Y-axis value (e.g., Costs)
- **Metric3**: Bubble size (e.g., Profit)
- **Metric4**: Bubble color (e.g., Margin %)

### Rules
✅ Each entity must have data for **every time period**
✅ All Metric values must be **numbers** (decimals OK)
✅ Time periods are sorted alphabetically
✅ Best with **4-20 entities**

---

## 📖 Legend Explained

After uploading, check the **Legend** below the chart:

### Axes
- **X-axis**: Metric1
- **Y-axis**: Metric2

### Bubble Size
- Larger bubble = Higher Metric3 value

### Bubble Color
- 🟢 **Green (high)** → 🟡 **Yellow (medium)** → 🔴 **Red (low)**
- Shows Metric4 value

### Entities
- Color-coded list of all entities
- Circle color matches bubble color at first time period

---

## ❓ Troubleshooting

### "Missing required columns" error
**Fix**: Ensure your CSV has exactly these columns: `Entity`, `Time`, `Metric1`, `Metric2`, `Metric3`, `Metric4`

### No bubbles appear
**Fix**:
- Check that Metric1-4 contain numbers (not text)
- Verify each entity has data for all time periods

### Animation is choppy
**Fix**:
- Close other browser tabs
- Try with fewer entities (<20)
- Use shorter CSV (fewer time periods)

### Bubbles are too small/large
**Fix**: Edit `index.html`, line 173:
```javascript
BUBBLE_SIZE_RANGE: [20, 100], // Increase these numbers
```

---

## 🎓 Example Use Cases

### Business Quarterly Results
```csv
Entity,Time,Revenue,Costs,Profit,Margin%
East,Q1-2024,1000000,600000,400000,40
East,Q2-2024,1200000,650000,550000,45.8
```

### Country GDP Comparison
```csv
Entity,Time,GDP,Population,GDP_Per_Capita,Life_Expectancy
USA,2020,21000000000000,331000000,63000,78.9
USA,2021,23000000000000,332000000,69000,79.1
```

### Product Sales Tracking
```csv
Entity,Time,Units_Sold,Marketing_Spend,Revenue,ROI
iPhone,Q1-2023,50000000,1000000000,100000000000,100
iPhone,Q2-2023,55000000,1200000000,110000000000,91.7
```

---

## 📚 Need More Help?

- **User Guide**: `README-MOTION-CHART.md`
- **Test Results**: `TESTING.md`
- **Architecture**: `docs/architecture/ADR-MOTION-CHART.md`

---

## 🎉 That's It!

You now have a working Gapminder-style motion chart.

**Pro tip**: Press `R` to restart, `Spacebar` to play/pause. 🚀

---

**Version**: 1.0.0 | **Built with**: D3.js v7 | **No installation required**
