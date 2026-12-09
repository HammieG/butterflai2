# ButterflAI Week 8a — short talk draft

Development results only; I will update this after the official Week 8b reveal and confirm the presentation format and timing with the instructors.

## My question and method

I asked whether neural or hybrid latent-field models predict sunspot groups better than the classical model. I compared 11 one-setting changes using 18 development wings, scored cycles 14/19/21, and kept the same s ∈ [−6, +11] year window.

## My development results

*Show notebook Figure 9; lower NLL is better, and longitude scores have separate units.*

My parametric candidate improved NLL by 2.58 nats per hemicycle-year, beyond the 1.00 uncertainty floor, while the neural and hybrid candidates remained ties with the reference. I expected bigger networks to help, but neither improved the held-out score under this training budget.

## My reliability checks

*Show notebook Figures 10 and 12.*

My selected candidates' mesh changes stayed below 0.000511 nats per hemicycle-year, and I did not detect a reliable improvement from the leaked clock. My generated wings finished 1.51 years apart versus 0.49 in the observations, suggesting the model misses some shared timing.

## My limits and next step

I treat the ranking as provisional because I selected models on these development folds, and my generation comparison uses cycle 14 draws versus nine observed development cycles. I have frozen one candidate per class before the amplitude-stratified reveal of cycles 16/20/22, which remain sealed.

Sources: my [executed notebook](08a_train.ipynb), [per-wing score report](scoreboard2_report_HammieG.json), and [candidate mesh checks](candidate_mesh_stability.json).
