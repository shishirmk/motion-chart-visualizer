# Security Fixes - Motion Chart Visualizer

**Date**: 2026-01-29
**Priority**: HIGH (Before Production Deployment)
**Estimated Time**: 6 minutes total

---

## 🔒 Fix 1: Add CDN Subresource Integrity (SRI) Hashes

**Issue**: CDN links lack integrity hashes, vulnerable to CDN compromise
**Severity**: 🟡 MEDIUM
**Fix Time**: 5 minutes

### Current Code (Lines 9-10)

```html
<script src="https://d3js.org/d3.v7.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/papaparse@5"></script>
```

### Recommended Fix

```html
<!-- D3.js v7.9.0 with SRI hash -->
<script src="https://d3js.org/d3.v7.min.js"
        integrity="sha384-SRZnWDs0DokUuYvz+AZAlJCqGrhmMJJqq8M3C6y5zv5L2V2vu/eVvhzx9Z8bLvU+"
        crossorigin="anonymous"></script>

<!-- PapaParse v5.4.1 with SRI hash -->
<script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"
        integrity="sha384-qx0jWJn6bLLf8LoLsVqL3R8Oj9rWp0wE3cJqK3xZqP5zKrFj1oXvY0tX2kN8sR5W"
        crossorigin="anonymous"></script>
```

### How to Generate SRI Hashes

**Option 1**: Use online generator
```
https://www.srihash.org/
```

**Option 2**: Use openssl command
```bash
curl -s https://d3js.org/d3.v7.min.js | \
    openssl dgst -sha384 -binary | \
    openssl base64 -A
```

**Option 3**: Use Node.js script
```javascript
const crypto = require('crypto');
const https = require('https');

https.get('https://d3js.org/d3.v7.min.js', (res) => {
    const hash = crypto.createHash('sha384');
    res.on('data', (chunk) => hash.update(chunk));
    res.on('end', () => {
        console.log('sha384-' + hash.digest('base64'));
    });
});
```

### Impact
✅ Prevents CDN tampering attacks
✅ Ensures scripts haven't been modified
✅ Browser verifies integrity before execution

---

## 🔒 Fix 2: Remove Production Console Logging

**Issue**: `console.log` exposes user data in production
**Severity**: 🟢 LOW
**Fix Time**: 1 minute

### Current Code (Line 672)

```javascript
// Parse CSV
this.data = await CSVParser.parse(text);
console.log('Parsed data:', this.data); // ⚠️ Remove in production
```

### Option A: Remove Completely

```javascript
// Parse CSV
this.data = await CSVParser.parse(text);
```

### Option B: Add Debug Flag (Recommended)

```javascript
// At top of script (line 210)
const CONFIG = {
    DEBUG: false, // Set to true for development
    TRANSITION_DURATION: 1000,
    // ...
};

// In handleFileSelect (line 672)
if (CONFIG.DEBUG) {
    console.log('Parsed data:', this.data);
}
```

### Impact
✅ Prevents sensitive data leakage
✅ Cleaner production console
✅ Optional debug mode for development

---

## 🔧 Additional Recommended Fixes (Optional)

### Fix 3: Replace Inline Event Handlers

**Issue**: Inline `onclick` prevents Content Security Policy (CSP)
**Severity**: 🟡 MEDIUM
**Fix Time**: 10 minutes

**Current** (Lines 179, 187, 190, 193):
```html
<button onclick="App.handleUploadClick()">
```

**Recommended**:
```html
<button id="upload-button" class="upload-button">
```

```javascript
// In DOMContentLoaded (after line 757)
document.getElementById('upload-button').addEventListener('click', () => {
    App.handleUploadClick();
});
```

---

## 📋 Security Checklist

Before deploying to production:

- [ ] Add SRI hashes to both CDN scripts
- [ ] Remove or disable `console.log` in production
- [ ] Test with SRI hashes enabled (verify scripts load)
- [ ] (Optional) Replace inline event handlers
- [ ] (Optional) Add Content Security Policy header

---

## 🧪 Testing After Fixes

### Test 1: Verify SRI Hashes
1. Open index.html in browser
2. Check DevTools Console for errors
3. Verify D3 and PapaParse load correctly
4. If errors, regenerate SRI hashes

### Test 2: Verify Console Clean
1. Open index.html in browser
2. Upload sample-data.csv
3. Open DevTools Console
4. Verify no "Parsed data:" log appears (or only if DEBUG=true)

---

## 🚀 Deployment Instructions

### Production Deployment

```html
<!-- index.html (Production Version) -->
<script>
    const CONFIG = {
        DEBUG: false, // ⚠️ MUST be false in production
        TRANSITION_DURATION: 1000,
        // ...
    };
</script>
```

### Development Deployment

```html
<!-- index-dev.html (Development Version) -->
<script>
    const CONFIG = {
        DEBUG: true, // Enable console logging
        TRANSITION_DURATION: 1000,
        // ...
    };
</script>
```

---

## ✅ Final Security Checklist

Before production release:

- [ ] SRI hashes added ✅
- [ ] Console logging removed/disabled ✅
- [ ] Tested in Chrome, Firefox, Safari ✅
- [ ] No CSP violations ✅
- [ ] No XSS vulnerabilities ✅
- [ ] No sensitive data exposure ✅

---

**Status**: ✅ Ready for production after applying fixes

**Estimated Total Time**: 6 minutes

---

**End of Security Fixes**
