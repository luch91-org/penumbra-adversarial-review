# Penumbra · AdversarialReview

> Part of [**Penumbra**](https://github.com/luch91/penumbra) -- a grimoire of GenLayer Intelligent Contract primitives that treat AI-validator disagreement as a measurement instrument, not a bug. This repo holds one primitive, extracted so it can be deployed, forked, and reused independently. The parent repo has the full 20-primitive catalog, the thesis, and cross-primitive design docs (CLAUDE.md, DECISIONS.md).

### 11. AdversarialReview ✅ `contracts/adversarial_review.py`
- **Purpose.** Decide a contested claim by staging a debate rather than a single judgment.
- **Consensus.** `non_comparative`: the claim alone is the deterministic input; the leader constructs both a steelmanned pro case AND a steelmanned con case AND rules on them in one call, and validators verify the whole package's integrity (both cases genuine and substantive, the ruling actually follows from comparing them, the margin doesn't contradict the rationale) against fixed criteria.
- **State.** Append-only `DynArray[Case]` (claim, winner, margin_milli, pro_case_hash, con_case_hash) -- the full case text is returned transiently but not stored on-chain, the same digest-on-chain pattern ProofCarryingAnswer uses for its proof.
- **API.** `adjudicate(claim) -> winner` · `count()` · `get(id)`.
- **Reuse.** Grant review, content appeals, any "steelman both sides" decision.
- **Note.** Live-verified with a genuinely contested claim ("remote work is better for productivity than office work") -- the leader produced two substantive, distinct steelmanned cases and ruled `winner:"con", margin_milli:180` (a close call, correctly reflected in both the margin and the rationale), MAJORITY_AGREE.

## Deployed (studionet)

- **Address:** `0x11442B968334d36C8b8A9EF6a30D2c159A1BB0B4`
- **Deploy tx:** `0x0bd9add453de03285d0b4d3482b37f48717a7dbc83cb6fb04935bcbc4e40a60a`
- **Constructor args:** (none)

Studio's sandbox state can reset between sessions -- if this address no longer resolves, redeploy from `contracts/adversarial_review.py` with the same constructor args.

## Build & test

Targets the `py-genlayer` runner, pinned to a runner hash (see the `# { "Depends": ... }` header in `contracts/adversarial_review.py`) -- floating tags like `py-genlayer:test` are rejected at deploy, since every validator must resolve to the same runner binary or consensus breaks.

- **Studio:** paste `contracts/adversarial_review.py` into [studio.genlayer.com](https://studio.genlayer.com), deploy, and exercise the read/write methods directly.
- **CLI:** `genlayer deploy --contract contracts/adversarial_review.py --args ...`
- **Tests** (requires Python 3.12+):
  ```bash
  conda create -n genlayer python=3.12 -y && conda activate genlayer
  pip install -r requirements-dev.txt
  gltest --network studionet
  ```
  Tests assert invariants (preconditions, dedupe, ledger math, score ranges) rather than exact LLM wording -- a borderline case may occasionally need a re-run since the underlying model is non-deterministic; that's expected, not a bug.

## License

MIT. See `LICENSE`.
