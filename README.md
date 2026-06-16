# AdPulse AI — Ad Fatigue Analytics Dashboard

> **Measure Ad Fatigue Before Users Stop Watching**

A boardroom-ready analytics proof-of-concept for JioHotstar that visualises ad fatigue, calculates a real-time Fatigue Score, and recommends smarter ad delivery strategies.

![Dashboard preview](https://img.shields.io/badge/Status-Live%20Demo-brightgreen) ![Single File](https://img.shields.io/badge/Build-Zero%20Dependencies-blue) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 🚀 Quick Start

**No install needed. Just open the file.**

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/adpulse-ai.git
cd adpulse-ai

# Open in browser (any of these work)
open index.html                    # macOS
start index.html                   # Windows
xdg-open index.html                # Linux
```

Or serve it locally for a proper URL:

```bash
# Python (built-in)
python3 -m http.server 8080
# → http://localhost:8080

# Node (npx, no install)
npx serve .
# → http://localhost:3000
```

---

## 📋 Features

| Page | What it shows |
|------|--------------|
| **Dashboard** | KPI cards, fatigue distribution, drop-off trends, most-repeated ads, content radar chart |
| **Viewer Analysis** | Filterable table of 1,000 mock viewers with fatigue scores and risk levels |
| **Fatigue Engine** | Interactive sliders to calculate a real-time Fatigue Score with breakdown and recommendation |
| **Impact Simulator** | Business impact calculator — revenue retained, watch time, completion rate, advertiser ROI |
| **Insights** | AI-style executive insight cards and the full problem → action narrative |

---

## 🧮 Fatigue Score Formula

```
Fatigue Score =
  40% × Repeat Exposure Rate
+ 25% × Session Length Factor
+ 20% × Skip Rate
+ 15% × Completion Decline
× Content Type Multiplier (IPL 1.2× → Kids 0.75×)
```

**Score bands:**
- 0–30 → Low Risk → Standard delivery
- 31–70 → Medium Risk → Rotate creatives, reduce repeats
- 71–100 → High Risk → Switch category, reduce frequency, insert interactive ad

---

## 🗂 Project Structure

```
adpulse-ai/
└── index.html    ← entire app, one file, ~600 lines
```

Everything runs client-side. No server, no database, no build step.

**Dependencies loaded via CDN (no npm needed):**
- [Chart.js 4.4.1](https://www.chartjs.org/) — all charts

---

## 🎨 Design

- White background, Jio red (`#E5001A`) accents, dark text
- Inspired by Netflix analytics, YouTube Studio, Adobe Analytics
- Responsive sidebar navigation
- Works on desktop and tablet

---

## 🚀 Deploy Anywhere

**GitHub Pages (free, instant):**
1. Push this repo to GitHub
2. Go to Settings → Pages → Source: `main` branch, `/ (root)`
3. Your dashboard is live at `https://YOUR_USERNAME.github.io/adpulse-ai`

**Netlify (drag & drop):**
1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag the `index.html` file onto the page
3. Get a live URL instantly

**Vercel:**
```bash
npx vercel --name adpulse-ai
```

---

## 📌 Context

This is a **proof-of-concept prototype** built to demonstrate how ad fatigue can be detected and managed during OTT streaming sessions. It does not connect to a real ad-serving system. All data is randomly generated in the browser on each load.

**Business problem it addresses:**
Current ad-serving systems optimise for impressions, reach, and completion — but not for viewer irritation, psychological fatigue, or repetitive exposure. This leads to session drop-offs, reduced engagement, banner blindness, and lower advertiser effectiveness.

---

## 📄 License

MIT — use freely for demos, portfolios, and pitches.
