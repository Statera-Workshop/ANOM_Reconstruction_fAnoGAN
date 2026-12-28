# ANOM_Reconstruction_fAnoGAN

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `monitoring.anomaly_ood` |
| Learning paradigm (method) | unsupervised |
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
| Data | Crop36 anomaly split |
| Verdict | **pass** - converged, AUROC above 0.6 |
| Metric | AUROC = **0.9901** (reference: chance / trivial baseline = 0.5) |
| Training loss, first 10 % → last 10 % | 0.33526 → 0.08963 |
| Compute | 0.013 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

f-AnoGAN (Schlegl et al. 2019): WGAN-GP (DCGAN 64 px, lambda 10, 5 critic steps) on normal crops, then an izi_f encoder (||x - G(E(x))||^2 + 1.0 x critic-feature residual); score = the same. Logged loss = encoder loss (GAN losses logged separately); 7433 normal train crops, test 6699 (4848 anomalous); 1 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/unsup_b.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/unsup_b.py --model f_anogan
python - <<'EOF'
import json; print(json.load(open("runs/unsb_f_anogan/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
