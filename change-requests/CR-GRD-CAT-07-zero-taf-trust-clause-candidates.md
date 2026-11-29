# CR-GRD-CAT-07: Zero-TAF Trust-Clause Candidates (queue submission)

**Status**: Submitted (this PR — the queue gate is the only gate that runs on it; canonical admission remains the maintainer-run, evidence-gated step)
**Layer**: Catalog population (candidate intake)
**Owner**: Emmanuel A. Otchere
**Date**: 2026-11-29
**Admission authority**: none exercised by this CR — six candidates enter the queue at `status: queued`; admission (`scripts/admit_entity.py`) and canonical passage remain the maintainer's gated steps (CR-GRD-CAT-02 workflow, FOUNDATIONS D-4/D-5)
**Trigger**: Zero-TAF Wave 6 binding programme (owner directive, 2026-11-29): lodge the trust clauses of the sibling trust framework as candidate Guardrail records
**Carrier**: Single PR on feature branch `feat/cr-grd-cat-07-zero-taf-trust-clause-candidates`; PR review, not direct push
**Lands against**: `main`
**Depends on**: CR-GRD-CAT-02 (the gated intake workflow)

## 1. Objective

Submit the six most enforcement-expressible trust clauses of the Zero-Trust Agent Framework ([github.com/Zero-TAF/ztaf-spec](https://github.com/Zero-TAF/ztaf-spec), v0.1.0, published 2026-11-23) as candidate Guardrail records through the standard intake queue, with the source bank registered for provenance.

## 2. Changes

1. `contributions/queue/z/zt-sec-{1,3,5,8,10,13}-*.yaml` — six candidates (all `domain: security-architecture`; enforcement values provisional per the manifest's mapping note): ZT-SEC-1 (outside-model decision point), ZT-SEC-3 (no standing authority), ZT-SEC-5 (fail-closed enforcement), ZT-SEC-8 (append-only, mandate-bound records), ZT-SEC-10 (declared egress, deny-by-default), ZT-SEC-13 (per-action grade-sufficiency check).
2. `ingestion/zero-taf-spec-v0.1.0.yaml` — the source bank: the full ZT-SEC-1..16 inventory from the published specification, so the six submissions carry a verifiable provenance path.
3. `ingestion/manifest.yaml` — the bank appended to `sources:` (sha256 recorded at append time).
4. CHANGELOG `[Unreleased]` entry and this CR + index row.

## 3. Provenance and relationship to the source programme

Zero-TAF is the sibling trust-framework programme (recognised by the AOP programme as the trust framework whose runtime realisation AOP profiles — CR-038 in `agentic-operating-procedure/aop-governance`); its specification is published under MIT at the URL above. These candidates assert the Zero-TAF clauses as enforceable constraints on agentic deployments — the catalog's Guardrail semantics; the clauses' full normative context lives in the source programme and is not restated here.

## 4. Verification

1. `python scripts/check_contributions.py` → **CONFORMANT (1202 queue file(s))** — the six new submissions pass the queue gate alongside the existing corpus (run locally on this branch, 2026-11-29).
2. No other gates affected: no canonical records, no CATALOG.yaml regeneration (candidate admission will regenerate; queue submissions do not).

## 5. What this CR does NOT do

- No admissions: nothing leaves `status: queued`; ids are minted only at maintainer-run admission.
- No canonical claims: the candidates sit at the queue gate exactly like the NIST corpus candidates do.
- No Zero-TAF-side record changes: the source programme's specification is cited, never mirrored.
