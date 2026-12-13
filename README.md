# Geiger–Müller Counter Experiments: Plateau, Efficiency and Attenuation

Lab report for three experiments performed with a GC 602A GM counting
system and an end-window GM detector.

The full report is in [`gm.pdf`](gm.pdf).

## Experiments

| # | Experiment | Source | Key result |
|---|------------|--------|-----------|
| 1 | GM tube characteristics (plateau) | ¹³⁷Cs | V₀ = 450 V, plateau 360–540 V (180 V), slope 5.86 % / 100 V |
| 2A | Absolute efficiency, gamma | ¹³⁷Cs | 0.03 % |
| 2B | Absolute efficiency, beta | ⁹⁰Sr | 0.36 % |
| 3 | Linear attenuation coefficient | not recorded (see note) | Cu 4.503 cm⁻¹, Pb 0.946 cm⁻¹, Al 4.625 cm⁻¹ |

## Graphs

![GM tube plateau](gm_plateau.png)

![Attenuation in copper, lead and aluminium](gm_attenuation.png)

## Note on the attenuation results

The three coefficients are the slopes of straight-line fits to all five points, but they should not be read as gamma-ray attenuation coefficients:

- For 662 keV gamma rays from ¹³⁷Cs, the expected values are about 1.2 cm⁻¹ for lead, 0.65 cm⁻¹ for copper and 0.2 cm⁻¹ for aluminium. The measured order is different.
- Copper and lead show a large drop at the first absorber, so their points do not lie on a straight line. Without the zero-thickness point, the slopes become 1.93 cm⁻¹ (Cu) and 0.26 cm⁻¹ (Pb).
- A likely explanation is that beta particles were counted as well as gamma rays. The source was not recorded in the report, so this has not been confirmed.

## Method summary

- **Plateau:** count rate recorded every 30 V for a 30 s preset time;
  V₀ = (V₁ + V₂)/2 and gradient = [(N₂ − N₁)/N₁ × 100] / (V₂ − V₁) × 100.
- **Efficiency:** A = A₀e^(−λt) for the present source activity;
  efficiency = CPS / DPS × 100, with CPS = (Nₛ − N_B)/100.
- **Attenuation:** C(d) = C₀e^(−μd), so ln C vs d is linear with slope −μ.

## Repository structure

```
├── README.md
├── gm.pdf
├── gm_plateau.png
├── gm_attenuation.png
└── LICENSE
```

## License

Released under the MIT License.
