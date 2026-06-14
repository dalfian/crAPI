# CICD-Demo — Secure GitHub Actions Pipeline

> A reference CI/CD pipeline that treats security as a first-class stage, not an
> afterthought. Use it as a starting point for shipping with guardrails.

<!-- Only use this if you decide to rebuild CICD-Demo into something real.
     If you're archiving it instead, skip this. -->

## What it demonstrates

- **SAST** on every PR (Semgrep) — fail the build on high-severity findings.
- **Dependency / SCA scanning** (Trivy) — catch vulnerable packages and images.
- **Secret scanning** — block commits that leak credentials.
- **Build provenance** — signed artifacts so consumers can verify origin.

## Pipeline at a glance

```text
push / PR
   │
   ├─ lint + unit tests
   ├─ SAST            (semgrep)        ── blocks on HIGH
   ├─ dependency scan (trivy fs)       ── blocks on HIGH/CRITICAL
   ├─ secret scan     (gitleaks)       ── blocks on any finding
   └─ build + sign    (cosign)         ── on main only
```

## Run locally

```bash
# reproduce the security gates before pushing
semgrep --config auto .
trivy fs .
gitleaks detect --source . --no-banner
```

## Why it's structured this way

Security gates run early and **fail fast**, so feedback reaches the developer in
the PR — guardrails over gatekeeping. Signing only happens on `main` to keep PR
runs fast while still guaranteeing release integrity.

## Status

Reference / educational. Adapt the thresholds and tools to your real stack.
