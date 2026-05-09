# Ossus · TB5 Digital Twin

A production-ready digital twin dashboard for the Ossus TB5 / Vulcan bioelectrochemical MEC reactor. Designed for on-site teams to log readings and compare performance in real time against the validated TB5 lab baseline.

## Live demo

After deploying to GitHub Pages, your URL will be:
```
https://[your-username].github.io/ossus-twin/
```

## What it does

- **Site team enters 6 readings** — current, voltage, H₂ concentration (GC), mixed gas flow rate, electrode SA, and run hours
- **Twin computes FE, SEC, and H₂ rate** from those inputs using Faraday's Law
- **Compares against the nearest TB5 run** at the same current density (weighted average of 3 closest)
- **Flags deviations** — green (±15%), amber warning (±30%), red alarm (>30%)
- **Builds a live trace** over multiple readings showing drift from the TB5 baseline
- **Full run history** with colour-coded performance table
- **Detailed how-to documentation** built into the dashboard

## Deploy in 5 minutes

1. Create a new GitHub repository (Public)
2. Upload `index.html` to the root
3. Go to **Settings → Pages → Source: Deploy from branch → main / (root)**
4. Wait 2–3 minutes — your URL appears at the top of the Pages settings

No build tools, no npm, no dependencies to install. Pure HTML/CSS/JS.

## Add new TB5 baseline runs

Find the `TB5_RUNS` array in the `<script>` section of `index.html`:

```js
const TB5_RUNS = [
  // existing runs...

  // Add new runs here:
  { cd: 24.00, fe: 85.10, sec: 92.30, rate: 1.75 },
];
```

Fields: `cd` = current density (A/m²), `fe` = Faradaic efficiency (%), `sec` = specific energy consumption (kWh/kg H₂), `rate` = H₂ rate (L/hr).

## Adjust alarm thresholds

```js
const WARN_PCT  = 15;   // % deviation → yellow warning
const ALARM_PCT = 30;   // % deviation → red alarm
const SEC_TARGET = 100; // kWh/kg target line on the SEC chart
```

## KPIs computed

| KPI | Formula | TB5 range |
|-----|---------|-----------|
| Faradaic efficiency (FE) | (actual H₂ rate / theoretical from Faraday) × 100 | 59–99% |
| Specific energy (SEC) | (I × V × hrs) / H₂ mass (kg) | 76–154 kWh/kg |
| H₂ rate | mixed gas rate × (H₂ % / 100) | 0.15–2.38 L/hr |
| Current density | I (A) / electrode SA (m²) | 2.7–32.6 A/m² |

## Baseline data

Built from 14 recorded runs across electrodes E1, E2, X1, X1.1, X1.2 on the TB5 / Vulcan system. Best run: #2 (E1, 3A CC, air-stripped CSL) — FE 99.2%, SEC 76.7 kWh/kg.

## Offline use

For air-gapped networks:
1. Download Chart.js: `https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js`
2. Save as `chart.umd.js` next to `index.html`
3. Change the script src: `<script src="chart.umd.js"></script>`
4. Serve from a local HTTP server or USB drive

## File structure

```
ossus-twin/
└── index.html      ← entire dashboard, self-contained
└── README.md       ← this file
```

---

Built for Ossus — green hydrogen from waste feedstocks via bioelectrochemical systems.
