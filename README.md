# WASP-4b Exoplanet Characterisation

Transit photometry and radial velocity analysis of the hot Jupiter **WASP-4b**, using TESS space photometry and ground-based CORALIE spectroscopy.

Originally developed as a computational astrophysics assignment, shared openly for students and researchers working with exoplanet data.

---

## What this does

- Loads and quality-filters a TESS PDCSAP light curve (FITS format)
- Cleans stellar activity and normalises the flux using a spline filter
- Extracts individual transit windows and fits each one with a batman transit model
- Runs a global MCMC analysis with PyTransit to get posterior distributions of all transit parameters
- Phase-folds and fits the CORALIE radial velocity data with a Keplerian orbit model using RadVel

---

## Repository structure

```
wasp4b-transit-rv-analysis/
│
├── wasp4b_transit_rv_analysis.ipynb   # Main analysis notebook
├── cleanlc.py                         # Light curve cleaning utility (Barros 2019)
│
├── data/
│   ├── tess2018234235059-s0002-0000000402026209-0121-s_lc.fits   # TESS light curve
│   └── wasp-4_COR_Pub-2008.rdb                                   # CORALIE RV data
│
├── results/                           # Output plots saved here by the notebook
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Requirements

- Python 3.8+
- astropy
- numpy
- matplotlib
- scipy
- batman-package
- radvel
- pytransit
- corner

Install everything with:

```bash
pip install -r requirements.txt
```

---

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/wasp4b-transit-rv-analysis.git
cd wasp4b-transit-rv-analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook wasp4b_transit_rv_analysis.ipynb
```

All data files are loaded from `data/` using relative paths — no configuration needed.

---

## Data files

| File | Description |
|---|---|
| `tess2018234235059-..._lc.fits` | TESS Sector 2 PDCSAP light curve of WASP-4 (TIC 402026209) |
| `wasp-4_COR_Pub-2008.rdb` | CORALIE radial velocities from Pont et al. (2008) |

---

## Scientific background

**WASP-4b** is a hot Jupiter discovered by Wilson et al. (2008). It orbits a G7V star with a period of ~1.338 days, making it one of the shortest-period hot Jupiters known at the time of discovery.

This analysis uses three complementary methods:

**batman** fits a parametric transit model (Mandel & Agol 2002) to each transit window individually, giving a quick check on parameter consistency across epochs.

**PyTransit** fits a global model to the full light curve via MCMC, yielding properly marginalised posterior distributions for all parameters including stellar density, radius ratio, and limb darkening.

**RadVel** fits a Keplerian orbit to the phase-folded RV data, recovering the semi-amplitude K and confirming the planetary mass scale.

### References
- Wilson et al. (2008), *ApJL* 675, L113 — discovery
- Pont et al. (2008), *A&A* 476, L13 — radial velocities
- Kreidberg (2015), *PASP* 127, 1161 — batman
- NASA Exoplanet Archive: https://exoplanetarchive.ipac.caltech.edu/overview/WASP-4%20b

---

## License

MIT — see [LICENSE](LICENSE) for details.
