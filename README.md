# WSL_Programmatic_ASTRA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (label model)` |
| Learning paradigm (method) | weakly_supervised |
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
| Data | Crop36 Fashion binary task, R18 features, 10 synthetic LFs + 100-crop dev set |
| Verdict | **pass** - converged, above majority vote |
| Metric | test accuracy (binary) = **0.7661** (reference: chance / trivial baseline = 0.7272) |
| Training loss, first 10 % → last 10 % | 0.50621 → 0.02265 |
| Compute | 0.001 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

ASTRA (Karamanolakis et al. 2021): student MLP + rule attention network (per-LF attention from the student's hidden layer, sigmoid); teacher soft label = attention-weighted LF votes + uniform student vote, trained on the 100-crop dev set (CE) and on the unlabelled crops (minimum entropy); the student is self-trained on the teacher's soft labels; 5 rounds; 7333 unlabelled / 1851 test crops; given LFs: coverage 0.47, accuracies 0.44-0.81; logged loss = rule attention network loss; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/wsl_prog.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/wsl_prog.py --model astra
python - <<'EOF'
import json; print(json.load(open("runs/wslb_astra/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
