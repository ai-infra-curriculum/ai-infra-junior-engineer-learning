# Research Proposal — Junior AI Infrastructure Engineer — 2026-12

Format: **curriculum-plan v2** (per-role manifest at `manifest/curriculum_plan.junior-engineer.manifest.json` in the content-generator repo).

## Summary

- Baseline requirement count: **15**
- Additions: **0**
- Updates: **0**
- Removals: **0**

## Continuity check

Validator did not flag this delta for explicit approval.

Validator notes:

_(none)_

## Rationale

Stabilization cycle following the first-ever threshold-crossing promotion in November 2026. A ~30-day refresh sweep (2026-09-01 → 2026-12-01) added 10 fresh postings (p69 Rivian, p70 Comcast, p71 Zoom, p72 CoreWeave, p73 ServiceNow Moveworks, p74 ESRT, p75 Bask Health, p76 Avēsis, p77 Stermedia, p78 GM) for a rolling cumulative sample of 78. Vector/RAG — the signal that triggered last cycle's promotion — stayed essentially flat on the cumulative lenient count: 25/78 = 0.321 vs 22/68 = 0.324, still above the 0.30 addition threshold. Strict required-only drops to 22/78 = 0.282 (down from 20/68 = 0.294), fractionally below the strict interpretation. The fresh December sample tilt was 3/10 (2 required: ESRT and Avēsis; 1 preferred: Bask), a notable reversion from November's 8/10 — which this cycle confirms was partly fresh-sample composition rather than a secular 50%+ shift. The November promotion (req-018 from level-30 linked to level-10 covered via one new mod-004 exercise at the awareness layer) remains correctly scoped. No other watched signal crossed threshold: LLM serving 15/78 (0.192, up fractionally from 0.176 via Zoom required + CoreWeave/Stermedia preferred), GPU/CUDA 16/78 (0.205, up from 0.191 via Zoom required + CoreWeave/GM preferred), GitOps 12/78 (0.154, up from 0.132 via Comcast ArgoCD/Kargo required + ServiceNow/Stermedia preferred). Agentic AI / MCP / tool-calling continues to grow in the fresh sample (6/10 this cycle, reproducing November's 5-6/10) but was flagged last cycle as a watch item still bundled with RAG in most postings — not yet a distinct threshold-candidate signal. OpenTelemetry notable: 2/10 fresh (ServiceNow required for OTel-native observability, CoreWeave preferred) — second consecutive cycle with OTel mentions at the junior tier, now 3/78 cumulatively. All of these remain below the 0.30 addition threshold and continue to be owned at their higher-level repos per the ownership rule. Per the continuity bias and the output-contract steady state, the delta contains zero additions / zero updates / zero removals — the November promotion already captured the only threshold-crossing signal and no new threshold has been crossed this cycle. The research-packet JSON and JOB_REQUIREMENTS.md are updated with the 10 new postings and refreshed frequency counts, but no curriculum changes are proposed.

## How to apply (after approval)

```sh
aicg org plan-delta-apply \
  --role junior-engineer \
  --delta .aicg/curriculum-plan-delta-v2.json
```

The CLI re-validates the delta against the current baseline. If the validator's flags or rejects have changed since this proposal was written (e.g., new postings landed in another role), the apply will surface them before writing.
