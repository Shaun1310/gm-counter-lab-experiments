Geiger–Müller Counter Experiments: Plateau, Efficiency and Attenuation
# Geiger–Müller Counter Experiments: Plateau, Efficiency and Attenuation

Lab report for three experiments performed with a GC 602A GM counting
system and an end-window GM detector.

## Experiments

| # | Experiment | Source | Key result |
|---|------------|--------|-----------|
| 1 | GM tube characteristics (plateau) | ¹³⁷Cs | V₀ = 450 V, plateau 360–540 V (180 V), slope 5.86 % / 100 V |
| 2A | Absolute efficiency, gamma | ¹³⁷Cs | 0.03 % |
| 2B | Absolute efficiency, beta | ⁹⁰Sr | 0.36 % |
| 3 | Linear attenuation coefficient | see note | Cu 4.503 cm⁻¹, Pb 0.946 cm⁻¹, Al 4.625 cm⁻¹ |

## Method summary

- **Plateau:** count rate recorded every 30 V for a 30 s preset time;
  V₀ = (V₁ + V₂)/2 and gradient = [(N₂ − N₁)/N₁ × 100] / (V₂ − V₁) × 100.
- **Efficiency:** A = A₀e^(−λt) for the present source activity;
  efficiency = CPS / DPS × 100, with CPS = (Nₛ − N_B)/100.
- **Attenuation:** C(d) = C₀e^(−μd), so ln C vs d is linear with slope −μ.

## Repository structure

​```
├── README.md
├── report/gm_counter_report.pdf
├── data/            # raw counts (CSV)
├── plots/           # plateau and attenuation graphs
└── LICENSE
​```

## Requirements

Python 3, NumPy, Matplotlib (only needed to regenerate the plots).

## License

Released under the MIT License.
