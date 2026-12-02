# Local Crime | Published Area-Level Records

Huntingdon monthly published totals and Huntingdonshire district quarterly rates. Run `python run.py --test` with Python 3.10+ and open `index.html`. The HTML works offline. `observations.csv` provides the validated metrics and individual source links for Power BI or Tableau.

## Interpretation

These are recorded totals and rates, not an estimate of true prevalence. The Huntingdon local policing area is not the Huntingdonshire district; monthly counts and quarterly per-1,000-rates are separate. No points, incident clocks, routes, patrols or live or causal risk inferences. No intervention dataset was evaluated.

- Across the published October 2025 to September 2026 monthly window, the Huntingdon policing area averaged about 540 recorded incidents per month.
- For quarter ending March 2026, the Huntingdonshire district rate was 13.36 per 1,000 residents, down from 14.56 in the same quarter a year earlier. The Cambridgeshire force rate moved from 18.88 to 19.22.

## Data and reproducibility

The included values are attributed, manually extracted official facts; no synthetic observations or raw individual records. This is a pinned release snapshot, not a live feed. Rebuilds ingest the snapshot reproducibly, validate uniqueness, units and expected coverage, and include an input SHA-256 identifier in the report. Review the source before changing the snapshot. Publisher material is not redistributed.

- [Official source 1](https://www.police.uk/pu/your-area/cambridgeshire-constabulary/huntingdon/?tab=Overview)
- [Official source 2](https://www.police.uk/pu/your-area/cambridgeshire-constabulary/performance/compare-your-area/?tc=Huntingdon_and_Yaxley)

