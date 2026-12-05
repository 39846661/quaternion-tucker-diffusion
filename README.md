# Gauge-Constrained Randomized QSVD Diagnostics

Code, data, and LaTeX sources for

> **A Gauge-Constrained Randomized QSVD Framework for Channel-Coupled
> Spectral Diagnostics of Quaternion Low-Rank Operators**
>
> submitted to *Journal of Scientific Computing*.

This repository is kept text-only for fast browsing. The compiled PDFs,
publication figures, and USC-SIPI test images are shipped in
`supplementary_material.zip` accompanying the submission.

## Repository layout

```text
README.md                    this file
requirements.txt             Python dependencies
run_all.py                   one-click reproduction driver
explore_theorem2.py          core quaternion/QSVD/gauge library
verify_*.py                  self-contained verification scripts
generate_figures.py          figures 1-7
generate_additional_figures.py  figures 8-17
data/*.json                  frozen numerical output of every script
paper/
  manuscript_springer.tex    JSC submission source (svjour3)
  supplementary_proofs.tex   full proofs S.1-S.10
```

## Requirements

```bash
pip install -r requirements.txt
```

Python >= 3.10 is required. No GPU or external service is needed for the
main verification scripts. The trained-denoiser experiment uses PyTorch.

## Reproducing the results

```bash
# full run (includes the trained-denoiser experiment)
python run_all.py

# fast run (skips the trained-denoiser experiment)
python run_all.py --fast
```

To run a single experiment, call the corresponding script directly, e.g.

```bash
python verify_na_additions.py
python generate_figures.py
```

All random seeds are fixed at the top of each script. Re-running a script
reproduces the corresponding JSON file up to floating-point round-off.
Wall-clock timings are environment dependent and are not expected to match
bit-for-bit.

## Figures and test images

The publication figures are generated as PDF files by the two
`generate_*.py` scripts. The three USC-SIPI colour test images used by
`verify_realimage_pretest.py` are included in `supplementary_material.zip`;
place them in `images/` before running that script.

## Notes

- Standard RGB images violate the Q-proper premise and are used only as an
  applicability-boundary negative control, not as confirmatory evidence.
- The quaternion covariance implementation in `verify_realimage_pretest.py`
  is validated internally against the direct patchwise outer-product
  construction in the real representation (residual < 1e-15).
