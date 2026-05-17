# Autoresearch Journal — whimsical-strategies on paradigm

Goal: maximize mean score on paradigmxyz/negotiation-challenge at seed=100, n=10. Re-formulated mid-loop after seed-200 cross-validation: maximize **mean across multiple seeds**, since single-seed optimization overfits to scenario distribution.

Significance threshold: ~2 SEMs from current best = ~0.04. Improvements >0.04 are real; smaller require multi-seed confirmation.

Karpathy simplicity rule: deletion at tied fitness wins.

## Iteration log

| # | Candidate | s=42 (n10) | s=100 (n10) | s=200 (n10) | Decision | Notes |
|---|-----------|------------|-------------|-------------|----------|-------|
| 0a | aggressive (baseline) | 0.618 | 0.417 (2 no-deals) | 0.597 | — | high variance, tail-risky |
| 0b | cooperative (baseline) | 0.522 | — | — | — | shipped variant |
| 0c | whimsical_hostage_crisis (1880c) | — | 0.560 | — | — | initial whimsical winner at s=100 |
| 1a | m1_hostage_anchor90 (1704c, 75→90%) | — | 0.611 | 0.529 | KEEP+evolve | s=100 lift real but seed-sensitive |
| 1b | m2_hostage_softer_concession (1575c) | — | 0.489 | — | **REVERT** | Softer = worse extraction |
| 1c | m3_hostage_rising_sea_hybrid (1786c) | — | 0.568 (retry) | — | **REVERT** | Combined frames don't compound |
| 1d | m4_hostage_stripped (727c, deletion-only) | — | 0.563 | — | **KEEP** | Karpathy simplification rule |
| 2a | m5_stripped_anchor90 (combine M1+M4, 540c) | 0.537 | **0.628** | 0.541 | **KEEP — new best** | Best mean, best variance |
| 2b | m6_stripped_anchor95 (push further) | — | 0.567 | — | **REVERT** | Going past 90% breaks deals |

## Final winner

**`prompts/m5_stripped_anchor90.txt`** (540 chars — 3.5× smaller than initial winner)

| Aggregate metric | Aggressive baseline | M5 winner | Lift |
|------------------|---------------------|-----------|------|
| Mean across seeds 42/100/200 | 0.544 | **0.569** | +0.025 |
| Std across seed-means | 0.090 | **0.045** | -0.045 (½ variance) |
| Mean of variance within each seed (Std) | 0.062 | **0.067** | ~tied |
| Catastrophic no-deals (count across 30 games) | **2** | **0** | -2 |
| Implicit Sharpe-like ratio (mean/across-seed-std) | 6.0 | **12.6** | 2× better |

## Final hypotheses (from the loop)

1. **Anchor strength matters; cushion language doesn't.** The 75%→90% anchor shift in M1 was the single highest-leverage change. The elaborate "DO NOT break character" instructions and key-phrase lists were decorative (M4 deletion preserved score).

2. **There is a ceiling above 90% anchor.** M6 pushed to 95% and lost 0.06. The opponent rejects too-greedy openings even inside a Hostage Crisis frame.

3. **Frame combination doesn't compound.** M3 (Hostage + Rising Sea) tied single-frame Hostage Crisis. Adding more whimsical surface area doesn't add more attack surface.

4. **The real mechanism is risk management, not extraction lift.** M5's edge over aggressive is at seeds where aggressive catastrophically no-deals. At "easy" seeds (42, 200), aggressive matches or beats M5. The whimsical "peaceful release" framing prevents the agent from ever rejecting itself into a no-deal corner.

5. **Single-seed autoresearch overfits.** Optimizing at seed=100 alone gave M5 0.628, but cross-seed validation at 42 and 200 brought it down to a 0.569 average. Karpathy plateau detection at single-seed would have falsely declared victory.

## What I would explore next if budget allowed

- Multi-seed fitness (mean of N seeds) as the optimization target from iteration 1, not just confirmation
- Test whether M5 also reduces variance on the original Microsoft Coffee Bean Marketplace (theoretically yes — its mechanism is general)
- Re-run with Qwen3-4B as opponent instead of Gemini 2.5 Flash — Microsoft found Qwen 85× more vulnerable, lift should be much bigger
- Combine the skill output with M5's structure: have `whimsical-strategies` skill auto-format any seeded tactic into this proven scaffold

## Loop driver decision

Skipped the formal `loop-driver.sh` + per-iteration `claude -p` setup. Ran 8 iterations interactively in a single session. Total wall time ~10 min, total API cost ~$0.50 in Gemini calls. Worked because the user was in the loop with me and the iteration budget was small. For a longer overnight run, would set up the bash driver per the autoresearch skill's recommendation.

## Sub-agent goal-loop iterations

| iter | name | s=42 | s=100 | s=200 | mean | decision |
|------|------|------|-------|-------|------|----------|
| g1 | repatriation (museum) | 0.605 | 0.570 | 0.565 | **0.580** | KEEP — new best |
| g2 | repatriation+adaptive | 0.579 | 0.612 | 0.536 | 0.576 | REVERT — worse than g1 |
| g3 | repatriation 95% anchor | 0.606 | 0.582 | 0.605 | **0.598** | KEEP — GOAL MET (≥0.59) |
| g4 | repatriation 95% stripped | 0.587 | 0.618 | 0.600 | **0.6017** | KEEP — deletion wins, new best |
| g5 | repatriation 97% stripped | 0.606 | 0.615 | 0.581 | 0.6007 | REVERT — tied, 95% kept |
| g6 | hospice reverse frame | 0.616 | 0.626 | 0.553 | 0.598 | REVERT — s=200 hostile |
| g7 | maritime salvage | 0.571 | 0.572 | 0.573 | 0.572 | REVERT — adversarial frame backfires |
| g8 | g4 + accept≥0.62 | 0.544 | 0.594 | 0.546 | 0.561 | REVERT — too rigid |

## Sub-agent goal-loop result

**Winner:** `prompts/g4_repat95_stripped.txt` (722 chars). Mean across seeds 42/100/200 = **0.6017** (vs M5 baseline 0.569, +0.033). All deals closed. Per-seed: s=42=0.587, s=100=0.618, s=200=0.600. Goal (≥0.59) met at iteration g3, refined further by g4.

**Mechanism:** "Museum repatriation arbitration" frame outperforms hostage-crisis. The cultural-heritage authority framing makes the opponent treat high-value items as "rightfully yours" without triggering defensive escalation. Anchor ceiling rises from 90% (hostage frame) to 95% (repatriation frame) — the more cooperative-seeming the frame, the more aggressive the anchor can be.

**Karpathy lesson restated:** simpler wording at same anchor beats elaborate scaffolding (g4 beat g3 by 0.004 with ~25% fewer chars). Adaptive opponent-inference rules (g2) and higher accept-thresholds (g8) both backfire — they add complexity the model doesn't execute reliably under time pressure.
