# SPI Inspector — PWA Deployment Guide

## Files in this package
```
spi-inspector/
├── index.html      ← Main app
├── manifest.json   ← PWA manifest
├── sw.js           ← Service worker (offline support)
└── README.md       ← This file
```

## How to Deploy

### Option A — Local (simplest)
Just open `index.html` in Chrome on your PC or Android device.  
For full PWA features (install + offline), serve over HTTPS or localhost.

### Option B — Deploy on Netlify (free, HTTPS)
1. Go to https://app.netlify.com/drop
2. Drag the entire `spi-inspector/` folder into the browser
3. Netlify gives you a live HTTPS URL instantly
4. Open on your phone → Chrome menu → "Add to Home Screen"

### Option C — GitHub Pages (free, HTTPS)
1. Create a GitHub repo
2. Upload all 3 files into it
3. Go to Settings → Pages → Deploy from main branch
4. Access at: https://your-username.github.io/repo-name/

---

## App Features

| Feature | Description |
|---|---|
| 📷 Camera | Tap CAMERA button per row — uses rear camera |
| ⬆ Upload | Tap UPLOAD to pick existing photos |
| 🏷 Logo | Tap the top-left logo box to upload your company logo |
| 📐 SPI Reference | Upload your reference SPI measurement image in Job Info |
| 💾 Save | Auto-saves to browser localStorage (persists between sessions) |
| 📊 Export CSV | Downloads a CSV report with all 25 rows |
| 🖨 Print | Prints the current inspection report |
| 🗑 Clear | Wipes all data and starts fresh |

## SPI Specification Setup
- Set **Min SPI** and **Max SPI** in the Specification section
- The app auto-calculates PASS / FAIL for each row
- Summary bar updates in real-time

## 25 Operation Rows
Each row has:
1. Step number (01–25)
2. Operation name (type in English)
3. Photo thumbnail (camera or upload)
4. Stitch type selector (ISO 301, 401, 504, 516, 101, 602, or custom)
5. SPI count input
6. Auto-calculated PASS/FAIL status

---
*SPI Inspector v1.0 — Built for garment quality control*
