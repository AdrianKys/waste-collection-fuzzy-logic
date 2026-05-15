# Optimisation of Waste Management Using Fuzzy Logic
## Optimalizácia odpadového hospodárstva pomocou fuzzy logiky

**Master's Thesis | Diplomová práca**  
Faculty of Mathematics, Physics and Informatics, Comenius University Bratislava  
Fakulta matematiky, fyziky a informatiky, Univerzita Komenského v Bratislave

**Supervisor | Školiteľ:** doc. RNDr. Dušan Guller, PhD.

---

## 🇬🇧 Project Description

This thesis proposes a **Mamdani Fuzzy Inference System (FIS)** for demand-driven prioritisation of urban waste collection in mid-scale Central European municipalities. Rather than following fixed collection schedules, the system assigns a continuous priority score (0–100) to each waste bin based on three real-time sensor inputs: fill level, ambient temperature, and days since last collection.

The model is evaluated against a threshold-based baseline (collect if fill ≥ 85%) across four simulation scenarios representing different urban operating conditions. Performance is measured using efficiency-normalised metrics — kilometres per tonne collected and CO₂ per tonne collected — rather than absolute route distance, ensuring a fair comparison between systems that may travel different total distances while collecting different quantities of genuinely urgent waste.

**Key features:**
- 3-input Mamdani FIS with 48 IF-THEN rules
- 4-zone synthetic city model (City Centre, Inner/Outer Residential, Commercial)
- 4 simulation scenarios × 10 runs each for statistical robustness
- 8 evaluation metrics including km/tonne and CO₂/tonne
- Nearest Neighbor routing with shift capacity enforcement
- Day-of-week and public holiday fill rate multipliers

**Implementation:** Python (scikit-fuzzy, numpy, matplotlib)

---

## 🇸🇰 Popis projektu

Táto diplomová práca navrhuje **Mamdaniho fuzzy inferenčný systém (FIS)** pre dopytom riadené stanovenie priority zberu komunálneho odpadu v stredoeurópskych mestách. Namiesto pevných harmonogramov zberu systém priradí každému košu priebežné prioritné skóre (0–100) na základe troch vstupov zo senzorov v reálnom čase: úrovne naplnenia, okolitej teploty a počtu dní od posledného zberu.

Model je porovnávaný s prahovým systémom (zber ak naplnenie ≥ 85%) v štyroch simulačných scenároch reprezentujúcich rôzne prevádzkové podmienky v mestskom prostredí. Výkonnosť sa meria pomocou normalizovaných metrík efektívnosti — kilometre na tonu zozbieraného odpadu a CO₂ na tonu — čo zaručuje spravodlivé porovnanie medzi systémami.

**Implementácia:** Python (scikit-fuzzy, numpy, matplotlib)

---

## 📁 Repository Structure

```
├── README.md
├── docs/
│   ├── chapters/          # Draft chapters (PDF)
│   │   ├── chapter_1_introduction.pdf
│   │   ├── chapter_2_theoretical_background.pdf
│   │   └── chapter_3_problem_analysis.pdf
│   └── presentation/      # Progress presentation
│       └── thesis_progress.pptx
├── src/                   # Python implementation (in progress)
│   ├── models/
│   │   ├── container.py   # Container class + ContainerType enum
│   │   ├── fis.py         # MamdaniFIS class
│   │   └── router.py      # Router + Route classes
│   ├── simulation/
│   │   ├── city_generator.py   # CityGenerator with draw_city()
│   │   ├── simulator.py        # Simulator class
│   │   └── metrics.py          # MetricsCalculator class
│   └── baseline/
│       └── threshold.py        # ThresholdBaseline (Scenario B)
└── bibliography/
    └── literatura.bib     # BibTeX references
```

---

## 🎯 Research Questions

**Primary RQ:**  
Can a Mamdani fuzzy inference system provide a more effective and operationally interpretable prioritisation mechanism for urban waste collection compared to threshold-based scheduling in mid-scale Central European municipalities?

**Supporting questions:**
- **RQ1:** Which input variables exert the greatest influence on collection priority output?
- **RQ2:** By how much does fuzzy-prioritised routing improve efficiency metrics vs. threshold baseline?
- **RQ3:** Is the system stable under membership function parameter perturbation?

---

## 📅 Task Calendar

### ✅ Completed

| Date | Task |
|------|------|
| Feb 2025 | Topic selection and initial literature review |
| Mar 2025 | Chapter 1 — Introduction (motivation, RQ, scope) |
| Mar 2025 | Chapter 2 — Theoretical Background (Smart Waste, IoT, VRP, Fuzzy Logic, Mamdani FIS) |
| Apr 2025 | Chapter 3 — Problem Analysis & Methodology |
| Apr 2025 | FIS model design: 3 inputs, 48-rule base, output variable |
| Apr 2025 | 4-zone city spatial model + travel distance model |
| Apr 2025 | 8 evaluation metrics defined (incl. km/tonne, CO₂/tonne) |
| Apr 2025 | All 14 Python classes designed |
| May 2025 | Progress presentation prepared |

### 🔄 In Progress

| Target Date | Task |
|-------------|------|
| Jun 2025 | Chapter 4 — Model Design & Implementation (Python code) |
| Jun 2025 | MF parameterisation + control surface visualisations |
| Jun 2025 | CityGenerator with draw_city() visualisation |
| Jun 2025 | Nearest Neighbor router + shift capacity enforcement |

### 📋 Planned

| Target Date | Task |
|-------------|------|
| Jul 2025 | Chapter 5 — Simulation & Evaluation (4 scenarios × 10 runs) |
| Jul 2025 | Sensitivity analysis on MF parameters |
| Aug 2025 | Chapter 6 — Discussion & Practical Implications |
| Aug 2025 | Chapter 7 — Conclusion |
| Sep 2025 | Final revisions + submission |

---

## 📚 Key References

1. **Zadeh, L.A.** (1965). Fuzzy sets. *Information and Control*, 8(3), 338–353.
2. **Mamdani, E.H. & Assilian, S.** (1975). An experiment in linguistic synthesis with a fuzzy logic controller. *IJMMS*, 7(1), 1–13.
3. **Tirkolaee, E.B. et al.** (2019). Multi-trip VRP with time windows in urban waste collection. *Waste Management & Research*, 37(1).
4. **Waste Management 2.0** (2024). Leveraging IoT for eco-friendly smart city solution. *PLOS ONE*.
5. **Brouwer, Y. et al.** (2023). Comparison of waste bin monitoring approaches. *Waste Management & Research*, 41(10).

Full bibliography available in [`bibliography/literatura.bib`](bibliography/literatura.bib)

---

## 🔧 Setup (coming with Chapter 4)

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
pip install scikit-fuzzy numpy matplotlib
python src/simulation/city_generator.py
```

---

## 📬 Contact

**Student:** [Your Name]  
**Email:** [your.email@uniba.sk]  
**Supervisor:** doc. RNDr. Dušan Guller, PhD. — [guller@fmph.uniba.sk](mailto:guller@fmph.uniba.sk)  
**Institution:** FMFI UK Bratislava
