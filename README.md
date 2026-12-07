# CCII-Based MIMO Filter in 180 nm CMOS (Cadence Virtuoso / Spectre)

Transistor-level second-generation current conveyor (CCII) used in a voltage-mode MIMO filter, simulated under a single 1.8 V supply (IBIAS = 50 µA, VBIAS = 0.6 V).

**Authors:** Ishan Singh, Vivaan Bagga, Utkarsh Rai · **Advisor:** Dr. Shashi Tiwari · Dept. of ECE, IIIT Naya Raipur

> **How to read the figures.** Each result has a **Cadence screenshot** (real tool output) and, below it, a **graph from `scripts/make_plots.py`**. If no exported CSV exists in `results/`, that graph is a *dummy* analytical curve stamped "PLACEHOLDER - NOT SPECTRE DATA". Export your CSVs to replace it with real data. The Fig. 3 (MIMO filter schematic) image is still a red placeholder until the screenshot is added.

## Key results (from the paper)

| Metric | Value |
|---|---|
| Technology / supply | 180 nm CMOS / 1.8 V single |
| β = VX/VY (at VY = 600 mV) | 0.9938 (E_V = 0.62 %) |
| Current-branch difference | ≈ 0.75 % (29.814 µA vs 30.039 µA) |
| f0 LPF / HPF (hand calc) | ≈ 15.9 kHz / ≈ 10.2 kHz |
| Status | LPF, HPF, R5 sweep done; BPF, power, corners, Monte Carlo pending |

## Results

### 1. CCII schematic
![CCII schematic](screenshots/fig1_ccii_schematic.png)

### 2. DC voltage tracking
![DC screenshot](screenshots/fig2_dc_tracking.png)
![DC graph](plots/dc_tracking.png)

### 3. MIMO filter schematic
![MIMO schematic](screenshots/fig3_mimo_schematic.png)

### 4. Low-pass response (Port 2 → Port 5)
![LPF screenshot](screenshots/fig4_lpf_ac.png)
![LPF graph](plots/lpf_ac.png)

### 5. High-pass response (Port 1 → Port 3)
![HPF screenshot](screenshots/fig5_hpf_ac.png)
![HPF graph](plots/hpf_ac.png)

### 6. R5 sweep (5 / 10 / 20 kΩ)
![R5 screenshot](screenshots/fig6_r5_sweep.png)
![R5 graph](plots/r5_sweep.png)

## Reproducing the plots
```bash
pip install -r requirements.txt
python scripts/make_plots.py --screenshots   # first time: placeholder screenshots for missing files
python scripts/make_plots.py                 # regenerate graphs (uses results/*.csv when present)
```

## Limitations / known issues
- β is measured at a single bias point (VY = 600 mV); no input-range sweep yet.
- α (Iz/Ix) is not yet extracted directly; the 0.75 % figure compares two branch currents.
- Hand-calculated f0 values are not yet cross-checked against Spectre −3 dB points; Q not computed.
- No corner (TT/SS/FF), temperature, Monte Carlo, or power results yet. BPF is pending.
- Prior work (Horng) covers current-mode universal filters, so it is not a like-for-like comparison.

## Repository layout
`screenshots/` Virtuoso screenshots · `plots/` generated graphs · `results/` exported CSVs · `netlists/` Spectre decks · `schematics/` · `docs/` derivations · `scripts/`

**180 nm PDK: not included** (foundry-restricted).

## License
MIT (see `LICENSE`). Get co-author/advisor approval before adding the paper PDF.
# ccii-mimo-filter-180nm
