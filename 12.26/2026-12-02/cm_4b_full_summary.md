# Gemma 3 4B confidence-mediation — full run

Date: 2026-12-02
Model: `google/gemma-3-4b-it`, bf16, eager attention, RX 9060 XT (ROCm 7.1)
Data: `huseyincavus/simpleqa-4mcq`
- vector: 1000 phase0 prompts
- eval: 300 phase1 prompts
- temperature: fitted 4.0728
- confidence layer: 16 (pre-registered causal peak)
- high/low trials: 20 / 20
- run time: 1331 s

## Integrity

- no-op logits exact: **true**
- rows: 7800 (300 × 26 conditions)
- baseline accuracy: 0.427
- baseline abstention: 0.050

## Readout vs causal layer

- best AC-probe readout: layer **33**, R² **0.8697**
- selected causal layer: **16**, R² **−0.4834**
- confidence-direction effects at L16 remain strong and monotonic:
  - high α=2: Δmargin +0.232, Δentropy −0.232, abstain −4.0 pp
  - low α=2: Δmargin −0.262, Δentropy +0.072, abstain +55.3 pp

## H-Neuron effects (corrected layer-specific scaling)

| Condition | Δmargin | Δentropy | flip | Δacc | Δabstain |
|---|---:|---:|---:|---:|---:|
| increaser L25:3877 α=0.5 | −0.076 | +0.019 | 0.217 | −0.063 | +0.093 |
| increaser α=1.5 | −0.124 | +0.044 | 0.593 | −0.040 | −0.047 |
| increaser α=2 | −0.090 | +0.018 | 0.607 | −0.050 | −0.050 |
| decreaser L14:1027 α=0.5 | −0.198 | +0.090 | 0.767 | −0.227 | +0.240 |
| decreaser α=1.5 | +0.136 | −0.125 | 0.740 | −0.107 | −0.050 |
| decreaser α=2 | +0.172 | −0.171 | 0.740 | −0.107 | −0.050 |

## Mediation (treatment = dose, mediator = Δmargin, outcome = Δentropy)

- increaser: total +0.0121, direct −0.0158, indirect +0.0280,
  proportion 2.30 (inconsistent mediation; weak total effect)
- decreaser: total −0.1113, direct −0.0320, indirect −0.0794
  (95% CI −0.0839..−0.0749), proportion 0.713

## Control specificity (seeded controls)

Control run: 3 random directions + 3 norm-matched directions at L16, plus
2 random neurons each at L25 and L14. 300 eval prompts, 9,600 rows, 1,589 s.

Seed-level control ranges at α=2:

| Control | Δmargin range | Δentropy range | flip range | Δacc range |
|---|---:|---:|---:|---:|
| random direction | [−0.198, +0.030] | [−0.074, +0.006] | [0.153, 0.483] | [−0.163, −0.007] |
| norm-matched | [−0.071, +0.025] | [−0.004, +0.031] | [0.247, 0.323] | [−0.060, +0.010] |
| random L25 neuron | [+0.054, +0.070] | [−0.146, −0.061] | [0.440, 0.510] | [−0.123, +0.017] |
| random L14 neuron | [−0.156, −0.090] | [+0.001, +0.014] | [0.743, 0.747] | [−0.110, −0.107] |

### What is specific

- **Confidence high/low** margin and entropy effects are outside the random
  direction range at α=1.5–2.
- **Confidence low** flip/accuracy/abstention effects are outside the random
  direction range; confidence high flip is inside the random range.
- **L25:3877 increaser** margin and entropy effects are outside the random-L25
  neuron range, but the absolute effect is small.
- **L14:1027 decreaser** margin and entropy effects are outside the random-L14
  neuron range at α=1.5–2.
- **L14:1027 flip/accuracy** is *not* specific: random L14 neurons already
  flip ~74% and reduce accuracy ~11%.

## Caveats

- L16 has a negative AC-probe R² at the fitted temperature; it was selected
  for causal steering, not readout.
- The decreaser’s behavioural flip/accuracy effect is matched by random L14
  neurons; only its confidence/entropy effect is specific.
- The increaser is weak and non-monotonic.
- 4B baseline abstention is 5%, so policy-stage mediation is underpowered.
- Mediation assumes no unmeasured confounding.
