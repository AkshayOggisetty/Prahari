# ISRO BAH 2026 — Online Idea Submission Form Content
Project: **PRAHARI — The Solar Flare Sentinel** | Challenge 15

Copy-paste the blocks below into the web form. Character limits noted; all are within limit.
Upload `PRAHARI_ISRO_BAH2026_Idea_Submission.pdf` as the deck (1.05 MB, limit 5 MB).

---

## 1. Challenges (dropdown)
**Challenge 15 – Forecasting and/or Nowcasting of Solar Flares using combined Soft and Hard X-ray data from Aditya-L1**

---

## 2. Brief about your Idea  (limit 1024)

PRAHARI ("The Solar Flare Sentinel") is an operational early-warning system that turns Aditya-L1's dual X-ray payloads into actionable flare intelligence. It fuses soft X-ray (SoLEXS) and hard X-ray (HEL1OS) light curves and exploits the Neupert effect — where the hard X-ray impulsive burst precedes the soft X-ray peak — as a physics-based precursor. Two engines run in parallel: a NOWCAST engine that detects and classifies flares in real time (Bayesian online change-point detection) into an auto-generated master catalogue, and a FORECAST engine that uses deep survival analysis to output the probability of a flare in the next N minutes with a calibrated lead time and uncertainty. Cross-mission transfer learning from the 25+ year NOAA GOES archive overcomes Aditya-L1's short record. Explainable (SHAP), CPU-only and air-gap deployable, PRAHARI is judged on operational metrics (TSS/HSS/Brier) — built as a mission-ready tool, not a prototype.

---

## 3. What problem are you trying to solve?  (limit 2000)

Solar flares release sudden bursts of X-ray and energetic radiation that drive severe space-weather events. These threaten ISRO's own assets — INSAT/GSAT geostationary satellites, GNSS/NavIC positioning, HF communications and terrestrial power grids. Operators need to anticipate flares early enough to trigger satellite safe-modes and protective actions.

Current forecasting relies mainly on SDO/HMI magnetograms, which can flag an active region hours ahead but cannot pinpoint flare onset or characterise the radiation-critical impulsive phase. Most X-ray approaches, meanwhile, use a single soft channel with simple thresholds and miss the physics linking the two bands.

The specific problem: build an automated pipeline that (1) NOWCASTS — detects and classifies flares in real time from combined soft (SoLEXS) and hard (HEL1OS) X-ray data into a reliable master catalogue, and (2) FORECASTS — predicts the probability of an imminent flare with a quantifiable lead time, achieving a high true-positive rate and low false-alarm rate across both low- and high-class flares.

Two hard sub-problems must be solved: (a) Aditya-L1's public science archive is short (operational from mid-2024), causing a data cold-start; and (b) significant flares are rare, creating severe class imbalance where naive accuracy is misleading. PRAHARI addresses both — cold-start via cross-mission transfer learning from 25+ years of GOES flares, and imbalance via survival-analysis modelling evaluated on operational skill metrics (TSS/HSS/Brier) instead of accuracy — to deliver trustworthy, explainable, deployable flare warnings that protect national space and ground infrastructure.

---

## 4. Technology Stack being used  (limit 1024)

Data & Heliophysics: Aditya-L1 SoLEXS & HEL1OS Level-1 (ISRO PRADAN/ISSDC), NOAA GOES XRS archive, SunPy, AstroPy, sunkit-spex + CHIANTI, Sherpa (isothermal spectral fitting → temperature, emission measure, hardness ratio).
ML & Forecasting: Python, PyTorch, Temporal Fusion Transformer, deep survival analysis (pycox/lifelines), XGBoost, scikit-learn, Bayesian Online Change-Point Detection for onset nowcasting.
Trust & Evaluation: SHAP (explainability), MAPIE conformal prediction (uncertainty), TSS/HSS/Brier skill scores, reliability & ROC diagrams.
Serving & Ops: FastAPI (inference API), Plotly Dash/Streamlit (live dashboard + alerts), DuckDB/SQLite (catalogue), MLflow (reproducibility), Docker — CPU-only, offline/air-gap deployable.

---

## 5. Is this your first hackathon? If Yes, please share your experience.  (limit 1024)
**>> PERSONALISE THIS — pick one and edit with your real details <<**

If NOT your first:
"No — our team has previously participated in [hackathon/project names], where we built [one line]. That experience taught us to scope tightly, validate data access early, and prioritise a working demo with clear evaluation metrics — exactly how we approached PRAHARI: we confirmed Aditya-L1 SoLEXS/HEL1OS availability on ISRO's PRADAN portal and anchored on operational TSS/HSS/Brier metrics from day one."

If it IS your first:
"Yes — this is our first hackathon. We are approaching it like a professional space-weather team: grounding the solution in published heliophysics (the Neupert effect), using ISRO's own SoLEXS/HEL1OS analysis toolchain, and focusing on a rigorous, deployable, well-evaluated system rather than a rough prototype."
