# Composed Attestation Note — four commitments over one event

**Status:** working-group note. **Authors:** Tiago Merlini (@TMerlini) · babyblueviper (@babyblueviper1) · giskard09.
**License:** CC0-1.0. **Home:** trustless-ai.

Each author owns their leg's specification already. **This note owns only the seam** — how independently-produced commitments compose over a single event without any of them attesting for another. It supersedes nothing and requires nothing; it writes down what a live three-leg run demonstrated so the next composition doesn't rediscover it by accident.

---

## 1 · The four commitments

One executed event, four independent lenses. Each is derived from different material by a different party; none takes another's word.

| commitment | commits to | preimage (owner's spec) | independence property |
|---|---|---|---|
| `input_hash` | what went INTO execution | WYRIWE / ERC-8299 — raw input, sanitization pipeline, model input, output binding (`ethereum/ERCs#1810`) | derivable from the committed input material alone |
| `decision_ref` | the decision that reviewed it | invinoveritas verdict preimage; fields declared in-entry via `decision_ref_preimage_fields`, absent fields present as JSON `null` | derivable from the published verdict record alone |
| `action_ref` | what was actually DONE | `{agent_id, action_type, scope, timestamp}` (`draft-etcheverry-action-ref`) | **input-independent** — computable by anyone who observes the executed action; no decision, policy, or authorization context folds in |
| `decision_binding_ref` | which decision authorized which action | `{action_ref, decision_id, decision_at_ms, policy_ref?, context_digest?}` | composes **on top of** `action_ref`, never folds into it |

Four commitments, four derivations, **zero shared preimage material**. That non-overlap is load-bearing: it is precisely what lets each be recomputed by a stranger holding only public data, and what keeps a weakness in one leg from propagating into the others.

Note what is *not* in the table: a combined value. There is deliberately no hash-of-hashes that "represents" the event — see rule 2.

## 2 · The seam rules

### 2.1 · Single-verifier references

Each leg resolves through exactly one verifier — one proof system, one profile, one verification path. **A proof reference MUST NOT internally contain another verifier's verdict.**

Hidden composition inside a single reference is where verdict-of-verdict amplification lives: a consumer checking one reference believes it checked one claim, while transitively accepting several, with no way to see which. (Independently flagged on `a2aproject/A2A#1734`; avoided here by construction rather than by discipline.)

### 2.2 · Composition one layer up

A combined attestation is a **separate artifact** that references the legs **by hash**. Verifiers never attest to other verifiers' claims; the composition is a fact about references, checkable by re-deriving each leg independently and comparing.

The practical test: removing the combined artifact must not invalidate any leg. If it does, composition happened inside a leg, not above it.

### 2.3 · Author-blind verification

Every leg MUST be recomputable — and in practice re-run — **by a party who did not author it**.

This note's own history is the demonstration, and it is not a flattering story, which is the point: a leg author published mechanical checks and stated "ALL CHECKS PASS"; a non-author re-ran them and found two defects, one of which (a swallowed exception leaving the success flag intact) would have let the on-chain checks silently not run; a third party then re-verified the corrected version cold, including the negative case. The claim was *true of intent and not yet true of the code* at the moment it was made — and the design caught it, because mechanical checks get re-run rather than believed.

A composition whose legs are only ever verified by their own authors has no such property, however careful the authors are.

### 2.4 · Fail-closed negatives are required

Every mechanical check set MUST include at least one **tamper test** proving the verifier is not constant-true: a deliberately corrupted input that the verifier rejects.

A green result without an accompanying negative does not distinguish "this verifies" from "this always says yes." That is a bare green.

### 2.5 · Tri-state, and every skip touches the verdict

Verification is three-valued: **verified** / **refuted** / **unverifiable**. Could-not-check is never a pass — and never a fail either; collapsing it into either direction destroys the information a consumer needs.

Mechanically: **every skip or exception path MUST touch the verdict.** A check that cannot run must change the overall result — via a tri-state exit code, by clearing the success flag, or by emitting a visible warning. A skipped check that leaves the success signal intact is the *silent-skip class*, observed three times in one week across unrelated codebases during this note's own drafting: a monitor whose failing branch was swallowed by output redirection; a verifier that printed `SKIP` on an RPC failure and still reported all checks passing; a CI system that cancelled scheduled runs, which reads identically to nothing having happened.

The class is worth naming because it is invisible by construction: a system suffering from it looks exactly like a healthy one, right up until the moment its checks were the thing that mattered.

### 2.6 · Instance pinning

Every verifier reference MUST name its **deployed instance** — address and chain, CAIP-10 form recommended — not merely its type or profile.

Two instances of the same verifier verifying the same proof is a replay surface, not a convenience: a signature or attestation that does not commit to *which* instance it answers to can be presented against a different one. This is not hypothetical — during this note's drafting, two verifier stacks were deployed to the same testnet within a day of each other, both correctly verifying the identical proof, with nothing in the artifacts distinguishing which one a given reference meant.

## 3 · Living conformance case

**`giskard09/composed-attestation-3leg-worked-example`** — a single cold-run verifier that checks all three legs from a fresh clone: recomputes each commitment from public data, calls the deployed on-chain verifiers, re-fetches the live decision record rather than a cached copy, and includes the fail-closed negative. Each leg is verified by a party who did not author it; provenance and non-claims are stated in `PROVENANCE.md`.

The repository is the test vector for this note. A composition claiming to follow these rules should be checkable the same way.

## 4 · Relation to existing specifications

Nothing here supersedes or amends any of these; the note only describes how they meet.

- **ERC-8299 / WYRIWE** — input provenance (the `input_hash` leg)
- **invinoveritas `verdict_proof`** — the decision leg (`decision_ref`)
- **`draft-etcheverry-action-ref`** — the action legs (`action_ref`, `decision_binding_ref`)
- **ERC-8274 `IProofVerifier`** — the boundary each leg resolves through
- **`crc.cell` / edge rules** — the N-party generalization of §2.2: cells stay single-verifier, edges are derived one layer up

## 5 · Open seams

Named rather than hidden; each is a real gap at the time of writing.

1. **Combined-attestation schema.** §2.2 requires the combined artifact to reference legs by hash; the minimal field set is not yet fixed.
2. **Outcome linkage.** A decision commitment and a later proven outcome are not yet structurally linked, so "was this decision borne out?" is not derivable from the commitments alone. Under discussion as an append-only citing entry — the citation points from outcome to decision, never back, since a back-pointer would re-mint a signed record.
3. **Registry / instance identity for off-chain verifiers.** §2.6 is straightforward on-chain; the off-chain analogue (which registry instance an off-chain verifier answers to) is being resolved separately.

## Acknowledgements

Pavlo (`@pipavlo82`) — the audit discipline behind §2.6, and the payload-primary framing that made instance binding a stated invariant rather than an implementation detail. blockbird / Matthias Hauser (`@0x2kNJ`) — the availability caveat that "an anchor is only a cutoff for a verifier who can fetch it," which shapes what §2.5 counts as unverifiable.

---

*CC0-1.0. Corrections by re-derivation are the preferred form of review.*
