# 🧍 Gyroscope Balance Analysis — Phyphox

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Codieye/phyphox-balance-analysis/blob/main/phyphox_balance.ipynb)

> Quantitative postural stability assessment from smartphone gyroscope data recorded with the [Phyphox](https://phyphox.org/) app.

**Author:** Cheikhou Ousmane Dieye — JUNIA Ingénierie Médicale et Santé

---

## Overview

| Step | Detail |
|------|--------|
| **Input** | Phyphox Excel export (time + gyroscope X axis) |
| **Method** | Trapezoid integration of angular velocity → inclination angle |
| **Scoring** | Equilibrium zone ±3°, valid period ≥ 30 s, minimum 2 periods |
| **Output** | Pass/Partial/Fail + 3-panel visualization per subject |

## Clinical Context

Balance assessment is used in physiotherapy, neurology, and sports medicine. This notebook automates a **modified Romberg-inspired test** using only a smartphone:

1. Subject places phone on their body during the test
2. Phyphox records angular velocity (gyroscope X axis, rad/s)
3. We integrate velocity → cumulative inclination angle
4. We classify: **Réussi** / **Réussi à moitié** / **Échoué**

## Scoring Criteria

```
Equilibrium zone : ±3° from baseline
Valid period     : continuous equilibrium ≥ 30 seconds
PASS             : ≥ 2 valid periods
PARTIAL          : exactly 1 valid period
FAIL             : 0 valid periods
```

## Key Code

```python
def compute_inclination(df):
    dt = df['Time_s'].shift(-1) - df['Time_s']
    avg_w = (df['GyroX_rad_s'] + df['GyroX_rad_s'].shift(-1)) / 2
    df['DeltaAngle_rad'] = -(avg_w * dt)
    df['Angle_rad']  = df['DeltaAngle_rad'].cumsum()
    df['Incl_deg']   = -(df['Angle_rad'] * 180 / np.pi)
    df['Incl_deg']  -= df['Incl_deg'].iloc[0]   # baseline correction
    return df
```

## Usage

1. Install [Phyphox](https://phyphox.org/) on your smartphone
2. Record a balance test (gyroscope experiment, X axis)
3. Export as Excel (`.xlsx`)
4. Open the notebook in Colab and upload your file(s)
5. Results are printed and saved as PNG + CSV

## Repository Structure

```
phyphox-balance-analysis/
├── phyphox_balance.ipynb   # Main analysis notebook
└── README.md
```

## Requirements

```
pandas
numpy
matplotlib
openpyxl   # for reading Phyphox Excel exports
```

---

*Part of the [Codieye](https://github.com/Codieye) ML & medical imaging portfolio.*
