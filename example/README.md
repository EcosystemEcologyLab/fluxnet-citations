# Example dataset

This directory contains a small worked example you can run without downloading
any FLUXNET data.

## Files

| File | Description |
|---|---|
| `example_manifest.csv` | 10-site subset of a real shuttle manifest, frozen 2026-06-01 |
| `example_sites.csv` | One-column CSV listing all 10 site IDs (demonstrates the subset input) |
| `output/` | Created when you run the example; gitignored |

## Sites included

The manifest covers all four parser families:

| Site | Hub | Network | Note |
|---|---|---|---|
| US-Hsm | AmeriFlux | AMF | Preserved upstream typo: `Kyle_Delwiche` in author string |
| US-A03 | AmeriFlux | AMF | |
| US-A10 | AmeriFlux | AMF | |
| ZM-Mon | ICOS | EUF | European flux family |
| TH-Mae | ICOS | JPF | Japan Flux Program family |
| KR-WdE | ICOS | KOF | KoFlux family |
| AU-Cow | TERN | TERN | Preserved upstream typo: `FLUXNEXT` in title |
| AU-Emr | TERN | TERN | |
| ZA-Uby | SAEON | SAEON | |
| ZA-Spk | SAEON | SAEON | |

`example_manifest.csv` is a frozen subset of the real shuttle manifest dated
2026-06-01. It is static — it will not update when the shuttle is queried.
Real use requires your own manifest from your own download.

## Running the example

From the `example/` directory in R (or set `setwd("example/")` first):

```r
source("../generate_fluxnet_citations.R")

generate_fluxnet_citations(
  site_ids_csv  = "example_sites.csv",
  manifest_path = "example_manifest.csv",
  output_prefix = "output/example"
)
```

## Expected output

Three files are created under `example/output/`:

- **`output/example.bib`** — BibTeX entries for all 10 sites, plus mandated
  synthesis references (Pastorello 2020; Beringer 2016 and Isaac 2017 for the
  TERN sites; Ueyama 2025 and Yu 2006 for the JPF site). A `%% NOTICE` block
  and a header listing the manifest filename appear at the top.

- **`output/example_acknowledgments.md`** — Network-conditional acknowledgment
  paragraphs covering AmeriFlux, ICOS, TERN/OzFlux, and SAEON. Includes a
  data availability statement with `[SOURCE]` and `[DATE]` placeholders to
  fill in before submission.

- **`output/example_review_flags.md`** — Sites requiring human attention before
  submission. Expect flags for:
  - **US-Hsm**: `Author 'Kyle_Delwiche' contains underscore — preserved`
  - **AU-Cow**: `Title contains 'FLUXNEXT' (typo for 'FLUXNET') — preserved`
  - ICOS/JPF/KOF sites that have no author block in their citation string
  - A "mandatory reference verification" checklist at the bottom

The `.bib` and `_review_flags.md` files both open with a notice block
reminding you that citations were generated from the manifest without
BIF verification.
