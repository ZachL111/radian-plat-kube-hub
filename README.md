# radian-plat-kube-hub

`radian-plat-kube-hub` explores platform engineering with a small Java codebase and local fixtures. The technical goal is to package a Java local lab for kube analysis with fixture event logs, golden state snapshots, and documented operating limits.

## Reason For The Project

I want this repository to be useful as a quick reading exercise: fixtures first, implementation second, verifier last.

## Radian Plat Kube Hub Review Notes

The first comparison I would make is `rollout width` against `secret scope` because it shows where the rule is most opinionated.

## What It Does

- `fixtures/domain_review.csv` adds cases for rollout width and quota pressure.
- `metadata/domain-review.json` records the same cases in structured form.
- `config/review-profile.json` captures the read order and the two review questions.
- `examples/radian-plat-kube-walkthrough.md` walks through the case spread.
- The Java code includes a review path for `rollout width` and `secret scope`.
- `docs/field-notes.md` explains the strongest and weakest cases.

## How It Is Put Together

The implementation keeps the scoring rule plain: reward signal and confidence, preserve slack, penalize drag, then classify the result into a review lane.

The Java addition stays small enough to inspect in one sitting.

## Run It

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/verify.ps1
```

## Check It

The verifier is intentionally local. It should fail if the fixture score math, lane assignment, or language-specific test drifts.

## Boundaries

This remains a local project with deterministic fixtures. It does not depend on credentials, hosted services, or live data. Future work should add richer malformed inputs before widening the public API.
