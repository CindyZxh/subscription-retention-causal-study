# Retention Offers in the Cancel Flow

**Does offering a downgrade to the ad-supported tier actually pay off?**
A two-layer causal study of a mid-tier premium SVOD platform.

> **Headline result:** the offer cuts 3-month churn by **16.7 pp (−29.8%)** — yet the policy
> erodes itself. As users learn that clicking "cancel" earns a discount, cancel-flow entry rises
> **+43.3%**, incrementality decays from **47.4% → 22.4%**, below the **44.5%** break-even line,
> and the net effect flips from **+$7.5k** to **−$80k per 1,000 offers**.

*SE_POL 419 final project (Group 4), Northwestern University — Fall 2026.*
*Team: Yiling Long · Jiayang Zhou · Ruoxi Li · Yanqi Wu · Xinhui Zong.*

---

## The question

A streaming platform's cancel flow is its last chance to reach a leaving subscriber. When a user
clicks "cancel", should the platform offer a downgrade to its cheaper ad-supported tier instead of
letting them go? Three questions define the policy test:

| # | Question | Identified by |
|---|---|---|
| 1 | How much does the offer lower churn? | Individual-level RCT |
| 2 | How many acceptances are *genuine* saves (incrementality)? | RCT, short run |
| 3 | Once the rule is public, who is *induced* to enter the cancel flow? | Staggered-rollout DiD |

Question 3 is the heart of the project: randomization happens **inside** the cancel flow, so the
experiment is blind to strategic entry — a Lucas-critique / general-equilibrium boundary that the
second design layer exists to cross.

## Design

**Two layers, two causal margins** on a simulated panel of **24,000 users × 30 months × 20 regions**:

1. **Individual RCT** — users entering the cancel flow are randomized 50/50 into offer vs. no offer,
   identifying the offer's effect on 3-month churn (internal validity).
2. **Staggered regional rollout** — the policy goes live in waves (months 15 / 19 / 23, with 5
   never-treated regions), identifying policy-induced entry via two-way fixed-effects DiD
   (external validity).

All parameters are calibrated to public anchors (Netflix's US price card, Antenna churn benchmarks,
eMarketer ad-ARPU estimates). Because the data-generating process is known, the methods can be
audited: a Berry-style share regression recovers the embedded price coefficient
(**α̂ = 0.100 vs. a true 0.105**).

## Results

| Finding | Estimate |
|---|---|
| ATE on 3-month churn (RCT) | **−16.7 pp** (56.0% → 39.3%), 95% CI [−20.4, −13.0] |
| Robustness | effect barely moves with full controls (−15.9 pp) |
| Survival models | KM gap +16.7 pp at month 3 · Cox **HR 0.784** · Log-Normal AFT **time ratio 1.70×** — three frameworks, one story |
| PH assumption | violated by design: HR 0.68 (months 1–3) → 1.76 (months 4+); rescued users sit on the higher-churn ad tier |
| Incrementality | **27.8%** of acceptances are true saves; decays 47.4% → 24.2% → 22.4% over the rollout |
| Induced entry (DiD) | cancel-flow entry **+1.37 pp (+43.3%)**, p = 2.2e−08; ~29% of steady-state entries are policy-induced |
| Break-even | closed form: inc\* = 1 − (p_ads + AdARPU)·L_ads / (p_std·L_std) = **44.5%** |
| Net effect | **+$7,486** per 1,000 offers at launch → **−$80,099** at steady state |

**Bottom line:** the offer works — and teaches users to game it. Retention offers must stay
unpredictable, trigger on behavioral signals rather than cancel clicks, and be monitored through
cancel-flow entry rates, the leading indicator of gaming.

## Repository layout

```
├── Final_Project_Notebook.ipynb   # full pipeline: DGP → joins → marketplace → RCT → survival → DiD → net effect (43 cells)
├── data/                          # synthetic panel: conversion, pricing, transactions, retention
│                                  # (cancel_log_SIMULATION_ONLY.csv = hidden ground truth, used for validation only)
├── figures/                       # fig01–fig12, as used in the deck
└── slides/Group4_Slides.pdf       # final presentation (17 slides + 10 appendix)
```

## Reproduce

```bash
pip install pandas numpy matplotlib statsmodels scipy
jupyter nbconvert --to notebook --execute Final_Project_Notebook.ipynb
```

Seed 419; a full run takes ~1–2 minutes and reproduces every number above.

## Methods used

Randomized experiment (A/B) · Kaplan–Meier, Cox PH, and AFT survival models · Berry-style share
regression / demand elasticities · staggered-rollout two-way fixed-effects DiD · Markov-chain
lifetime value · break-even and sensitivity analysis.

---

*All data are synthetic. No real user data appears anywhere in this repository.*
