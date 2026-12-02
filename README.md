# Data Science Portfolio — HE YING (MC631173)

CISC7204 Data Science and Data Visualization · 2026/2027 Semester 1.

**Live site:** https://heying4002.github.io/data-science-portfolio/

This repository is the source of my personal data science portfolio website. It is a single
static page, published with GitHub Pages from the repository root.

## Contents

| Path | What it is |
| --- | --- |
| `index.html` | The portfolio page: About, Technical Skills, Project Showcase, Reflection, Links |
| `assets/` | Figures used on the page, taken from the semester project analysis |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## What the portfolio presents

1. **Semester project (CISC7204 Class A, Team 05) — Crime and House Prices in London Boroughs.**
   A 2016–2018 cross-section of 32 London boroughs built from Housing in London and MPS recorded
   crime data. The rank correlation between crime rate and average price is positive
   (Spearman ρ = 0.47), the opposite of the common-sense expectation, and the report explains why:
   earnings move with both variables, the sign depends on the crime denominator, and inner and
   outer London behave differently.
   Repository: https://github.com/heying4002/cisc7204-semester-project
2. **Assignment 01 individual project — Wage Determinants by Age, Sex, Education and Occupation.**
   An exploratory OLS analysis of IPUMS USA CPS-ASEC and ACS microdata.
   Repository: https://github.com/heying4002/data-science-project
3. **Assignment 01 and 02 guided labs (Modules 01–05).**
   Jupyter notebooks with executed output, together with screenshots and zipped project spaces.
   Repository: https://github.com/heying4002/CISC7204-MC631173-2026GitHub

## Running it locally

The site is plain HTML and needs no build step. Open `index.html` in a browser, or serve the
folder locally:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Data sources and attribution

The semester project uses public London Datastore tables released under the UK Open Government
Licence — *Housing in London* (house prices, earnings, population, jobs) and *MPS Recorded Crime:
Geographic Breakdown* (recorded offences). The wage analysis uses IPUMS USA CPS-ASEC and ACS
extracts, which must be obtained directly from IPUMS USA under its terms of use.

The semester project was produced by CISC7204 Class A Team 05
(FAN ZI QIAN MC635822 · WONG SI IEONG MC632743 · HE YING MC631173 · LI LU SHI MC639271 ·
WANG WEI CHENG MC644348 · LI SI WEI MC638482). This portfolio page and repository are maintained
by HE YING individually.

---

HE YING · MC631173 · CISC7204 · 2026/2027 Semester 1
