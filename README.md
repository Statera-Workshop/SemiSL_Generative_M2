# SemiSL_Generative_M2

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 R18 features, 10 % labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | test top-1 (36 classes, R18 features) = **0.7521** (reference: chance / trivial baseline = 0.7026) |
| Training loss, first 10 % → last 10 % | 2.15137 → 0.08025 |
| Compute | 0.021 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

M2 (Kingma et al. 2014) on R18 features (PCA 50, standardised): q(y|x), q(z|x,y), p(x|y,z) Gaussian, latent 16; labelled ELBO + unlabelled ELBO marginalised over y + alpha 0.1 N CE; 2671 labelled / 26716 crops (R18 features, PCA 50), 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b5.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b5.py --model m2
python - <<'EOF'
import json; print(json.load(open("runs/semib_m2/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
