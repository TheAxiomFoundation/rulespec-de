# rulespec-de

RuleSpec encodings of Germany's federal tax-benefit law and related provisions.
This is the first **dual-oracle** lane: the goal
([#1](https://github.com/TheAxiomFoundation/rulespec-de/issues/1)) is to compare
each instrument that both **EUROMOD** (the official EU tax-benefit model,
systems DE_2007–DE_2025) and **GETTSIM** (the German Taxes and Transfers
SIMulator, date-parameterized, pure Python) cover, case by case, with both
oracles. Where the two oracles disagree, the statute print adjudicates.

- **Validation year:** 2025 — rules in force 30 June 2025 (EUROMOD `DE_2025`
  snapshot; GETTSIM `policy_date 2025-06-30`).
- **Sources:** consolidated federal law as official juris XML from
  [gesetze-im-internet.de](https://www.gesetze-im-internet.de) (EStG, SolzG 1995,
  SGB III/IV/V/VI/XI, SGB II, BKGG, WoGG, BEEG, UhVorschG, and the annual
  Rechengrößen-/Regelbedarfs instruments), captured with full provenance in
  axiom-corpus.
- **Surface + oracle wiring:** `data/coverage/tax-benefit-source-map.json` and
  `data/oracles/oracle-index.json`.
- **Tracking issue:** [#1](https://github.com/TheAxiomFoundation/rulespec-de/issues/1).

## Oracle comparisons so far

- **Axiom against both oracles:** one output of one module,
  `monthly_kindergeld_per_child` in `de/statutes/estg/66.yaml` (§ 66 EStG). The
  [Axiom–EUROMOD](https://github.com/TheAxiomFoundation/axiom-oracles/blob/main/comparisons/de-worker-dual-oracle-axiom-euromod.yaml)
  and
  [Axiom–GETTSIM](https://github.com/TheAxiomFoundation/axiom-oracles/blob/main/comparisons/de-worker-dual-oracle-axiom-gettsim.yaml)
  suites take its 2025 amount (EUR 255), multiply it by each household's child
  count, and match each oracle on all 13 synthetic worker households, two of
  them with children. The suites do not compare the module's other rules.
- **Pending:** the same suites list employee health, pension, unemployment and
  long-term-care contributions and income tax with the solidarity surcharge.
  These five outputs have no Axiom comparison, because this repository does
  not yet have all the modules they need. No other module here has an oracle
  comparison.
- **Oracle against oracle:** the
  [EUROMOD–GETTSIM baseline](https://github.com/TheAxiomFoundation/axiom-oracles/blob/main/comparisons/de-worker-dual-oracle.yaml)
  runs no Axiom code. On the same 13 households it matches 66 of 78 amounts;
  each of the 12 differences (11 in income tax, 1 in long-term care) has a
  recorded
  [disposition](https://github.com/TheAxiomFoundation/axiom-oracles/blob/main/dispositions/de-worker-dual-oracle.yaml).
  A second oracle-only grid, which varies child eligibility under § 32 EStG,
  matches monthly Kindergeld in 8 of 8 cases.

## Provenance regime

This repository follows the canonical-provenance regime (org issue
TheAxiomFoundation/.github#39): it will bind exactly one immutable signed
corpus release in `.axiom/toolchain.toml` once the first German ingest wave is
cut, and all content arrives through the supervised encoder with signed apply
manifests. The bootstrap toolchain pins are interim scaffolding until that
release exists.

## Listing gates

`.axiom/registry.toml` keeps this repo `experimental` (hidden from the
axiom.org app surfaces) until: the release binding is live, the
first instruments pass both oracles or carry dispositioned findings, and the
findings ledger exists.
