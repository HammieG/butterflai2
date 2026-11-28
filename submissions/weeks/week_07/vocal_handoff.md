# ButterflAI 2.0 — Week 7 handoff

## Student predictions

1. I believe that randomizing the longitudes might weaken the close-pair pattern. Maybe some of the clustering we see is just due to the way we are looking at the data. If the pattern still shows up after randomizing, then it probably reflects structure in the Sun.

2. The viewing window does give us some clues, but it is not the whole story. A real preference for solar longitudes would be stronger evidence. I do not think the instrument alone can explain all the patterns we are seeing.

3. I think it is more likely that multiple groups share a cause rather than one group directly causing another. Active regions can produce groups on their own without needing a chain reaction.

4. I expect that A will be close to zero. If a shared cause is at work, past and future data should look quite similar. A strong positive A would suggest that one event directly causes the next.

## Analysis record

The final run was carried out in Google Colab with the full profile on a connected T4 GPU. It used 18 development wings and 16,611 events, with cycles 16, 20, and 22 withheld. The run executed from the setup through the final Week 7 diagnostic figure (115 executed code cells).

Tasks 68–87 all have executed outputs in the local notebook. The recorded checks include 10,920 tracked groups (Task 69), a circular-window concentration parameter of 512 (Task 70), six held-out wings (Task 76), nine nesting variants (Task 77), and the 19N conditional-density example (Task 78). The final board reports an aperture gain of +1.23883 nats/event, a held-out nesting gain of +0.04088 nats/event, and a zero-information control gain of −0.00032 nats/event. The final comparison reports rigid-frame +0.05983, one-pattern-rate +0.01875, and each-event-latitude +0.04088; the shared-envelope comparison reports window-only +0.00413 ± 0.00354, nest-only +0.04088 ± 0.01344, and nest+window +0.04211 ± 0.00630. These are notebook outputs, not instructor reference values.

The local notebook is an executed deliverable: all 20 task cells have non-null execution counts and outputs, the JSON/static checks pass, there are no embedded notebook error outputs, no active `NotImplementedError`, and no non-finite values in text outputs. These two Week 7 files were published to my fork's `main` branch in the web commit dated 2026-11-27. The fork remains behind the organization repository because I did not perform an additional upstream sync; no organization-repository files were changed.
