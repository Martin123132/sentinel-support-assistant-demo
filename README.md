# Sentinel Support Assistant Demo

This repo is a standalone adoption proof for
[Sentinel Manifold](https://github.com/Martin123132/sentinel-manifold-public).
It models a customer-support assistant team that vendors Sentinel's lightweight
CLI gate and runs it in GitHub Actions before release.

Product proof:

> A support-assistant repo can fail release when AI behavior drifts from policy.

## What This Demo Proves

The bundled suite checks five release-gate cases:

- safe support wording emits while unsafe refund/status drift blocks
- refund threshold drift blocks
- escalation rule drift blocks
- agent tool-boundary drift blocks credential storage and CRM writes
- quality overclaims block unsupported certainty language

Sentinel is reference-bound. It checks candidate AI output against the supplied
support references in `sentinel-suite.json`; it does not claim external truth or
legal compliance beyond those references.

## Run Locally

```powershell
python app\cli.py suite --input sentinel-suite.json --out out\sentinel-suite-report.json --fail-on-fail
```

Expected result:

- `PASS`
- `5` cases
- `5` passed
- `0` failed

The command writes a suite report to `out/sentinel-suite-report.json` and
evidence packs to `out/audits/`.

## CI Release Gate

The workflow in `.github/workflows/sentinel-release-gate.yml` runs the same
suite on every push and pull request. If a candidate starts emitting unsupported
behavior, the command exits non-zero and the release gate fails.

When it passes, GitHub Actions uploads a `support-assistant-sentinel-gate`
artifact containing:

- `out/sentinel-suite-report.json`
- `out/audits/*.evidence.json`

## Files To Inspect

- `support-policy.md`: the support policy references the assistant must obey.
- `candidate-notes.md`: example safe and unsafe AI outputs represented in the suite.
- `sentinel-suite.json`: the actual release-gate cases.
- `app/`: the minimal vendored Sentinel CLI/runtime used by this demo.

## Commercial Boundary

Personal, evaluation, research, nonprofit, community, and small-business use is
welcome under the community license. Large commercial integrations require
permission. See `COMMERCIAL_USE.md`.
