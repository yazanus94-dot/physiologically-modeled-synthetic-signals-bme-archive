# Biomedical Signals Archive (Historical)

**Status: historical archive — not the active project.**

This repository preserves an early ZIP snapshot:
`Physionet-ECG-af-Classifier_Aljabari_Proj.zip`, containing a single-lead ECG
rhythm-classification pipeline (Normal / AF / Other) with a PhysioNet/CinC
2017-style structure.

## Maintained projects

- **Active portfolio project:**
  [physiologically-modeled-synthetic-signals-bme](https://github.com/yazanus94-dot/physiologically-modeled-synthetic-signals-bme)
- **Extracted, CI-backed ECG pipeline:**
  [Physionet-ECG-AF-Classifier](https://github.com/yazanus94-dot/Physionet-ECG-AF-Classifier)

Use those repositories for current source, documentation, tests, and issues.
This archive is retained for provenance only and is not maintained.

## What is inside the ZIP

The archive contains a Python package (`ecgaf`), a synthetic ECG generator,
feature extraction, a Random Forest evaluation pipeline, tests, and demo
reports. The extracted version in `Physionet-ECG-AF-Classifier` is the
maintained copy.

## Scope and limitations

- This is a self-directed educational/research portfolio project.
- It is **not** an official PhysioNet Challenge entry.
- Synthetic results are not clinical validation; real-data metrics require the
  public PhysioNet dataset.
- No dataset is redistributed here.
- No clinical use is claimed or supported.
