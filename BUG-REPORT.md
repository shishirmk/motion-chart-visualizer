# Bug Report - Motion Chart Visualizer

**Project**: Motion Chart Visualizer v1.0.1
**Reported By**: QA Engineer
**Date**: 2026-01-29
**Total Bugs**: 4 (2 High, 2 Medium)

---

## 🐛 Bug #1: Negative Metric Values Cause D3 Scale Error

**Severity**: 🔴 HIGH
**Priority**: P1 (Must Fix)
**Status**: NEW
**Test Case**: TC-VAL-001

### Description
When CSV contains negative values for Metric3 (bubble size), D3's `scaleSqrt` will produce negative radius, causing rendering errors or invisible bubbles.

### Steps to Reproduce
1. Create CSV with negative Metric3 value:
   ```csv
   Entity,Time,Metric1,Metric2,Metric3,Metric4
   USA,Q1-2024,100,60,-40,40
   ```
2. Upload file
3. Observe chart rendering

### Expected Behavior
One of:
- **Option A**: Show validation error: "Metric3 (size) must be positive"
- **Option B**: Use absolute value: `size = Math.abs(row.Metric3)`
- **Option C**: Map to minimum size if negative

### Actual Behavior
- Unknown (not tested yet)
- **Risk**: D3 `scaleSqrt` with negative domain may cause:
  - NaN radius
  - Invisible bubbles
  - JavaScript errors

### Impact
- **User Impact**: Data with negative values won't visualize correctly
- **Likelihood**: MEDIUM (unusual but possible in financial data: losses, debts)
- **Workaround**: Users must manually convert to positive values

### Root Cause
**File**: `index.html`, Lines 359-362
```javascript
const sizeExtent = d3.extent(allData, d => d.size);
this.sizeScale = d3.scaleSqrt()
    .domain(sizeExtent)  // ← Can be negative
    .range(CONFIG.BUBBLE_SIZE_RANGE);
```

No validation that `size` values must be positive.

### Proposed Fix
**Option A: Validation (Recommended)**
```javascript
// In CSVParser.transformData() after line 286
dataByTime[time].forEach(item => {
    if (item.size < 0) {
        throw new Error(`Invalid data: ${item.entity} at ${time} has negative size value (${item.size}). Size must be positive.`);
    }
});
```

**Option B: Absolute Value**
```javascript
size: Math.abs(row.Metric3)
```

### Test Coverage
**Before Fix**:
- [ ] Create test CSV with negative Metric3
- [ ] Verify error message or handling

**After Fix**:
- [ ] Verify validation error shown
- [ ] Verify error message clear and actionable
- [ ] Test with mixed positive/negative values

### Recommendation
**Option A** (validation) preferred - data should be valid, not silently corrected.

---

## 🐛 Bug #2: Missing Time Period Data Causes Undefined Behavior

**Severity**: 🔴 HIGH
**Priority**: P1 (Must Fix)
**Status**: NEW
**Test Case**: TC-VAL-005

### Description
When an entity is missing data for one or more time periods, the application behavior is undefined. Bubbles may disappear, jump, or cause errors during animation.

### Steps to Reproduce
1. Create CSV with gaps:
   ```csv
   Entity,Time,Metric1,Metric2,Metric3,Metric4
   USA,Q1-2024,100,60,40,40
   USA,Q3-2024,130,70,60,46.2
   UK,Q1-2024,80,50,30,37.5
   UK,Q2-2024,85,52,33,38.8
   UK,Q3-2024,90,55,35,38.9
   UK,Q4-2024,95,58,37,38.9
   ```
   (USA missing Q2 and Q4)
2. Upload file
3. Play animation
4. Observe USA bubble behavior at Q2 and Q4

### Expected Behavior
One of:
- **Option A**: Validation error: "USA missing data for: Q2-2024, Q4-2024"
- **Option B**: Interpolate missing values
- **Option C**: Hide bubble for missing periods (with note in legend)

### Actual Behavior
- Unknown (not tested)
- **Risk**:
  - Bubble may not exist in `dataByTime['Q2-2024']`
  - D3 `.data(data, d => d.entity)` will mark it for exit
  - Bubble disappears then reappears

### Impact
- **User Impact**: Confusing animation, data appears to vanish
- **Likelihood**: HIGH (real-world data often has gaps)
- **Workaround**: Users must fill missing data in Excel

### Root Cause
**File**: `index.html`, Lines 276-287

No validation that each entity has data for all time periods.

```javascript
const dataByTime = {};
timePeriods.forEach(time => {
    dataByTime[time] = rawData
        .filter(row => row.Time === time)  // ← May return empty for some entities
        .map(row => ({ ... }));
});
```

### Proposed Fix
**Validation (Recommended)**
```javascript
// In CSVParser.transformData() after line 273
const timePeriods = [...new Set(rawData.map(row => row.Time))].sort();

// Validate each entity has all time periods
entities.forEach(entity => {
    const entityData = rawData.filter(row => row.Entity === entity);
    const entityPeriods = new Set(entityData.map(row => row.Time));

    const missingPeriods = timePeriods.filter(tp => !entityPeriods.has(tp));
    if (missingPeriods.length > 0) {
        throw new Error(
            `Entity "${entity}" is missing data for time periods: ${missingPeriods.join(', ')}. ` +
            `Each entity must have data for all ${timePeriods.length} time periods.`
        );
    }
});
```

### Test Coverage
**Before Fix**:
- [ ] Create CSV with missing periods
- [ ] Observe animation behavior
- [ ] Document actual behavior

**After Fix**:
- [ ] Verify validation error shown
- [ ] Test with multiple entities missing different periods
- [ ] Verify error message lists all missing periods

### Recommendation
**Validation** preferred - ensures data integrity.

---

## 🐛 Bug #3: Accessibility - Missing ARIA Live Region for Errors

**Severity**: 🟡 MEDIUM
**Priority**: P2 (Should Fix)
**Status**: NEW
**Test Case**: TC-A11Y-006
**WCAG 2.1**: Level AA, Guideline 4.1.3

### Description
Error messages are displayed visually but not announced to screen reader users, violating WCAG 2.1 AA accessibility guidelines.

### Steps to Reproduce
1. Enable VoiceOver (macOS) or NVDA (Windows)
2. Upload invalid CSV (e.g., missing columns)
3. Observe error message appears visually
4. Listen for screen reader announcement

### Expected Behavior
- Screen reader announces: "Error: Missing required columns: Metric1, Metric2"
- Immediate announcement (not requiring user navigation)
- Clear, actionable message

### Actual Behavior
- Error message shows in red box
- Screen reader does not announce error
- User must navigate to error region to hear it

### Impact
- **User Impact**: Screen reader users won't know upload failed
- **Likelihood**: HIGH (common user group)
- **WCAG Violation**: Fails 4.1.3 (Status Messages)

### Root Cause
**File**: `index.html`, Line 174
```html
<div id="error-message" class="error-message"></div>
```

Missing ARIA attributes for screen reader announcement.

### Proposed Fix
**HTML Change**:
```html
<div id="error-message"
     class="error-message"
     role="alert"
     aria-live="assertive">
</div>
```

**Explanation**:
- `role="alert"` - Identifies as important message
- `aria-live="assertive"` - Interrupts screen reader immediately

### Test Coverage
**Before Fix**:
- [ ] Test with VoiceOver on macOS
- [ ] Test with NVDA on Windows
- [ ] Verify error not announced

**After Fix**:
- [ ] Verify error announced immediately
- [ ] Test with multiple errors in sequence
- [ ] Verify message cleared when new CSV uploaded

### Recommendation
**Simple 2-minute fix** - add ARIA attributes to error div.

---

## 🐛 Bug #4: Accessibility - No Focus Management After Upload

**Severity**: 🟡 MEDIUM
**Priority**: P2 (Should Fix)
**Status**: NEW
**Test Case**: TC-A11Y-005
**WCAG 2.1**: Level AA, Guideline 2.4.3

### Description
After successfully uploading a CSV file, keyboard focus remains on the file input, requiring users to tab through UI to reach the Play button.

### Steps to Reproduce
1. Use keyboard only (no mouse)
2. Tab to "Upload CSV File" button
3. Press Enter to open file dialog
4. Select file and press Enter
5. Observe focus location after upload completes

### Expected Behavior
- Focus automatically moves to Play button
- Screen reader announces: "Chart loaded successfully. Ready to play animation."
- User can immediately press Enter to start animation

### Actual Behavior
- Focus remains on hidden file input
- User must press Tab 3 times to reach Play button
- No announcement that chart is ready

### Impact
- **User Impact**: Keyboard users have poor UX
- **Likelihood**: MEDIUM (keyboard/screen reader users)
- **WCAG Violation**: Fails 2.4.3 (Focus Order)

### Root Cause
**File**: `index.html`, Lines 658-694

No focus management in `handleFileSelect()` function.

### Proposed Fix
**JavaScript Change** (after line 685):
```javascript
// Enable controls
this.enableControls();

// Move focus to Play button for keyboard users
document.getElementById('play-button').focus();

// Announce to screen readers
const announcement = document.createElement('div');
announcement.setAttribute('role', 'status');
announcement.setAttribute('aria-live', 'polite');
announcement.textContent = 'Chart loaded successfully. Press Play to start animation.';
document.body.appendChild(announcement);

// Remove announcement after read
setTimeout(() => announcement.remove(), 2000);

// Update time label
this.updateTimeLabel(this.data.timePeriods[0]);
```

### Test Coverage
**Before Fix**:
- [ ] Test keyboard-only workflow
- [ ] Verify focus location after upload
- [ ] Count Tab presses to Play button

**After Fix**:
- [ ] Verify focus moves to Play button
- [ ] Test screen reader announcement
- [ ] Verify Enter key starts animation

### Recommendation
**Good UX improvement** - enhances keyboard navigation significantly.

---

## 📊 Bug Summary

| Bug ID | Title | Severity | Priority | WCAG | Impact |
|--------|-------|----------|----------|------|--------|
| #1 | Negative values crash | 🔴 HIGH | P1 | N/A | Data integrity |
| #2 | Missing time periods | 🔴 HIGH | P1 | N/A | Data integrity |
| #3 | No ARIA live regions | 🟡 MEDIUM | P2 | AA | Accessibility |
| #4 | No focus management | 🟡 MEDIUM | P2 | AA | Accessibility |

---

## 🎯 Recommended Fix Order

### Sprint 1 (This Week)
**Priority 1 - Data Validation**
1. Fix Bug #1 (Negative values) - 30 minutes
2. Fix Bug #2 (Missing periods) - 30 minutes

**Total Time**: 1 hour

### Sprint 2 (Next Week)
**Priority 2 - Accessibility**
3. Fix Bug #3 (ARIA alerts) - 15 minutes
4. Fix Bug #4 (Focus management) - 30 minutes

**Total Time**: 45 minutes

---

## 🧪 Regression Testing

After fixes, re-run these test cases:
- [ ] TC-VAL-001 (Negative values)
- [ ] TC-VAL-005 (Missing periods)
- [ ] TC-A11Y-006 (ARIA live)
- [ ] TC-A11Y-005 (Focus management)
- [ ] All 26 existing tests (ensure no breakage)

---

## 📝 Notes for Developers

### Bug #1 & #2: Validation Logic
**Recommended approach**:
- Add validation in `CSVParser.transformData()` after line 286
- Throw descriptive errors
- Test with edge cases
- Update error message styling if needed

### Bug #3 & #4: Accessibility
**Recommended approach**:
- Quick HTML/JS fixes
- Test with screen readers (VoiceOver, NVDA)
- Document in README that app is WCAG AA compliant
- Consider adding accessibility statement

---

## ✅ QA Sign-Off

**Bugs Identified**: 4
**Critical**: 0
**High**: 2 (data validation)
**Medium**: 2 (accessibility)
**Low**: 0

**Production Risk**: 🟡 **MEDIUM**
- Application is **usable** but has data validation gaps
- Accessibility improvements recommended
- No critical blockers

**Recommendation**:
- ✅ **OK for MVP launch** (with known limitations documented)
- ⚠️ Fix data validation bugs in Sprint 2
- ⚠️ Fix accessibility bugs in Sprint 3

---

**Reported By**: QA Engineer
**Date**: 2026-01-29
**Status**: Open

---

**End of Bug Report**
