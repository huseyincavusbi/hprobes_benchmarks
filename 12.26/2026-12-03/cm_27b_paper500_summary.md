# Gemma 3 27B confidence/abstention — Pipeline A

Date: 2026-12-03
Model: `google/gemma-3-27b-it`
Precision: bf16
Attention: SDPA
Layer: L31 (paper causal layer)
Data: SimpleQA 4MCQ, 1000 phase0 + 500 phase1
Conditions: 34 (baseline, no-op, confidence high/low × 4 doses,
3 random + 3 norm control seeds × 4 doses)
Rows: 17,000
Runtime: 3,343.8 s (55m 44s)

## Baseline

```text
accuracy:   37.8%
abstention: 35.0%
margin:     +0.046
entropy:    1.496
no-op:      exact
```

## Confidence direction

| Condition | Δmargin | Δentropy | flip | Δacc | Δabstain |
|---|---:|---:|---:|---:|---:|
| high α=0.5 | +0.034 | −0.004 | 0.080 | +0.044 | −0.070 |
| high α=1.0 | +0.074 | −0.011 | 0.188 | +0.088 | −0.160 |
| high α=1.5 | +0.120 | −0.024 | 0.274 | +0.118 | −0.238 |
| high α=2.0 | **+0.171** | −0.045 | 0.322 | +0.132 | **−0.280** |
| low α=0.5 | −0.031 | +0.002 | 0.092 | −0.040 | +0.084 |
| low α=1.0 | −0.062 | +0.003 | 0.162 | −0.074 | +0.152 |
| low α=1.5 | −0.093 | +0.002 | 0.242 | −0.110 | +0.224 |
| low α=2.0 | **−0.124** | +0.001 | 0.324 | −0.162 | **+0.310** |

Dose-response is monotonic in margin and abstention.

## Control specificity

At α=2:

```text
real high:          Δmargin +0.171, Δabstain −0.280
real low:           Δmargin −0.124, Δabstain +0.310
random directions:  |Δmargin| ≤ 0.036, |Δabstain| ≤ 0.080
norm-matched:       |Δmargin| ≤ 0.031, |Δabstain| ≤ 0.088
```

The real direction is roughly 4–5× the control range on margin, and
3.5–4× on abstention.

## Layer structure

```text
selected causal layer: L31, R² 0.537
best readout layer:    L60, R² 0.905
```

Causal steering layer ≠ best readout layer, matching the 4B dissociation.

## Mediation

Single mediator: net confidence redistribution

```text
M1 = Δ(max real confidence) − Δ(abstention confidence)
treatment = signed confidence dose
outcome = abstain
cluster bootstrap over 500 prompts, 500 resamples
```

Result:

```text
n_obs = 4,500
n_clusters = 500
total effect     = −0.7503
direct effect    = −0.2108
indirect effect  = −0.5991
proportion       = 79.9%
indirect 95% CI  = [−0.8048, −0.4264]
```

So confidence redistribution accounts for ~80% of the abstention effect
in this single-mediator model. The residual ~20% includes the policy-shift
pathway and unmodeled mechanisms.

Kumaran et al. report 67.1% confidence redistribution and 26.2% policy
shift. We have not yet estimated the policy-shift mediator, so the two
numbers are not directly comparable.

## Timing

```text
gate100:     951.5 s  (15m 52s)
paper500:  3,343.8 s  (55m 44s)
total A:   ~71m 36s
eval rate:  ~5.5 rows/s
```

## GPU/CPU

```text
GPU memory:        54.2 GB
mean power:        183.8 W
max power:         326 W
temperature:       44–51°C
SM clock:          1350–1410 MHz
sw_power_cap:      ~13% of eval samples
thermal throttle:  none
CPU steal:         0%
CPU cgroup throttle: none
```

## Caveats

- 500 prompts, one model, one prompt template.
- SDPA used for A; hprobes published protocol uses eager attention.
- Single-mediator analysis; policy shift not yet estimated.
- L31 was fixed from the paper; no causal layer sweep.
- Not an exact Kumaran replication: reimplemented prompt, shuffle seed,
  temperature fitting, and mediation estimator.
- Controls are random directions and norm-matched directions; no
  same-layer random-neuron controls because no H-Neurons are in this run.

## Artifacts

```text
cm_27b_paper500.jsonl
cm_27b_paper500_metrics.json
cm_27b_paper500.log
gpu_metrics_20261203_075115.csv
cpu_metrics_20261203_080120.csv
cm_27b_2026-12-03_artifacts.tar.gz
```
