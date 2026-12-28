# Chaldal Analytics — Grocery Price Tracking Engine

Automated price history tracker, category analyzer, and daily price monitoring engine for Chaldal.

---

<!-- launch -->
## 🎬 Launch film

<p align="center">
  <a href="https://ranehal.github.io/CHALdal-analytics/launch.mp4"><img src=".github/media/launch.gif" width="100%" alt="ChaldalTracker launch film, silent preview. Select it to open the full film with sound."></a>
</p>

<p align="center">
  <b><a href="https://ranehal.github.io/CHALdal-analytics/">Open the live dashboard</a></b> ·
  <a href="https://ranehal.github.io/CHALdal-analytics/launch.mp4">Watch the full film with sound</a> (1080p, 21 s) ·
  <a href=".github/media/SPEC.md">Read the film spec</a>
</p>

3,384 rice grains, one for each tracked product. They write the total, line up, and only 23 turn red.

## 🌐 The dashboard

<table>
  <tr>
    <td width="76%"><a href="https://ranehal.github.io/CHALdal-analytics/"><img src=".github/media/launch-desktop.jpg" alt="ChaldalTracker on a desktop screen"></a></td>
    <td width="24%"><a href="https://ranehal.github.io/CHALdal-analytics/"><img src=".github/media/launch-phone.jpg" alt="ChaldalTracker on a phone"></a></td>
  </tr>
</table>

Turmeric and leaf green, large type, categories in a swipe row on phones. It adapts to desktop, tablet and phone.

In the data behind the film (1 August 2026 to 29 November 2026): **3,384** products, **23** with a price that moved, **1** at a real low. A price counts as a low only if it has been at least 3% and ৳1 higher before.

> Chaldal's photo server did not answer on 28 December 2026, so the dashboard shows placeholders where photos belong.

---

## 🛠️ Features & Architecture

- **Automated Price Tracking**: Scrapes live catalog prices and logs historical deltas.
- **Fast Interactive UI**: Clean, responsive frontend with search, filters, and movers panels.
- **Automated GitHub Pipeline**: Continuous scraping and daily snapshot deployments via GitHub Actions & Kaggle orchestrator.

## ⚡ Local Run Instructions

```bash
# Run the scraper entry point
python scraper.py

# Serve dashboard locally
python -m http.server 8000
```
