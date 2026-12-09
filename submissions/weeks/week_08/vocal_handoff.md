# Week 8a HANDOFF

I used assistant-written code and example wording; the predictions and reflections below are my supplied or approved responses. My initial reasoning is lightly copyedited for spelling and clarity.

## My reasoning before the run

- If I change network size and inputs together, I cannot tell which helped; I would test them separately.
- Using identical data and weights, I would compare predictions and losses before training.
- I would keep the emission rule fixed so I can attribute a score change to how I modeled the field.

## My recorded predictions

| Question | My prediction before scoring |
|---|---|
| Best change | I expected increasing network size to help most, by about 1 nat per hemicycle-year, while recognizing an overfitting risk. |
| My added knob | I expected a smaller learning rate to help, although it might need more training steps. |
| Resolution | I thought a coarse grid could miss predicted events and make the score look artificially good; my tutor clarified that this means underestimating the integrated expected count. |
| Alignment leak | I predicted about 1 nat per hemicycle-year because the clock had already seen information from the scored cycle. |
| Independent wings | I thought the wings might finish too far apart because they do not follow a shared solar cycle. |

## My approved reflections

- I expected bigger networks to help, but neither improved the held-out score under this training budget.
- I expected an improvement, but the difference is too small compared with normal variation to claim one.
- I overestimated the gain, and I did not detect a reliable improvement from using the leaked clock.
- My prediction was supported because the generated wings finished too far apart, suggesting the model misses some shared timing.

The second reflection concerns the smaller-learning-rate gain of −0.12187 against a 1.00190 uncertainty floor. I adopted example wording for these reflections.

## My verified run

| Setting | Record |
|---|---|
| Compute | Google Colab T4; full profile; seed 42 |
| Development | 18 hemispheric cycles; scored folds 14, 19, 21; validation cycle 13 |
| Neural budget | 315 epochs for the menu, fixed before scoring |
| Window and grid | Pure-shift years s ∈ [−6, +11]; latitude 0–60°; 201 × 241 grid |
| Metrics | Ground NLL: nats/hemicycle-year; time-rescaling KS; longitude mark: nats/event |
| Controls | Fold-derived clock and scalers; own strictly past history; fixed emission |
| Checks | Zero identical-weight prediction/loss differences; 11 validated cache hits; no notebook error outputs |

My provisional candidate summary is below; the [score report](scoreboard2_report_HammieG.json) contains every scored wing and all 12 rows.

| Candidate | Mean NLL (between-wing SD) | Paired gain ± SE | Floor | Verdict |
|---|---:|---:|---:|---|
| Parametric | −38.58081 (28.32842) | +2.57765 ± 0.39364 | 1.00190 | Better |
| Neural, saturating pool | −36.01247 (27.77620) | +0.00932 ± 0.04395 | 1.00190 | Tie |
| Hybrid | −35.86066 (27.46924) | −0.14250 ± 0.14333 | 1.00190 | Tie |

These columns use nats/hemicycle-year; the unchanged mark gain is separately 0.03425 nats/event. My three choices are frozen in [candidates.json](candidates.json).

- My maximum selected-candidate mesh swing is 0.000511, below the floor; circular masses stayed approximately 1 on 360, 720 and 1440 nodes.
- My alignment-control gain is +0.0090 ± 0.0197 nats/hemicycle-year, with a 2.2-day mean clock shift.
- My generated median wing-end gap is 1.51 years versus 0.49 in the observations; this compares 24 draws conditioned on cycle 14 with nine observed development cycles.

## Limits and next session

I use first observations as event-time proxies, assume complete exposure for this catalog, and apply within-day jitter for the KS diagnostic. The generation comparison is illustrative and does not establish a causal mechanism.

I have kept cycles 16, 20 and 22 sealed; their selection was stratified on area-record amplitudes. Week 8b is not yet released, so I still need its pre-reveal decision rule and an independent vocabulary check on “test set” and “pre-registration.”

My [short talk draft](presentation_draft.md) uses these development results; the final presentation still needs the reveal and confirmation of its format and timing.

Sources: [official Week 8a notebook](https://github.com/SwRI-IDEA-Lab/butterflai2/blob/b19e4f1/weeks/week_08/08a_train.ipynb), [candidate mesh readback](candidate_mesh_stability.json).
