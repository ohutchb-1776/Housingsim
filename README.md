# Portland Housing Lab

Two independent models of housing in Portland, Maine, on one site:

- **Rent and displacement simulator** (`simulator/`): an interactive Monte Carlo simulation of rents, rent burden, displacement and gentrification in five neighborhoods under five housing policies, plus one you design yourself. It runs entirely in the browser.
- **The line that doesn't move** (`lvt/`): findings from a revenue-neutral split-rate land value tax modeled on every parcel of the FY26 tax roll with the [LVTShift](https://github.com/gregmiller00/LVTShift) toolkit.

**Live site:** https://ohutchb-1776.github.io/Housingsim/

> The simulator's starting inputs are illustrative assumptions, not verified Portland data.

## What the simulator does

Each simulated future runs 20 years (adjustable). It draws:

- **7 uncertain market parameters** per run, from triangular distributions. These include how strongly rents respond to shortages, how much demand falls when rents rise, and how well tenant protections work.
- **Random events every year:** recessions (a two-state Markov chain), citywide and local demand shocks, wage shocks, rent shocks, and binomial displacement draws.

Each year it models demand, incomes (with spread inside each income group), construction (with a 2-year pipeline), displacement, landlord income screening for new renters, and rents. The simulator's **How it works** section has every equation.

Run #k uses the same random numbers under every policy (common random numbers), so policy comparisons aren't driven by luck. Any seed gives the same results every time.

## Site sections

| Simulator section | What it shows |
|---|---|
| Results | Policy scorecards, fan charts with individual runs, rent vs. displacement trade-off, income makeup over time, neighborhood heatmaps, distributions, CSV download |
| How it works | Monte Carlo explained, both kinds of uncertainty, the full equation set (steps A–H), and the statistics used |
| Inside one run | Every random draw behind any single simulated future, year by year |
| Sensitivity | Tornado chart (Spearman rank correlation) of which unknowns drive outcomes |
| Convergence | Running average with a 95% confidence band, showing whether there are enough runs |
| Inputs | Editable neighborhood and income tables |

## Files

```
index.html             overview page; its chart runs the simulator live
assets/lab.css         shared civic styles (masthead, tabs, sideboxes, footer), matching Portland Problems
assets/mark.svg        site icon
simulator/index.html   simulator layout and methodology text
simulator/css/         simulator styling
simulator/js/rng.js    seeded random numbers (xoshiro128**, inverse-CDF normal, binomial, triangular)
simulator/js/model.js  the simulation engine
simulator/js/charts.js Plotly charts, colored from the shared theme
simulator/js/app.js    controls and rendering
lvt/index.html         land value tax findings (self-contained data and charts)
python/                standalone Python version of the simulator
.nojekyll              tells GitHub Pages to serve files as-is
```

The site is styled as a companion to [Portland Problems](https://ohutchb-1776.github.io/PortlandProblems/) and shares its look.

## Run it locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed for the Plotly and KaTeX CDNs.
