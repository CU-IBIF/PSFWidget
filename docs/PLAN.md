# PSFWidget: Project Plan

**Status:** Draft v0.3, for review (v0.2: stakeholder answers of 2026-11-13; v0.3: status updated after M5)
**Date:** 2026-11-14
**Current status and outstanding items:** [STATUS.md](STATUS.md)
**Companion document:** [V&V Plan](VV_PLAN.md)

---

## 1. Purpose and scope

PSFWidget is a tool for microscope quality control based on the point spread function (PSF). It will:

1. **Analyze empirical PSFs** from 3D bead images (fields of sub-resolution beads).
2. **Compare empirical PSFs to theoretical PSFs** computed from the acquisition parameters.
3. **Track changes over time** for each microscope, objective, and channel, using Levey-Jennings (LJ) control charts with Westgard-style rules.
4. **Produce distributable reports** and export them to configured folders, either on demand or on a schedule.

### 1.1 In scope (v1.0)

- Import of 3D (and 3D multichannel) stacks from `.nd2`, `.lif`, `.czi`, and `.tif`/`.ome.tif`.
- Automated bead detection, quality filtering, and per-bead metrics.
- Theoretical PSF generation for widefield, point-scanning confocal, spinning-disk confocal, and multiphoton (two-photon) modalities.
- A persistent results database with LJ charts and rule-based flags.
- HTML and PDF reports, plus CSV and XLSX exports.
- Scheduled, unattended processing of a watch folder.
- Three interfaces: a Python API, a command-line interface (CLI), and a napari dock widget (GUI).

### 1.2 Out of scope (v1.0, candidates for later)

- Light-sheet, SIM, and STED PSF models, and three-photon excitation. (Image-scanning modes such as NSPARC and Live-SR are in scope; see THE-08 and THE-09.)
- Email, Teams, or Slack delivery of reports. v1.0 writes to network folders only (confirmed 2026-11-13); other channels would need IT involvement.
- A multi-user web server or dashboard.
- Deconvolution itself. v1.0 only exports averaged PSFs for use in deconvolution software.

### 1.3 Technology baseline (confirmed in M0–M5; changes marked)

| Concern | Proposed choice | Rationale |
|---|---|---|
| Language | Python ≥ 3.12 | Standard for bio-image analysis; napari ecosystem. The current BSD reader libraries (`czifile`, `liffile`, `tifffile`) require 3.12 or newer |
| File I/O | Direct BSD-licensed readers: `nd2`, `liffile`, `czifile`, `tifffile` | `bioio-czi` and `readlif` (used by `bioio-lif`) are GPL-3, which conflicts with NFR-10. The BSD readers were checked against the facility CZI and LIF files (see §7) |
| Numerics | `numpy`, `scipy` | Levenberg-Marquardt fits with analytic Jacobians give the fit uncertainties; `scikit-image` and `lmfit` turned out not to be needed |
| Theoretical PSF | Models implemented in PSFWidget (analytical formulas, then scalar Gibson-Lanni, then vectorial), cross-checked against `MicroscPSF-Py` (MIT) | `psfmodels` is GPL-3 (see `docs/LICENSE_AUDIT.md`) |
| Storage | SQLite through Python's built-in `sqlite3` | Single file, portable, no server needed. *Changed in M3* from SQLAlchemy + Alembic: the schema is small, a version table covers migrations, and two dependencies are avoided. Append-only rules are enforced by SQLite triggers |
| Plotting | `matplotlib` for report figures and charts (optional `report` extra), and for the interactive Levey-Jennings charts in the GUI | *Changed in M5:* interactive charts live in the napari tracking widget (matplotlib's Qt canvas); HTML reports carry static images, so `plotly` is not needed |
| Reports | A block-based report model rendered to self-contained HTML and to PDF with `reportlab` (BSD); XLSX with `openpyxl` (MIT) | *Changed in M4* from Jinja2 + `weasyprint`: one block list produces both outputs without templates, and reportlab installs from wheels on every OS, whereas weasyprint needs the Pango system libraries, which are awkward on Windows |
| Scheduling | Built-in scheduler (`psfwidget watch`) **and** a CLI that OS schedulers can call (`psfwidget run`, from cron or Windows Task Scheduler) | Works on facility PCs without a service running. *Changed in M4* from `APScheduler`: job state (last run, files handled) is kept in a file in the output folder, so a run started by cron and one started by the built-in loop agree on what is due, with no extra dependency |
| GUI | napari plugin (npe2) with PySide6 (LGPL) | Fits the repository name and gives a 3D viewer for free. PyQt (GPL) is excluded |
| Packaging/CI | `pyproject.toml`, `pytest`, GitHub Actions, `pre-commit` (ruff, mypy) | |

---

## 2. Stakeholders and users

| Role | Needs |
|---|---|
| **Core facility manager** | Routine QC, trend tracking, early warning of degradation, distributable records for audits and user meetings |
| **Microscope user or researcher** | Quick check that the system performs as expected before an experiment; an empirical PSF for deconvolution |
| **Service engineer** | Before and after comparison around service visits; field-dependent metrics (tilt, curvature, chromatic shift) |
| **Administrator** | Unattended scheduled runs, predictable output locations, low maintenance |

---

## 3. Requirements

Requirement IDs are stable and are referenced by the V&V traceability matrix. Priority uses MoSCoW: **M** = Must, **S** = Should, **C** = Could.

### 3.1 Data import (IMP)

| ID | Requirement | Pri |
|---|---|---|
| IMP-01 | The system shall import 3D image stacks from Nikon `.nd2`, Leica `.lif`, Zeiss `.czi`, and `.tif`/`.ome.tif` files. | M |
| IMP-02 | The system shall support multi-series containers (multiple positions or series in `.lif`/`.nd2`/`.czi`) and let the user select one, several, or all series. In the GUI, a file with more than one series shall show a dialog listing each series (index, name, dimensions, data type) to select one, both on drag and drop and on *Browse* (M5.4a). | M |
| IMP-03 | The system shall support multichannel stacks and analyze each channel independently. | M |
| IMP-04 | The system shall extract voxel size (x, y, z) from file metadata, plus objective NA, immersion refractive index, emission and excitation wavelength, pinhole size, and modality where available. | M |
| IMP-05 | The system shall allow any metadata value to be entered or overridden manually, and shall record whether each value came from the file or from the user. | M |
| IMP-06 | The system shall refuse to analyze a stack that lacks a required parameter (voxel size, NA, wavelength, RI) and shall report which parameter is missing. | M |
| IMP-07 | The system shall support time-lapse or mosaic data by letting the user select timepoint or tile indices. | S |
| IMP-08 | The system shall handle stacks larger than RAM by lazy or chunked loading (e.g. dask). | S |
| IMP-09 | The system shall record a SHA-256 hash of each source file for provenance. | S |
| IMP-10 | The system shall support instrument profiles (microscope, objective, channel presets) that supply default metadata, including values no file records such as bead diameter and the bead dye's emission peak, and link results to a tracked configuration. | M |
| IMP-11 | The napari plugin shall provide a reader so that `.nd2`, `.lif`, `.czi`, `.tif`, `.tiff`, and `.ome.tif` files can be opened by drag and drop and by *File → Open*, loading the file into the PSF analysis widget (M5.4a). | M |

### 3.2 Bead detection and selection (DET)

| ID | Requirement | Pri |
|---|---|---|
| DET-01 | The system shall automatically detect candidate beads in a 3D field (e.g. by LoG or DoG filtering followed by local maxima detection). | M |
| DET-02 | The system shall reject beads that are too close to the image border in xy or z for the configured crop size. | M |
| DET-03 | The system shall reject beads whose crop region overlaps another bead (minimum separation configurable, default ≥ 4× expected lateral FWHM laterally and ≥ 2× axial FWHM). | M |
| DET-04 | The system shall reject saturated beads (any voxel at the bit-depth maximum or at a configured threshold). | M |
| DET-05 | The system shall reject beads with SNR or SBR below configured thresholds. | M |
| DET-06 | The system shall reject outliers (e.g. aggregates or doublets) by integrated-intensity and FWHM outlier tests (median ± k·MAD). | S |
| DET-07 | The system shall let the user manually include or exclude beads in the GUI. | S |
| DET-08 | The system shall report the number of detected, rejected (with reason), and accepted beads. | M |

### 3.3 PSF metrics (MET)

All metrics are computed per bead and summarized per field as n, mean, SD, median, and IQR.

| ID | Requirement | Pri |
|---|---|---|
| MET-01 | **FWHM X, Y, Z** from 1D Gaussian fits (with offset) to line profiles through the sub-pixel bead centroid. | M |
| MET-02 | **FWHM in the XY, XZ, and YZ planes** from 2D Gaussian fits to the central orthogonal slices (or max projections, configurable). Reports major and minor axis FWHM and orientation angle. | M |
| MET-03 | **3D Gaussian fit** reporting FWHM x/y/z and the sub-pixel centroid. | S |
| MET-04 | **Integrated intensity (integrated density)**: background-subtracted sum within a defined volume (ellipsoid scaled to k × FWHM, or a fixed box), reported in raw counts and normalized to exposure or gain where metadata permits. | M |
| MET-05 | **Peak intensity** (fit amplitude and maximum voxel). | M |
| MET-06 | **Background** level and noise (local shell or annulus; mean, median, SD). | M |
| MET-07 | **Signal-to-background ratio (SBR)** and **signal-to-noise ratio (SNR)**. | M |
| MET-08 | **Lateral asymmetry / ellipticity**: FWHM ratio (minor/major), plus XY orientation angle. | M |
| MET-09 | **Axial asymmetry**: skewness of the axial profile, and the ratio of intensity above vs. below focus (indicator of spherical aberration or RI mismatch). | S |
| MET-10 | **Fit quality**: R², reduced χ², and parameter standard errors; beads below a fit-quality threshold are flagged. | M |
| MET-11 | **Field-dependent maps**: FWHM, intensity, and z-centroid vs. (x, y) position across the field, with a fitted plane for **stage or sample tilt** and a quadratic surface for **field curvature**. | S |
| MET-12 | **Field illumination uniformity**: integrated intensity vs. position (center-to-edge ratio). | S |
| MET-13 | **Chromatic registration** for multichannel bead data (e.g. TetraSpeck): lateral and axial centroid shifts between channels, in nm. | S |
| MET-14 | **Averaged empirical PSF**: sub-pixel registration and averaging of accepted beads; export as OME-TIFF with metadata, suitable for deconvolution. | S |
| MET-15 | **Bead size correction**: optional correction of FWHM for finite bead diameter (quadrature subtraction or model-based), with the correction method recorded. *Implemented:* the bead is replaced by the Gaussian of equal variance (FWHM 0.527 × diameter) and subtracted in quadrature; on by default when the diameter is known. | S |
| MET-16 | **Sampling check**: warn when voxel size exceeds Nyquist for the theoretical PSF. | M |
| MET-17 | **Encircled or ensquared energy** (fraction of energy within a radius of 1× and 2× the theoretical FWHM). | C |
| MET-18 | **MTF / OTF estimate** from the averaged PSF (lateral cutoff frequency vs. theoretical). | C |

### 3.4 Theoretical PSF comparison (THE)

| ID | Requirement | Pri |
|---|---|---|
| THE-01 | The system shall compute theoretical lateral and axial FWHM from analytical approximations for **widefield**, **point-scanning confocal**, and **spinning-disk confocal** modalities, with the formula used shown in the report. The confocal models depend on pinhole size: set per channel for point scanning, and fixed by the disk (physical pinhole diameter and magnification to the disk, from the instrument profile) for spinning disk. | M |
| THE-02 | The system shall generate a theoretical 3D PSF at the acquisition voxel size with a scalar Gibson-Lanni model and/or a vectorial (Richards-Wolf) model, including immersion/sample RI mismatch and coverslip parameters. | S |
| THE-03 | The system shall report **measured/theoretical ratios** for every FWHM metric. | M |
| THE-04 | The system shall report a **Strehl ratio estimate** (normalized peak of the averaged empirical PSF relative to the theoretical PSF of equal integrated energy). | S |
| THE-05 | The system shall report a **similarity score** between the averaged empirical PSF and the theoretical PSF (e.g. normalized cross-correlation or Pearson r after alignment). | S |
| THE-06 | The system shall support user-defined **specification limits** (e.g. lateral ratio ≤ 1.2, axial ratio ≤ 1.3) and report pass/fail. | M |
| THE-07 | The system shall show side-by-side XY, XZ, and YZ views with overlaid profiles of the empirical vs. theoretical PSF. | M |
| THE-08 | For configurations that use a resolution-enhancing mode (e.g. Nikon NSPARC SR, Live-SR), the system shall keep the theoretical comparison: it shall report measured/theoretical ratios against the model of the base modality (point-scanning or spinning-disk confocal) and label the result with the enhancement mode. | M |
| THE-09 | For resolution-enhancing modes based on image scanning (pixel reassignment), the system shall also compute a theoretical PSF from an image-scanning-microscopy model and report ratios against it. | S |
| THE-10 | For **multiphoton** (two-photon) configurations, the system shall compute the theoretical FWHM from the **excitation** wavelength with a two-photon model (squared excitation PSF, non-descanned detection, no pinhole), with citations, and shall refuse to compute it when the excitation wavelength is unknown. | M |

### 3.5 Tracking and statistical process control (TRK)

| ID | Requirement | Pri |
|---|---|---|
| TRK-01 | The system shall persist all per-bead and per-field results, the analysis parameters, the software version, and provenance in a local database. | M |
| TRK-02 | The system shall key results by **instrument → objective → channel (or wavelength) → modality**, with the acquisition date taken from the file's metadata (falling back to the file-system date only when the metadata has none; dates in file names are never used). | M |
| TRK-03 | The system shall plot **Levey-Jennings charts** for any tracked metric: session values over time with the mean and ±1, ±2, ±3 SD lines. | M |
| TRK-04 | The system shall establish control limits from a user-selected **baseline period** (default: first N = 20 valid sessions; configurable) or from user-entered target mean and SD. | M |
| TRK-05 | The system shall evaluate **Westgard rules** (1₂ₛ warning; 1₃ₛ, 2₂ₛ, R₄ₛ, 4₁ₛ, 10ₓ rejection) per metric, with configurable rule sets per metric. | M |
| TRK-06 | The system shall let the user **re-baseline** after documented events (service, objective replacement, laser change). Events shall be annotated on charts and preserved in history. | M |
| TRK-07 | The system shall let the user exclude a session from statistics with a recorded reason, without deleting it. | M |
| TRK-08 | The system shall show specification limits (THE-06) together with statistical limits on the LJ chart. | S |
| TRK-09 | The system shall provide a trend summary (e.g. slope over the last N sessions) to detect gradual drift. | C |
| TRK-10 | The system shall support database backup and export or import, to move results between machines. | S |

**Default tracked metrics:** FWHM X, Y, Z; XY/XZ/YZ major and minor FWHM; measured/theoretical ratios; integrated intensity (normalized); SBR; ellipticity; number of accepted beads; tilt; chromatic shift (if multichannel).

### 3.6 Reporting and export (REP)

| ID | Requirement | Pri |
|---|---|---|
| REP-01 | The system shall generate a **session report** (one acquisition): metadata, bead overview (MIP with accepted and rejected beads marked), metric summary tables, per-bead tables (a sample of accepted beads in each channel section; in the appendices, all accepted beads and any a reviewer changed, with automatic rejections counted by reason; every bead stays in the CSV/XLSX export, changed M5.4), orthogonal views, profile fits, theoretical comparison, field maps, and pass/fail status. | M |
| REP-02 | The system shall generate a **trend report** (one instrument or configuration over a date range): LJ charts, rule violations, events, and a summary table. | M |
| REP-03 | Reports shall be available as **HTML** (self-contained, one file) and **PDF**. | M |
| REP-04 | Raw results shall be exportable as **CSV** and **XLSX**, and the averaged PSF as **OME-TIFF**. | M |
| REP-05 | Output shall follow a configurable **folder and filename template** (e.g. `{root}/{instrument}/{objective}/{YYYY}/{YYYY-MM-DD}_{channel}_report.pdf`). | M |
| REP-06 | Each report shall include provenance: software version, analysis parameters, source file name and hash, date of analysis, and operator. | M |
| REP-07 | Reports shall carry a clear overall status (PASS / WARNING / FAIL) derived from the spec limits and Westgard rules. | M |
| REP-08 | Users or facilities shall be able to customize report branding (logo, facility name, footer) through templates. | C |

### 3.7 Automation and scheduling (AUT)

| ID | Requirement | Pri |
|---|---|---|
| AUT-01 | The system shall provide a **CLI** to run analysis, update the database, and generate reports headlessly. | M |
| AUT-02 | The system shall support **watch-folder ingestion**: process new files in configured folders, assign them to an instrument profile by folder or filename pattern, and skip files already processed (by hash). | M |
| AUT-03 | The system shall support **scheduled jobs** (daily, weekly, monthly, or cron expression) for ingestion and for trend-report generation, through the built-in scheduler or OS schedulers calling the CLI. | M |
| AUT-04 | The system shall log every scheduled run (start, end, files processed, errors) and write a run summary file. Failures shall not stop the processing of other files. | M |
| AUT-05 | The system shall take all automation settings from a version-controllable **config file** (YAML or TOML), validated on load with clear error messages. | M |
| AUT-06 | The system shall write a flag or status file (e.g. `ALERT.txt` or a JSON status) to the output folder when a run produces FAIL or Westgard rejection results, so downstream tools can notify staff. | S |
| AUT-07 | The system shall support a scheduled **database backup** to a configured (network) folder, verified by checksum, with old backups kept according to a retention setting. | M |

### 3.8 User interfaces (UI)

| ID | Requirement | Pri |
|---|---|---|
| UI-01 | The system shall provide a **napari dock widget** to load a file, set or override metadata, run detection, review accepted and rejected beads in 3D, view metrics, and generate a report. | M |
| UI-02 | The GUI shall provide a **tracking view** to browse instruments and configurations and display LJ charts interactively. | S |
| UI-03 | The GUI shall provide an editor for instrument profiles and spec limits. | S |
| UI-04 | Long-running operations shall show progress and shall not freeze the UI (worker threads). | M |
| UI-05 | A documented **Python API** shall expose all core functions. | M |
| UI-06 | Metadata values the user changed shall be shown in bold orange text, and missing required values in italic red text, without changing the cell fill, so the table stays legible in napari's light and dark themes (M5.4). | S |

### 3.9 Non-functional requirements (NFR)

| ID | Requirement | Pri |
|---|---|---|
| NFR-01 | **Accuracy:** on synthetic Gaussian or theoretical PSFs sampled at or above Nyquist with SNR ≥ 20, the per-bead FWHM bias shall be ≤ 1%, and the error of the median FWHM of a field of 10 beads shall be ≤ 3% (mean) and ≤ 5% (95th percentile). *Amended 2026-11-13:* the original target applied the 3%/5% limits to single beads, which photon noise rules out at SNR 20; the field median is the value that is tracked. Per-bead precision is published in `docs/validation/fitting_accuracy.md`. | M |
| NFR-02 | **Agreement:** on reference bead datasets, FWHM results shall agree with an established tool (MetroloJ_QC and/or PSFj) within 5% or within the inter-bead SD, whichever is larger. | M |
| NFR-03 | **Reproducibility:** re-analysis of the same file with the same parameters and version shall give bit-identical results. | M |
| NFR-04 | **Performance:** a 1024×1024×100 single-channel field with about 50 beads shall be analyzed in under 60 s on a 4-core, 16 GB workstation (excluding the vectorial PSF model). | S |
| NFR-05 | **Platforms:** Windows 10/11, macOS (latest two versions), and Linux. | M |
| NFR-06 | **Robustness:** corrupt or unsupported files produce a clear error and do not crash batch runs. | M |
| NFR-07 | **Data integrity:** the database is never silently modified. Exclusions and re-baselines are append-only and audited, with user and time recorded. | M |
| NFR-08 | **Usability:** a new user can complete a session analysis from the GUI in 10 minutes or less using the quick-start guide. | S |
| NFR-09 | **Maintainability:** ≥ 85% line coverage on the core package, typed public API, and documented modules. | S |
| NFR-10 | **Licensing:** all dependencies are compatible with distribution under the repository's MIT license. GPL dependencies are flagged before adoption. | M |
| NFR-11 | **Deployment:** the tool runs on an analysis workstation away from the microscopes, with a local results database that can hold all instruments. Acquisition PCs only save images; they need no installation. Only reports, exports, status files, and backups are written to network folders; the database itself shall not be placed on a network share. Scheduled analysis shall run at reduced process priority so that it does not disturb other work on the computer. | M |


### 3.10 Quality assurance for GLP conformance (QA)

The tool is for internal facility QC, but its records and validation shall
conform to the OECD Principles of Good Laboratory Practice and OECD GLP
Advisory Document No. 17 (application of GLP principles to computerised
systems). Records shall be ALCOA+: attributable, legible, contemporaneous,
original, accurate, complete, consistent, enduring, and available.

| ID | Requirement | Pri |
|---|---|---|
| QA-01 | **Attributable records:** every recorded session, event, exclusion, inclusion, report, and approval shall carry the identity of the person (or, for scheduled runs, the service account and host) and a UTC time stamp from the system clock. | M |
| QA-02 | **Review and approval:** a session or trend report shall be able to be reviewed and approved or rejected by a named person with the meaning of the signature and an optional comment. Approvals are stored append-only in the database and in the audit trail; an approved report file is never regenerated in place, and a re-issued report gets a new version number that refers to the one it replaces. | M |
| QA-03 | **Configuration control:** every result and run shall record the software version, the analysis settings, and the SHA-256 of the instrument profile and automation configuration used, so that any change to them is detectable. | M |
| QA-04 | **Raw data linkage and retention:** each result shall keep the source file name, path, and SHA-256; reports and exports are never overwritten; backups are verified by checksum (AUT-07). | M |
| QA-05 | **Installation and operational qualification:** a `psfwidget selftest` command shall run a built-in verification on synthetic data with known answers, record the environment (OS, Python, package versions, host), and write an IQ/OQ record for sign-off. | M |
| QA-06 | **Audit trail review:** the audit trail shall be exportable for a date range as CSV and as a report for periodic review. | S |
| QA-07 | **Validation records:** the validation plan, requirements, traceability matrix, test records, and validation summary report shall be kept under version control and released with each version (see `docs/VV_PLAN.md`). | M |

---

## 4. Architecture overview

*Updated 2026-11-14 to match the code.*

```
psfwidget/
├── io/            # Format readers → ImageStack (lazy channels, voxel size, metadata with origins, provenance)
├── profiles/      # Instrument profiles (TOML): objectives, channels, beads, spec limits, tracking; TOML writer
├── detect/        # Bead candidate detection (matched filter after hot-pixel removal)
├── metrics/       # Per-bead fits (1D, 2D, 3D Gaussian), intensity, SNR/SBR, summaries; field geometry and chromatic shifts
├── theory/        # Analytical formulas, scalar model (widefield, confocal, spinning disk, multiphoton, image scanning), 3D theoretical image
├── average/       # Sub-voxel registration, averaged PSF, comparison with theory, OME-TIFF export
├── analysis.py    # The pipeline: analyze_stack → FieldResult
├── review.py      # Manual include/exclude of beads (DET-07)
├── tracking/      # SQLite store (append-only, audited, approvals), baselines, Westgard engine, events, charts
├── report/        # Report model, figures, HTML/PDF renderers, status logic, path templates, publishing
├── automation/    # CLI (argparse), automation config, schedules, unattended runs, backups, GLP commands
└── napari/        # Dock widgets (analysis, tracking, profile editor), session logic without Qt, plugin manifest
```

The public Python API is the core packages' documented functions (chiefly
`psfwidget.io.read_stack`, `psfwidget.profiles.load_profile`,
`psfwidget.analysis.analyze_stack`, `psfwidget.tracking.store.ResultsDatabase`,
and `psfwidget.napari.session.AnalysisSession`); see the user manual's API
chapter. A separate `api.py` facade was not needed.

**Design principles**

- **Headless core.** All logic lives in the core packages. The GUI and CLI are thin layers, which makes scheduling and testing straightforward.
- **One pipeline.** `load → resolve metadata → detect → measure → compare → persist → report`. Each stage has typed inputs and outputs (frozen dataclasses) and can be unit-tested on its own.
- **Configuration as data.** Analysis parameters are a versioned, serializable object stored with every result, which gives NFR-03 reproducibility.
- **Database schema** (version 2): `sessions` (one acquisition, with settings, metadata, file hash, host, and profile and configuration hashes), `channel_results`, `metrics` (bead summaries and channel-level metrics), `beads`, `events`, `exclusions`, `approvals`, and `audit_log`. Every table except `schema_version` is append-only by trigger. Migrations are in-place, additive, and audited (`psfwidget.tracking.schema`).

---

## 5. Work breakdown (tasks)

Task IDs map to requirements (in brackets) for traceability.

### WP0: Project foundation
- T0.1 Repository scaffolding: `pyproject.toml`, src layout, ruff, mypy, pre-commit, and a GitHub Actions matrix (Windows, macOS, Linux; Python 3.12–3.14).
- T0.2 Contributor docs, coding standards, branching and release policy.
- T0.3 Collect a **reference dataset** of real bead stacks in each format from facility instruments, with known acquisition parameters. Small files are listed in `tests/data/manifest.json` and kept out of git; full-size files stay in external storage with checksums. **Status (2026-11-12):** bead files received for all four formats: CZI (LSM 980), LIF (SP8), ND2 (AX R NSPARC and CSU spinning disk), and an OME-TIFF export of the spinning-disk stack. Public OME samples cover the remaining ND2 reader cases. A plain ImageJ TIFF of the same stack covers the missing-metadata case. All facility stacks use the same 100 nm TetraSpeck slide. Still missing: a multi-position ND2.
- T0.4 Synthetic data generator: Gaussian and theoretical PSF bead fields with known ground truth, noise (Poisson and Gaussian read noise), background, tilt, and saturation. *(Serves NFR-01 and many V&V tests.)* **Done (2026-11-13)** for Gaussian fields and defects (`psfwidget.synthetic`); theoretical-PSF fields follow with WP3.
- T0.5 License audit of candidate dependencies [NFR-10]. **Done (2026-11-13):** `docs/LICENSE_AUDIT.md`, with `tools/check_licenses.py` enforcing it in CI.

### WP1: Data import
- T1.1 `ImageStack` data model and `MetadataResolver` (file → profile → user override precedence, with source tagging) [IMP-04, IMP-05, IMP-06].
- T1.2 Readers for ND2, LIF, CZI, and TIFF/OME-TIFF using `nd2`, `liffile`, `czifile`, and `tifffile` [IMP-01].
- T1.3 Multi-series, multichannel, time, and tile selection [IMP-02, IMP-03, IMP-07].
- T1.4 Lazy or chunked loading [IMP-08]. **Partly done:** pixel data is read one channel at a time, on request. A single channel larger than memory is not yet chunked.
- T1.5 File hashing and provenance [IMP-09].
- T1.6 Instrument profile schema and loader [IMP-10].

### WP2: Bead detection and metrics
- T2.1 Candidate detection (LoG/DoG + peak finding, sub-pixel centroid) [DET-01]. **Done:** matched Gaussian filter after an in-plane median filter for hot pixels; sub-voxel centres from the fits.
- T2.2 Filters: border, overlap, saturation, SNR, outliers; rejection reasons [DET-02 … DET-06, DET-08]. **Done**, plus inference of the saturation level from a clipping plateau when the file does not state its bit depth.
- T2.3 1D Gaussian profile fitting X/Y/Z [MET-01, MET-10]. **Done** (3×3 line bundles; R², reduced χ², and FWHM standard error).
- T2.4 2D Gaussian fits for XY/XZ/YZ planes (rotated elliptical) [MET-02, MET-08]. **Done.**
- T2.5 3D Gaussian fit [MET-03]. **Done:** an axis-aligned 3D Gaussian fitted to each bead's box (Levenberg–Marquardt), with bead-size-corrected FWHM x, y, z and R², summarised and tracked alongside the 1D values; a bead whose 3D fit fails keeps its 1D results with a note.
- T2.6 Intensity metrics: integrated density, peak, background, SBR/SNR [MET-04 … MET-07]. **Done**; normalisation to exposure added in M5.1 (T10.2).
- T2.7 Axial asymmetry metrics [MET-09]. **Done** on the averaged PSF of each channel (skewness of the axial energy profile and energy above / below focus), reported and tracked; per-bead values are not computed. The SP8 test stack gives an energy ratio of 0.7 to 0.8, matching its lobe below focus.
- T2.8 Field maps, tilt and curvature surface fits, illumination uniformity [MET-11, MET-12]. **Done** as fitted values (focus-plane tilt and focus range, curvature sag at the field corner, corner-to-centre bead intensity), shown in the session report with a field-map figure (bead focus offsets and lateral FWHM across the field), written to the channel CSV, and tracked like the bead summaries. On the LSM 980 TetraSpeck stack: about 0.4° tilt and 80–90 nm sag.
- T2.9 Chromatic registration [MET-13]. **Done:** beads matched across channels by mutual nearest neighbour; median x, y, z shift of each channel from the first analysed channel, in nm, reported and tracked. On the LSM 980 TetraSpeck stack, AF647 is 45 nm lateral and −137 nm axial from AF488.
- T2.10 Bead size correction and Nyquist check [MET-15, MET-16]. **Done.**
- T2.11 Averaged PSF (registration, averaging, OME-TIFF export) [MET-14]. **Done:** accepted beads registered by sub-voxel spline shifts, background-subtracted, energy-normalised, and averaged; `psfwidget analyze --psf` writes a 32-bit OME-TIFF with physical voxel sizes and a JSON provenance file. Needs at least 3 beads whose box fits in the stack (the 13-plane LSM 980 test stack is too short).
- T2.12 Encircled energy and MTF (stretch) [MET-17, MET-18].

### WP3: Theoretical PSF and comparison
- T3.1 Analytical FWHM formulas (widefield and confocal, with pinhole in Airy units) with citations [THE-01]. **Done**, together with a numerical scalar model (any pinhole size) that the ratios use; see `psfwidget/theory/`.
- T3.2 Gibson-Lanni and vectorial PSF models at the acquisition sampling, implemented in PSFWidget [THE-02]. **Done in M5.1** (T10.1).
- T3.3 Ratios, Strehl estimate, similarity score [THE-03 … THE-05]. **Done:** the theoretical bead image on the acquisition grid (`psfwidget.theory.psf3d`: scalar model for each modality, pinhole convolution, bead sphere, voxel integration) is compared with the averaged PSF: Strehl estimate = peak ratio at equal energy, similarity = Pearson r; both reported and tracked. Beads rendered from the theoretical PSF give a Strehl of 1.00 ± 0.08; the SP8 test stack gives 0.12 and r = 0.70, consistent with its spherical aberration.
- T3.4 Spec limit configuration and pass/fail evaluation [THE-06]. **Done** (`[spec]` table in instrument profiles).
- T3.5 Comparison figures [THE-07].
- T3.7 Multiphoton (two-photon) theory from the excitation wavelength, and extraction of the multiphoton laser wavelength from ND2, LIF, and CZI metadata [THE-10]. **Done** apart from LIF detection: a `multiphoton` modality with the Zipfel et al. (2003) formulas and a squared-excitation scalar model (the two agree within 7% for NA 0.8–1.4); analysis needs `excitation_nm` instead of `emission_nm` for multiphoton channels; ND2 (`multiphoton` flag), CZI, and OME-TIFF (`MultiPhotonMicroscopy`) set the modality from the file. Leica LIF files need `modality = "multiphoton"` in the profile until a multiphoton LIF file is available to check (see `examples/profiles/multiphoton-template.toml`).
- T3.6 Resolution-enhanced modes: detect the mode from metadata or the profile, compare against the base-modality model, and add an image-scanning-microscopy model [THE-08, THE-09]. **Done:** THE-08 in M2; in M5 a scalar image-scanning (pixel-reassignment) model with reassignment factor λex²/(λex² + λem²) over a disc detector of the channel's pinhole size (Sheppard 1988; Müller and Enderlein 2010). It reduces exactly to the closed-pinhole confocal PSF for a point detector and gives about 1.5× widefield lateral resolution at 1 AU. Ratios to it (lateral and axial) are reported and tracked. On the test stacks, Live-SR measures 1.04–1.14× the model laterally; the cropped NSPARC stack 1.4–1.6× (2–3 beads per channel).

### WP4: Tracking database and SPC
- T4.1 Database schema and version check [TRK-01, TRK-02]. **Done** with `sqlite3`; migrations will be added when the schema first changes.
- T4.2 Persistence of sessions, fields, beads, and summaries, with parameters and versions [TRK-01]. **Done.**
- T4.3 Baseline computation (first N sessions, date range, manual target) [TRK-04]. **Done.** Fewer than 5 valid sessions give no limits; fewer than N give provisional limits.
- T4.4 Westgard rule engine (pure functions, configurable per metric) [TRK-05]. **Done.**
- T4.5 Events, re-baselining, exclusions, and audit trail [TRK-06, TRK-07, NFR-07]. **Done.**
- T4.6 Levey-Jennings plotting (static and interactive), with spec-limit overlay and event markers [TRK-03, TRK-08]. **Static charts done** (PNG, SVG, PDF); interactive charts come with the HTML reports in WP5.
- T4.7 Drift and trend summary [TRK-09]. **Done** (least-squares slope over the last 10 sessions of the current baseline).
- T4.8 Backup and export/import [TRK-10]. **Backup and CSV export done**; import added in M5.2 (`psfwidget track import`, T10.3).

### WP5: Reporting and export
- T5.1 Figure library (bead overview, orthogonal views, profile fits, field maps, LJ) [REP-01, REP-02]. **Done** apart from field maps, which come with the field-map metrics in M5.
- T5.2 Session and trend reports; HTML (self-contained) and PDF output [REP-01 … REP-03]. **Done** with a block-based report model instead of Jinja2 templates (see §1.3). Charts in the HTML are static images; interactive charts are deferred to the GUI work (M5).
- T5.3 CSV/XLSX/OME-TIFF exporters [REP-04]. **Done:** CSV and XLSX in M4; the averaged-PSF OME-TIFF in M5 (T2.11).
- T5.4 Output path templating and collision handling [REP-05]. **Done:** templates such as `{instrument}/{yyyy}/{date}_{file_stem}_s{series}`; existing files are never overwritten (`_2`, `_3`, … is added).
- T5.5 Provenance block and status logic [REP-06, REP-07]. **Done.** A channel FAILs if no bead is accepted, a spec limit fails, or a Westgard rejection rule is broken; a Westgard warning gives WARNING; a session with no spec limits and no control limits yet is NOT EVALUATED rather than PASS.
- T5.6 Branding and template override [REP-08]. **Done** for facility name, logo, and footer from the automation config. Overriding the report layout itself is not offered.

### WP6: Automation
- T6.1 CLI commands [AUT-01]. **Done:** `info`; `analyze` (with `--db`, `--report html,pdf`, `--xlsx`); `track` (status, chart, event, exclude, include, export, backup, audit); `report trend`; `run`, `watch`, and `check-config`. Ingestion runs through `run`; database import is still open (TRK-10).
- T6.2 Config file schema and validation [AUT-05]. **Done:** TOML, unknown keys and wrong types rejected with the table and key named, paths relative to the config file.
- T6.3 Watch-folder ingestion with deduplication and profile matching [AUT-02]. **Done:** one profile per watched folder, file patterns, optional recursion, a settle time so files still being written are left alone, deduplication by file hash against the database, and a ledger so unchanged files (including ones that failed) are not re-read every run. Matching profiles by file-name pattern within one folder is not offered; use one folder per instrument.
- T6.4 Scheduler [AUT-03]. **Done:** plain-word schedules (`every 15 minutes`, `daily 07:30`, `weekly monday 07:30`, `monthly 1 07:30`), the built-in `watch` loop, and cron and Task Scheduler recipes in the README. Cron expressions added in M5.2 (T10.4). A lock file stops overlapping runs.
- T6.5 Run logging, error isolation, alert or status files [AUT-04, AUT-06]. **Done:** a running log, one JSON summary per run, per-file error isolation, `STATUS.json` after every run, and `ALERT.txt` while a latest session FAILs or a run had errors.
- T6.6 Scheduled, checksum-verified database backup to a network folder with retention; reduced process priority for scheduled runs [AUT-07, NFR-11]. **Done:** a `backup` job (`[backup]` folder, schedule, keep), copies verified with SQLite's integrity check and stored with a `.sha256` file, retention that removes only PSFWidget's own backups, failed backups raised as alerts; scheduled runs lower their priority (nice +10, or below-normal on Windows); a database path on a network share (UNC path, network drive, or NFS/SMB mount) is refused. A restore drill is still to be done in V&V.

### WP9: GLP conformance
- T9.1 Identity and time stamps on every record, including scheduled runs (service account and host) [QA-01]. **Done:** sessions and audit entries record the user, host, and UTC time; scheduled runs record `psfwidget-scheduler (<OS account>)`. Results database schema version 2; version 1 databases are migrated in place on opening (columns and a table are added, no row is changed, and the migration is audited).
- T9.2 Report review and approval: `psfwidget approve`, append-only approval records, report versioning, and an approval block on reports [QA-02]. **Done** with one change: a signature cannot be written inside the file it signs, so the approval is a separate `<report>.signature.json` next to the report plus an append-only database record, both tied to the report's SHA-256. `psfwidget verify` shows whether a report is signed and unchanged. Re-reviews and re-issued reports get the next revision number. Reports can also be approved, rejected, and checked from the analysis widget (section 6), signed with the reviewer's name, the meaning, and a comment.
- T9.3 Profile and config hashes recorded with every result and run [QA-03]. **Done** for database records and run summaries.
- T9.4 `psfwidget selftest` with an IQ/OQ record [QA-05]. **Done:** five known-answer checks (theory formulas, FWHM of synthetic beads within 3%, bit-identical re-analysis, append-only database, HTML and PDF report) and the environment (OS, Python, package versions, host, user), written as JSON with a sign-off section.
- T9.5 Audit-trail export and review report for a period [QA-06]. **Done** as CSV export and printing for a period (`psfwidget track audit --since --until --csv`); the audit review report (`psfwidget report audit`) added in M5.2 (T10.5).
- T9.6 Validation document set and release checklist [QA-07].

### WP7: napari GUI
- T7.1 Analysis widget: load, metadata panel, detect, review beads (points layer), metrics table, report button [UI-01, DET-07, UI-04]. **Done.** Metadata is edited in a table (missing required values highlighted, user overrides marked); analysis, recording, and reports run in worker threads with a busy indicator; accepted beads are green circles and rejected beads red, in 2D or 3D; selected beads can be excluded or included with a reason and reviewer name, and the summary and spec checks are recomputed. The logic is in `psfwidget.napari.session` and `psfwidget.review`, which need no Qt.
- T7.2 Tracking widget with interactive LJ charts [UI-02]. **Done:** configurations listed with their latest state, a Levey-Jennings chart per metric (the same drawing as the static charts) with hover details and click-to-select, exclusion and re-inclusion with a reason, events with optional new limits, and chart export.
- T7.3 Profile and spec editor [UI-03]. **Done:** forms and tables for the instrument, beads, objectives, channels, spec limits, and tracking; validated with the same rules as the CLI; only a valid profile is saved. Hand-written tracking rules are kept; comments in the file are not.
- T7.4 npe2 manifest, sample data contribution. **Done:** three widgets under *Plugins → PSFWidget* and a synthetic bead field under *File → Open Sample*.

### WP8: Documentation and release
- T8.1 User guide: acquisition SOP for bead slides (bead size, mounting, sampling, exposure without saturation), quick-start, and metric definitions. **Draft done:** `docs/manual/INSTALL.md` and `docs/manual/USER_MANUAL.md`.
- T8.2 API reference (mkdocs or sphinx). **Done with pdoc** in M5.3 (T10.6).
- T8.3 Packaging: PyPI and napari hub, with an optional standalone installer (e.g. conda constructor). **Prepared** in M5.3 (T10.7): wheel, sdist, release workflow, validated pins; napari hub listing and a standalone installer not done.
- T8.4 Release notes and V&V summary report.

### WP10: Completion to v1.0 (development)

Added 2026-11-17 from the outstanding items in [STATUS.md](STATUS.md). Grouped into milestones M5.1 to M5.3 (§6).

- **T10.1 Vectorial and refractive-index-mismatch PSF model** [THE-02] (M5.1, ~2 weeks, developer).
  - Vectorial (Richards–Wolf) model for high NA, unpolarised (averaged) excitation and emission, at the acquisition sampling.
  - Refractive-index mismatch and coverslip (Gibson–Lanni optical path difference): sample RI, coverslip RI and thickness, and bead depth as metadata, profile, and override keys.
  - Choice of model per profile (`[theory] model = "scalar" | "vectorial"`); reports name the model.
  - *Acceptance:* reduces to the scalar model within 1% at low NA and to the matched case at zero depth; agrees with an independent implementation (e.g. MicroscPSF-Py, MIT) within 2%; NFR-04 still met.
  - **Done (2026-11-17):** within 0.5% of scalar at NA ≤ 0.25; a matched sample only moves the focus; within 0.3% of MicroscPSF-Py's exact Gibson–Lanni integration at 0–10 µm depth. Like Gibson–Lanni, the aperture is limited to the sample index (no supercritical-angle fluorescence); Fresnel transmission is not modelled. Default results unchanged.
- **T10.2 Exposure normalisation of intensity** [MET-04] (M5.1, ~1 week, developer; needs facility files with different exposures).
  - Read exposure time or pixel dwell time, and detector gain where recorded, per channel (ND2, LIF, CZI, OME), with origins and override keys.
  - A normalised metric (integrated intensity per ms of exposure), tracked separately; a warning when gain or laser power differs from the configuration's baseline, since those are not linear.
  - *Acceptance:* values extracted on the facility files; doubling the exposure in a synthetic test halves nothing else.
  - **Done (2026-11-17):** dwell time from the SP8 LIF (with accumulation), LSM 980 CZI, and AX R ND2; camera exposure from the CSU ND2 and its OME-TIFF export; `intensity_per_ms` tracked; a session whose exposure, dwell, accumulation, gain, power, or pinhole differs from the previous one gets a WARNING naming the change. Gain and laser power come from profiles or `--set` (files store them per detector or laser).
- **T10.3 Import (merge) of another results database** [TRK-10] (M5.2, ~1 week, developer).
  - `psfwidget track import --db TARGET --from OTHER [--dry-run]`: copies sessions, events, exclusions, and approvals by their UUIDs, keeps the original users and times, skips what is already present, and audits the import with the source file's SHA-256.
  - *Acceptance:* backup → import into an empty database reproduces every row; importing twice changes nothing; append-only rules hold.
  - **Done (2026-11-17).**
- **T10.4 Cron expressions in schedules** [AUT-03] (M5.2, ~3 days, developer).
  - `cron <minute> <hour> <day> <month> <weekday>` alongside the plain-word schedules, with a small built-in parser (no new dependency).
  - *Acceptance:* table tests of next/latest occurrences, including ranges, steps, lists, and daylight-saving changes.
  - **Done (2026-11-17).**
- **T10.5 Audit review report** [QA-06] (M5.2, ~3 days, developer).
  - `psfwidget report audit --db --since --until`: HTML and PDF with counts by action and user, every exclusion, inclusion, event, approval, and schema migration in the period, ready to be signed with `psfwidget approve`.
  - *Acceptance:* report test on a database with every kind of entry.
  - **Done (2026-11-17).** Event audit entries now include the description.
- **T10.6 Generated API reference** [UI-05] (M5.3, ~1 week, developer).
  - Define the public API explicitly (`__all__` in each package), complete the docstrings, and generate the reference (pdoc, Unlicense) in CI, with the manuals, published to GitHub Pages.
  - *Acceptance:* the reference builds without warnings in CI; every public name is documented.
  - **Done (2026-11-17):** 40 public modules (`tools/build_api_docs.py`), a test that every public function and class has a docstring, a CI job, and a Pages workflow from `main`.
- **T10.7 Packaging for v1.0** [WP8, T8.3] (M5.3 preparation, M6 release; ~1 week, developer with facility IT).
  - Build and check the wheel and sdist in CI; a tagged-release workflow that publishes to PyPI (trusted publishing) or the facility's index, as IT prefers; a pinned requirements (lock) file for validated installations; a release checklist; version 1.0.0 at M6.
  - *Acceptance:* a clean install from the built wheel passes `psfwidget selftest` on Windows, macOS, and Linux.
  - **Prepared (2026-11-17):** CI builds, checks, installs, and self-tests the wheel on all three OSes; `release.yml` (tag → GitHub release → PyPI after approval); validated pins in `requirements/`; [release checklist](RELEASE_CHECKLIST.md). The release itself is part of M6.

### WP11: Validation execution

Each study follows a protocol written and approved **before** it starts (VV_PLAN §7), and every finding is logged as an `anomaly` issue (VV_PLAN §6). The developer prepares protocols, tools, and templates; the facility acquires the data and runs the studies.

- **T11.1 Method comparison with MetroloJ_QC and/or PSFj** [VAL-01, NFR-02] (M6, facility + developer).
  - Protocol; a tool that reads MetroloJ_QC and PSFj results and pairs them with PSFWidget's by bead position; Bland–Altman analysis per FWHM metric.
  - ≥ 30 fields: ≥ 3 instruments, ≥ 2 objectives, ≥ 2 wavelengths, all four formats.
  - *Acceptance (VV_PLAN):* mean bias ≤ 5%; 95% limits of agreement within ±10% or within the inter-bead SD.
  - **Prepared:** `tools/method_comparison.py` and [draft protocol](validation/protocols/VAL-01.md); check the column mapping against a real MetroloJ_QC/PSFj export.
- **T11.2 Perturbation, repeatability, and parallel-run studies** [VAL-02, VAL-03, VAL-05; VAL-04 from the same data] (M5–M6, facility).
  - VAL-03 first, as it sets realistic control limits: the same slide 10× in a day, and by 3 operators over 5 days; CV of FWHM ≤ 5% laterally and ≤ 7% axially.
  - VAL-02: deliberate perturbations (correction collar, wrong immersion or RI mismatch, tilted slide, opened pinhole, undersampled z); each must move the expected metric and be flagged.
  - VAL-05: ≥ 4 weeks of scheduled runs on 1–2 production microscopes alongside the current QC routine; every event the routine catches is caught; ≤ 1 unexplained rejection per instrument per month.
  - Tooling: a study script that summarises repeatability (CV per metric and configuration) from a results database.
  - **Prepared:** `tools/repeatability.py` and draft protocols [VAL-02](validation/protocols/VAL-02.md), [VAL-03](validation/protocols/VAL-03.md), [VAL-04](validation/protocols/VAL-04.md), [VAL-05](validation/protocols/VAL-05.md).
- **T11.3 Backup restore drill** [AUT-07, QA-04] (M5, facility IT + developer).
  - A written procedure and a `psfwidget track restore` check: verify a backup against its `.sha256`, open it on another PC, compare session, approval, and audit counts with the source, and draw the charts.
  - *Acceptance:* restored within the time IT sets, with no difference; recorded.
  - **Prepared:** `psfwidget track restore-check BACKUP --against DB --out DIR` writes a drill record for sign-off; to be run by IT.
- **T11.4 GUI checks on Windows and macOS** [UI-01 to UI-04, NFR-05] (M5, facility + developer).
  - A manual GUI test script (every widget action, with expected results) run on Windows 10/11 and the two latest macOS versions, with screenshots and anomalies logged.
  - **Prepared:** [GUI test script](validation/GUI_TEST_SCRIPT.md) with a signed record table.
- **T11.5 Signed validation records** [QA-07] (M6, project lead + facility manager).
  - Templates: protocol, test record, anomaly log, and V&V summary report; the CI requirement-coverage report frozen per release; document control (version, storage, retention); sign-off by the facility manager.
  - **Prepared:** [templates](validation/templates/) and [draft protocols VAL-01 to VAL-07](validation/protocols/README.md).

---

## 6. Milestones

Durations are indicative estimates for roughly one developer, with facility staff available for validation. They will be refined after M1.

| Milestone | Content | Exit criteria | Est. end |
|---|---|---|---|
| **M0: Foundation** | WP0 | CI green on 3 OSes; synthetic generator produces ground-truth fields; ≥ 1 reference stack per format collected; requirements baselined (this document approved) | Week 2 |
| **M1: Import** | WP1 | All four formats load with correct voxel size and metadata on the reference set; I/O verification tests pass | Week 5 |
| **M2: Core metrics (MVP analysis)** | WP2 Musts + T3.1, T3.3 (ratios), T3.4 | FWHM X/Y/Z and XY/XZ/YZ, integrated intensity, SBR/SNR, and ratios meet NFR-01 on synthetic data; CLI `analyze` writes CSV | Week 10 |
| **M3: Tracking and LJ** | WP4 | Sessions persist; baselines and Westgard rules pass rule-engine tests; LJ charts render with events | Week 13 |
| **M4: Reporting and automation (alpha)** | WP5, WP6 | Session and trend reports in HTML and PDF; scheduled watch-folder run works end to end unattended for 1 week on a test machine | Week 17 |
| **M5: GUI and Shoulds (beta)** | WP7; multiphoton theory (T3.7); GLP records (T9.1 to T9.5); backups (T6.6); remaining Shoulds in WP2 and WP3 (field maps, chromatic, averaged PSF with its OME-TIFF export, vectorial model, Strehl, image-scanning model) | GUI usability session completed; beta deployed on 1–2 facility microscopes | Week 22 |
| **M5.1: Theory and intensity** | T10.1, T10.2 | THE-02 model verified against an independent implementation; normalised intensity on facility files | Week 24 |
| **M5.2: Records and automation** | T10.3, T10.4, T10.5 | Import, cron schedules, and the audit report tested | Week 25 |
| **M5.3: Release readiness** | T10.6, T10.7 (preparation), T11.3, T11.4 | API reference built in CI; wheel installs and passes the self-test on 3 OSes; restore drill and GUI checks recorded | Week 26 |
| **M6: Validation and v1.0 release** | WP8, T9.6, WP11 (T11.1, T11.2, T11.5), T10.7 release | All Must requirements verified; NFR-02 agreement study passed; ≥ 4 weeks of parallel run against the current QC method; V&V summary report signed off | Week 28 |

**Progress (2026-11-13):**

- **M0 is complete** apart from one data gap: no multi-position ND2 file yet.
- **M1 (import) is complete.** All four formats load with correct voxel size and metadata on the reference set; CI passes on Windows, macOS, and Linux.
- **M2 (core metrics) is implemented.** `psfwidget analyze` detects beads, measures FWHM in X/Y/Z and the XY/XZ/YZ planes, integrated intensity, SBR, SNR, and ellipticity, compares with theory, checks spec limits, and writes CSV and JSON. NFR-01 (as amended) is met on synthetic data, and NFR-04 is met (31 s for a 1024 × 1024 × 100 field with 50 beads on 4 cores). Open within M2's scope: exposure normalisation of intensity (MET-04), the 3D Gaussian fit (MET-03, a Should), and pixel-integration bias for camera data (about +4% at the Nyquist limit, documented in the accuracy report).
- **M3 (tracking) is implemented.** `psfwidget analyze --db` records results in an append-only SQLite database filed by instrument, objective, channel, and modality. `psfwidget track` reports each configuration's latest session against Westgard rules, draws Levey-Jennings charts with events and spec limits, records events (optionally resetting the baseline), excludes and re-includes sessions with a reason, exports CSV, backs up the database, and prints the audit log. Not done: merging databases (TRK-10 import) and interactive charts (WP5).
- **M4 (reporting and automation) is implemented.** Session reports (bead overview, XY/XZ/YZ views, profile fits against theory, spec and Westgard checks, bead table, provenance) and trend reports (latest status, violations, events, Levey-Jennings charts) are written as HTML and PDF, with CSV and XLSX exports, under configurable folder templates. `psfwidget run` and `psfwidget watch` process watched folders on a schedule, write weekly trend reports, log every run, and raise `ALERT.txt`. A simulated four weeks of daily acquisitions runs unattended in the test suite. Deferred to M5: the averaged-PSF OME-TIFF export (REP-04, with MET-14). Still to do for the exit criterion: one week unattended on a facility machine.
- **M5 (started 2026-11-14) and M5.1–M5.3 (2026-11-17) are implemented.** M5.1 added the vectorial and refractive-index-mismatch model (THE-02) and exposure normalisation (MET-04); M5.2 database import, cron schedules, and the audit review report; M5.3 the API reference, packaging and release workflows, the restore drill command, and the GUI test script. Validation tools, templates, and draft protocols for M6 are ready. See [STATUS.md](STATUS.md) for what remains.
- **M5 (started 2026-11-14) is implemented apart from THE-02** (since done in M5.1).
  - napari GUI (T7.1–T7.4) with manual bead review (DET-07), tested in a headless viewer in its own CI job.
  - Multiphoton theory (THE-10).
  - GLP records: schema 2 with host and profile/config hashes, approvals with `approve`/`verify`, `selftest` IQ/OQ record, and audit export (QA-01 to QA-06).
  - Verified network backups, low-priority runs, and a local-database check (AUT-07, NFR-11).
  - Metric and theory Shoulds: 3D Gaussian fit (MET-03), axial asymmetry (MET-09), tilt, curvature and uniformity (MET-11, MET-12), chromatic registration (MET-13), averaged PSF with OME-TIFF export (MET-14, REP-04), Strehl estimate and similarity (THE-04, THE-05), and the image-scanning model (THE-09).
  - NFR-04 still holds: 25 s for a 1024 × 1024 × 100 field with 50 beads on 4 cores, with every new stage on.
  - Field-map figure in the session report, and report approval from the GUI.
  - **Not done in M5:** the vectorial and refractive-index-mismatch model (THE-02; of little effect for beads on the coverslip, as on the facility slide).
  - **Still needed for the M5 gate:** the GUI usability session (VAL-06) and the beta on 1–2 facility microscopes.
- **Early finding on facility data:** the SP8 beads are about three times longer axially than theory, with a secondary lobe below focus, consistent with spherical aberration (for example a refractive-index or coverslip mismatch).

**Critical path:** reference data (T0.3) → import (WP1) → metrics (WP2) → tracking (WP4) → automation (WP6) → validation (M6). LJ charts become meaningful only after about 20 sessions, so **baseline data collection should begin at M2** with the CLI, before the GUI exists.

---

## 7. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Incomplete or vendor-specific metadata (NA, RI, wavelength missing in TIFF or some CZI/LIF) | Wrong theoretical comparison | Instrument profiles + mandatory-parameter check (IMP-06); source tagging in report |
| Reader library gaps or format changes (e.g. new ND2/CZI versions) | Import failures | Thin reader layer over one library per format, so a library can be swapped; per-format regression files in CI |
| Poor bead samples (aggregates, saturation, undersampling) | Noisy trends, false alarms | Strict filters, sampling warnings, acquisition SOP (T8.1) |
| Day-to-day variance from sample prep rather than the instrument | LJ false positives | Use a fixed, long-lived bead slide; track the accepted-bead count and SBR as covariates; median-based summaries |
| Integrated intensity depends on laser power, exposure, and gain | Non-comparable intensity trends | Normalize where metadata allows; require fixed acquisition settings per profile; flag setting changes |
| Vectorial PSF computation is slow | Performance | Cache theoretical PSFs per configuration; analytical fallback |
| GPL-licensed dependency adopted unknowingly | Licensing conflict | T0.5 audit; CI license check. **Found 2026-11-11:** `bioio-czi` 4.1.0 (GPL-3, depends on `aicspylibczi`, GPL-3) and `readlif` 0.6.6 (GPL-3). Replaced in §1.3 by `czifile` and `liffile` (BSD-3) |
| Test files carry personal data in embedded metadata (account names, serial numbers) | Publishing personal data in a public repository | Golden files stay out of git; inspect metadata before publishing any file (`tests/data/README.md`) |
| Real PSF much wider than theory (aberration), so a box sized from theory truncates the bead | Biased FWHM | The measurement box is re-sized from the measured median FWHM (up to 4× theory) and the channel re-measured; noted in the results |
| Vendor metadata quirks (Leica stores a negative z step; Leica sequential scans store one setting block per sequence plus stale blocks, each listing all four detector slots, so channel wavelengths must come from the active detector and laser of the matching `Seq.` block. Nikon AX files report the lower edge of the detection band as the emission wavelength and record no pinhole with the NSPARC detector. A Nikon spinning-disk file gave the wrong excitation and no emission for one channel in the structured metadata while the free-text description was right. The NIS-Elements OME-TIFF export rounds pixel size to six significant figures) | Wrong voxel size or flipped stacks | Reader normalizes sign and records it; golden-file expectations cover each quirk found |
| Scheduled jobs fail silently on facility PCs | Missed QC | Run logs, status files, "last successful run" shown in the trend report |
| Analysis on an acquisition PC slows an acquisition or keeps users from the microscope | Disturbed experiments, blocked access | Analysis runs on a separate workstation (NFR-11, question 7); scheduled runs also use reduced process priority |
| An image never reaches the analysis workstation | Missed QC | The facility's QA hub lists filed images without a result (its requirement ANA-13); trend reports show gaps |
| The local database on the workstation is lost with a disk failure | Loss of QC history (GLP record loss) | Scheduled, checksum-verified backups to a network folder with retention (AUT-07); restore drill in V&V |
| GLP expectations exceed what a desktop tool can enforce (e.g. OS account control, clock integrity) | Audit findings | Document the procedural controls the facility provides (accounts, clock sync, folder permissions) in the validation records (QA-07); the tool records identity, host, and time but does not replace them |

---

## 8. Open questions for stakeholders

1. **Modalities:** *Answered 2026-11-11 to 2026-11-13:* point-scanning and spinning-disk confocal are in scope; resolution-enhanced modes (NSPARC SR, Live-SR) keep a theoretical comparison (THE-08, THE-09); **multiphoton is in scope** (THE-10). Light-sheet stays out of scope for v1.0.
2. **Beads:** *Answered 2026-11-12:* 100 nm TetraSpeck beads, all instruments imaging the same slide. *Open:* the catalogue number (expected 2026-11-16), to record the exact bead size and dye spectra in the profiles.
3. **Instruments:** *Partly answered:* bead stacks have been supplied from the Leica SP8, Zeiss LSM 980, Nikon AX R (NSPARC), and a CSU spinning disk (T0.3). *Open:* which instrument is onboarded first for the M5 beta, and which multiphoton system (and a bead stack from it).
4. **Distribution:** *Answered 2026-11-13:* writing to network folders is the v1.0 solution. Email, Teams, or Slack would need IT involvement and stay out of scope.
5. **Regulatory context:** *Answered 2026-11-13:* formally internal QC, but the tool shall **conform to GLP** (OECD GLP principles and Advisory Document No. 17). This adds the QA requirements in §3.10 and sets the rigour of the audit trail, approvals, and V&V sign-off.
6. **Spec limits:** *Answered 2026-11-13:* facility-determined limits for now. No default limits are shipped; a session with no limits and no control limits yet is reported as NOT EVALUATED. Published guidance (e.g. QUAREP-LiMi) may be cited in the profiles but is not applied automatically.
7. **Deployment:** *Answered 2026-11-13:* the tool runs on **each acquisition PC**, each with its own local database. *Changed 2026-12-22:* the tool runs on **one analysis workstation away from the microscopes**, so that analysis does not block access to them; images reach it through a network folder, and one local database holds all instruments, told apart by the profile's instrument ID (NFR-11). Reports, status files, and database backups go to network folders (AUT-07). Cross-instrument views read the network outputs, not a shared database.
8. **Spelling:** *Answered 2026-11-13:* *Levey-Jennings* in full in the UI and reports; *LJ* is acceptable as an abbreviation.

---

## 9. References (for implementation)

- Cole, R. W., Jinadasa, T., & Brown, C. M. (2011). Measuring and interpreting point spread functions to determine confocal microscope resolution and ensure quality control. *Nature Protocols*, 6, 1929–1941.
- Gibson, S. F., & Lanni, F. (1992). Experimental test of an analytical model of aberration in an oil-immersion objective lens used in three-dimensional light microscopy. *JOSA A*, 9(1), 154–166.
- Theer, P., Mongis, C., & Knop, M. (2014). PSFj: know your fluorescence microscope. *Nature Methods*, 11, 981–982.
- Faklaris, O., et al. (2022). Quality assessment in light microscopy for routine use through simple tools and robust metrics. *J. Cell Biol.*, 221(11). (MetroloJ_QC)
- QUAREP-LiMi working group publications on microscope QC.
- Westgard, J. O., et al. (1981). A multi-rule Shewhart chart for quality control in clinical chemistry. *Clin. Chem.*, 27(3), 493–501.
- Levey, S., & Jennings, E. R. (1950). The use of control charts in the clinical laboratory. *Am. J. Clin. Pathol.*, 20(11), 1059–1066.
- Sheppard, C. J. R. (1988). Super-resolution in confocal imaging. *Optik*, 80(2), 53–54. (Image scanning, THE-09)
- Müller, C. B., & Enderlein, J. (2010). Image scanning microscopy. *Phys. Rev. Lett.*, 104, 198101. (THE-09)
- Zipfel, W. R., Williams, R. M., & Webb, W. W. (2003). Nonlinear magic: multiphoton microscopy in the biosciences. *Nat. Biotechnol.*, 21(11), 1369–1377. (Two-photon FWHM formulas, THE-10)
- OECD (1998). OECD Principles on Good Laboratory Practice. *OECD Series on Principles of GLP and Compliance Monitoring*, No. 1.
- OECD (2016). Application of GLP Principles to Computerised Systems. *OECD Series on Principles of GLP and Compliance Monitoring*, No. 17.
