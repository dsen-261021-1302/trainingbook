# Sure Power TrainingBook

**Open it:** https://dsen-261021-1302.github.io/trainingbook/

Training pages for Sure Power technicians. Runs in the browser on iPad, iPhone, Android or laptop, installs like an app, and works offline after the first visit. No sign-in.

## What's here

- `ups101/guide/`: UPS 101 Student Field Guide (workbook + reference, calculators). Answers are saved in the browser on that device only (localStorage key `ups101fg_v1`).
- `ups101/simulator/`: Battery Charging Simulator (DC Plant / Battery Charger / UPS tabs). Illustrative teaching model, not a sizing tool.

## Install (once per device)

- **iPhone / iPad:** open the link in **Safari** → Share → **Add to Home Screen**.
- **Laptop (Chrome or Edge):** install icon at the right of the address bar, or bookmark it.

## Updating

Pages are plain self-contained HTML. After changing one, bump `CACHE` in `sw.js` so installed copies pick up the change.

## Privacy

Public site: generic training content only. No customer names, sites or job data.
