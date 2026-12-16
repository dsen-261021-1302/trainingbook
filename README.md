# Sure Power TrainingBook

**Open it:** https://dsen-261021-1302.github.io/trainingbook/

Training pages for Sure Power technicians. Runs in the browser on iPad, iPhone, Android or laptop, installs like an app, and works offline after the first visit. No sign-in.

## What's here

- `ups101/guide/`: UPS 101 Student Field Guide (workbook + reference, calculators). Answers are saved in the browser on that device only (localStorage key `ups101fg_v1`).
- `library/ups/`, `library/battery/`, `library/dc/`: online manual finders (beta). Links to the makers' own documents only; nothing is hosted here.
- Battery Charging Simulator: shown as "Future" on the home page while it is reworked (not published).

## Install (once per device)

- **iPhone / iPad:** open the link in **Safari** → Share → **Add to Home Screen**.
- **Laptop (Chrome or Edge):** install icon at the right of the address bar, or bookmark it.

## Updating

Pages are plain self-contained HTML. After changing one, bump `CACHE` in `sw.js` so installed copies pick up the change.

## Privacy

Public site: generic training content only. No customer names, sites or job data.

## Change log

- **v0.2 · 2026-12-16**: App-style home (lesson tiles, help, What's new). Back and Home on every page. Online manual libraries (beta): 303 UPS, 1,693 battery, 273 DC power links. Simulator taken off the site ("Future"). Field guide v0.2. noindex on all pages.
- **v0.1 · 2026-12-16**: First push: field guide + simulator.
