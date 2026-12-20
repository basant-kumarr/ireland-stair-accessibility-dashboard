# The Rising Step — Households with physical-activity difficulty in Ireland (2022–2050)

<p align="center">
  <img src="docs/images/hero.webp" width="100%" alt="Housing Accessibility: client consultancy for Age Friendly Ireland. Households affected projected from 16.94 percent in 2022 to 22.35 percent in 2050. Artwork from the portfolio.">
</p>

A live, interactive dashboard projecting how many Irish households will contain at least one
person with difficulty in basic physical activities (walking, climbing stairs, reaching, lifting or
carrying: CSO Census question Q15(c)), from 2022 through 2050. The measure is broader than stairs alone.

**Live dashboard:** [basant-kumarr.github.io/ireland-stair-accessibility-dashboard](https://basant-kumarr.github.io/ireland-stair-accessibility-dashboard/) (GitHub Pages, published from `main`)

**Case study:** [basant-kumar.netlify.app/age-friendly-ireland.html](https://basant-kumar.netlify.app/age-friendly-ireland.html)

**Full project write-up** (client brief, method, policy benchmarking and recommendations): [housing-accessibility-ireland](https://github.com/basant-kumarr/housing-accessibility-ireland)

<p align="center">
  <img src="docs/images/dashboard.webp" width="100%" alt="Screenshot of The Rising Step dashboard. Headline: by 2050, more than one in five Irish households are projected to include someone with difficulty in basic physical activities such as walking or climbing stairs. Key figures: 22.35 percent of households by 2050, 349,155 people in Census 2022, and 16.94 percent of households in 2022 (modelled), with a bar chart rising from 16.94 percent in 2022 to 22.35 percent in 2050.">
</p>

## Project context

Built as part of a four-person MSc Business Analytics team consultancy project for
**Age Friendly Ireland** (Maynooth University). The projection model, its results and the
recommendations are the team's work; this dashboard publishes the team's results. The client asked for a defensible estimate of the share of Irish
households likely to face stair, walking, reaching, lifting or carrying difficulty (CSO Q15(c)),
with projections to 2030, 2040, and 2050.

## Key findings

- Household share affected rises from **16.94% (2022, modelled from Census counts)** to **22.35% (2050, projected)**
- People affected: **349,155** in Census 2022. Projected counts of people are held back until reconciled with the original coursework data.
- Adults aged **65+** account for nearly all of the projected growth
- Older women show consistently higher reported prevalence than older men across every age band

## Method

A prevalence × projection model: age-and-sex disability rates from Census 2022 (CSO Statistic
F4006) are held constant and applied forward to official population projections (CSO Statistic
PEC19, Method M2) — the same family of approach used in Sullivan-method disability and
long-term-care planning across Europe.

This was chosen over:
- **Time-series forecasting (ARIMA/ETS)** — Ireland's Q15(c) wording is too recent to support a
  reliable historical series.
- **Dynamic microsimulation** — would need individual-level onset/recovery transition data that
  doesn't yet exist matched to Census wording in Ireland.

Full methodology, assumptions, and limitations are documented inside the dashboard itself
(sections 02 and 05).

## Data sources

- CSO Census of Population 2022
- CSO F4006 — Disability by age and sex
- CSO PEC19 — Population Projections (Method M2)

[cso.ie — Summary Results](https://www.cso.ie/en/releasesandpublications/ep/p-cpsr/censusofpopulation2022-summaryresults/healthdisabilitycaringandvolunteering/)

## Tech

Single-file HTML/CSS/vanilla JavaScript. Charts are hand-built inline SVG (no external chart
library) for zero dependency risk. No build step — `index.html` is the entire app.

## Limitations

- Household shares are modelled, not observed: each person is treated as equally likely to be affected, with a fixed household-size mix. Older people, who account for most of the difficulty, tend to live in smaller households.
- The 2022 rate uses the projection series' 2022 population (5,183,966) rather than the Census count (5,149,139); this moves the 2022 household share by about 0.1 percentage points.
- Does not model future medical or assistive-technology advances
- Does not account for migration-related shifts in disability prevalence
- Household composition is held constant at the 2022 distribution
- No county-level breakdown — CSO disability prevalence data is not available at that
  geographic resolution, so one wasn't fabricated

## Published by

**Basant Kumar** — MSc Business Analytics, Maynooth University (dashboard publication; the model and results are team work) ·
[Portfolio](https://basant-kumar.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/basantsingh-/) · [GitHub](https://github.com/basant-kumarr)
