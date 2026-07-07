# Omic Viewer — DII Bioinformatics Club Session

Materials for the hands-on **Omic Viewer** training session: explore a finished
RNA-seq analysis in the app, then learn how your own data gets prepared for it.

> **Prepare once, explore endlessly.**

The session runs in two halves:

- **Part A — Explore.** Play inside the Omic Viewer app on a real dataset
  (GCLC-deficient NK cells): find genes, chase pathways and their regulators,
  send findings between views, and export a shareable report.
- **Part B — Prepare.** See how a dataset actually gets *into* the viewer —
  turning a plain description of an experiment into the three input files an
  nf-core pipeline needs, with an AI guide drafting them alongside you.

## Repository layout

| Path | What it is |
|---|---|
| `omic_viewer_training_bundle/` | The presentation and participant worksheet (Quarto source + rendered HTML) |
| `Example data/` | Datasets and prompt files used in the hands-on exercises |
| `Docker_access/` | Instructions for running Omic Viewer locally via Docker (off-network route) |
| `Attendance_list.xlsx` | Session attendance |
| `Omic_Viewer_Training.pptx` | PowerPoint version of the deck |

### `omic_viewer_training_bundle/`

- **`omic_viewer_training.qmd`** — the reveal.js slide deck (Quarto source).
  Render with `quarto render omic_viewer_training.qmd`.
- **`omic_viewer_worksheet.qmd`** — the participant worksheet that mirrors each
  hands-on pause point in the deck.
- **`figures/`** — slide images, including the animated `nf-core/rnaseq` and
  `nf-core/differentialabundance` metro-map SVGs.
- **`custom.scss`** — deck theme.
- The `.html` files are the rendered outputs (open directly in a browser).

### `Example data/`

- **`Gclc_NK_RNASeq_nextflow.rds`** — the NK-cell dataset explored in Part A
  (GCLC-knockout vs control, ± IL-15 at 0h / 24h).
- **`Pdh_TH17_AcetateRescue_RNASeq_nextflow.rds`** — a second example project.
- **`Build_text_crude`** / **`Build_text_advanced`** — two ready-made prompts
  (two difficulty levels) describing an experiment, to paste into an AI
  assistant for the Part B input-building exercise.
- **`samplesheet.csv`** — an example nf-core/rnaseq samplesheet.

## Getting the app open

Participants run Omic Viewer one of two ways:

- **On the LIH network** — log in and launch; the project is already there.
- **Off-network (Docker)** — run it locally and load the `.rds` via the upload
  panel. See `Docker_access/readme.html` for setup.

## The data-prep path (Part B)

A dataset gets into the viewer via three small input files —
`samplesheet.csv`, `contrasts.csv`, and `viewer_meta.yaml` — which drive two
nf-core pipelines: **`nf-core/rnaseq`** (align + quantify → counts) and
**`nf-core/differentialabundance`** (DESeq2 + GSEA). The in-app
`prepare_inputs_skills.md` guide interviews you and drafts each file.

## Dataset citation

Guerra L, Grusdat M, Kobayashi T, Longworth J, et al. "Glutathione is critical
for NK cell-mediated immunity." *Cell Reports* (2026). GSE222878.
<https://www.cell.com/cell-reports/fulltext/S2211-1247(26)00064-1>

## License

These training materials are released under the
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
license — see [`LICENSE`](LICENSE). You are free to share and adapt them,
including for commercial use, as long as you give appropriate credit.

---

*Questions — Joseph Longworth (DII / EMI · Luxembourg Institute of Health).*
