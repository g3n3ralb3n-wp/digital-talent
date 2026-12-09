# Digital Talent: Synthetic Intelligence Datasets

Two fully synthetic datasets for hackathon prototypes and demonstrations in intelligence analysis, collection management, mission planning, and network analysis.

All people, organizations, places, incidents, devices, and reports are fictional. Nothing here describes a real person, event, or intelligence product. Any "MOCK NATO SECRET" banner in a PDF is a training marker, not a real classification.

## Contents

| Folder | Prefix | Description |
|---|---|---|
| `Notional IED Network Data/` | `atn_synthetic_` | 15 CSV tables linking incidents, devices, components, forensic observations, reports, evidence, claims, and network relationships with full provenance. Start with the README PDF in `READ ME/`. |
| `Notional Intelligence Operation Data/` | `meu_training_` | 20 CSV tables covering missions, courses of action, indicators, intelligence reports, collection assets, tasks, assessments, and doctrine passages. Start with the builder guide PDF in `README/`. |

## Doctrine sources

`meu_training_doctrine_pages.csv` and `meu_training_doctrine_passages.csv` hold excerpts from these publications:

- MCDP 1, *Warfighting* (authoritative doctrine)
- MCDP 2, *Intelligence* (authoritative doctrine)
- MCWP 2-10 (authoritative doctrine)
- `AIOC 1.pdf`: informal course notes, tagged `INDUSTRY_EXPERIENCE`. Context only, not doctrine.

The `source_authority` column marks each row. Columns such as `media_item_rid` are source identifiers from the platform that generated the data and have no meaning outside it.

## Loading

```python
import pandas as pd
incidents = pd.read_csv("Notional IED Network Data/Data/atn_synthetic_incidents.csv")
```

## License

[CC BY 4.0](LICENSE). Credit the repository when you reuse the data.
