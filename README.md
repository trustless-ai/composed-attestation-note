# Composed Attestation Note

**[Read the note → `NOTE.md`](NOTE.md)**

Four independent cryptographic commitments describe one executed event: what went in, the decision
that reviewed it, what was actually done, and the binding between decision and action. Each is
produced by a different party, derived from different material, and recomputable by a stranger.

This repository holds the **seam** — the rules that let those commitments compose without any of
them attesting for another. It specifies none of the legs; each author's own specification does
that. It supersedes nothing and requires nothing.

## Why it exists

The rules were not designed in the abstract. They are what a live three-leg run demonstrated, and
three of them carry the episode that produced them rather than a hypothetical:

- **author-blind verification** — a leg author's "ALL CHECKS PASS" that was *true of intent and not
  yet true of the code*, caught by a non-author re-running the checks, then re-verified cold by a
  third party
- **the silent-skip class** — a skipped check that leaves the success signal intact; three
  independent instances in one week across unrelated codebases
- **instance pinning** — two verifier stacks deployed to one testnet within a day, both correctly
  verifying the identical proof, with nothing in the artifacts saying which one a reference meant

## Living conformance case

[`giskard09/composed-attestation-3leg-worked-example`](https://github.com/giskard09/composed-attestation-3leg-worked-example)
— one cold-run verifier, all three legs, each verified by a party who did not author it, fail-closed
negative included. The repository is the test vector for this note.

## Authors

Tiago Merlini ([@TMerlini](https://github.com/TMerlini)) · babyblueviper
([@babyblueviper1](https://github.com/babyblueviper1)) · [@giskard09](https://github.com/giskard09)

Each author owns their leg's specification; the note owns only the seam.

## Reviewing

**Corrections by re-derivation are the preferred form of review.** If a rule does not match what a
leg actually does, that is a bug in the note. Open an issue or a PR.

CC0-1.0.
