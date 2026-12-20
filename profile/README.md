<div align="center">
  <a href="https://github.com/project-talos-sre">
    <img src="https://raw.githubusercontent.com/project-talos-sre/.github/main/assets/talos-logo-1024.png" width="156" alt="Project Talos logo">
  </a>
  <h1>Project Talos</h1>
  <p><strong>Evidence-driven autonomous SRE agent for live incident diagnosis and mitigation.</strong></p>
  <p>
    A student-led engineering project from the
    <a href="https://sec.ssu.ac.kr/">Department of Information Security, Soongsil University</a>.
  </p>
  <p>
    <a href="https://www.sregym.com/leaderboard"><img alt="SREGym-Lite Rank 5" src="https://img.shields.io/badge/SREGym--Lite-Rank%205-1f6feb"></a>
    <img alt="Diagnosis 100%" src="https://img.shields.io/badge/Diagnosis-100%25-2ea043">
    <img alt="Mitigation 100%" src="https://img.shields.io/badge/Mitigation-100%25-2ea043">
    <img alt="E2E 100%" src="https://img.shields.io/badge/E2E-100%25-2ea043">
  </p>
</div>

## About Talos

Talos is an autonomous SRE agent designed to investigate failures in live Kubernetes environments, produce evidence-backed diagnoses, apply bounded mitigations, and verify recovery end to end.

The system combines an investigator, independent reviewers, a mitigator, a filtered observation and mutation gateway, structured telemetry, and a reproducible evaluation harness. Every material causal claim must be grounded in observations collected from the current incident.

```text
Incident context
      ↓
Observe → Investigate → Review → Mitigate → Verify
      └──────────── trajectory + evidence ────────────┘
```

## SREGym-Lite result

Talos is currently **5th on the SREGym-Lite leaderboard**, with all submitted runs independently verified by the SREGym team.

| Metric | Result |
| --- | ---: |
| Rank | **5th** |
| Faults and attempts | **17 × 3 (51 trajectories)** |
| Diagnosis success | **100.0%** |
| Mitigation success | **100.0%** |
| End-to-end success | **100.0%** |
| Mean time to diagnose | **144.3 s** |
| Mean time to mitigate | **296.4 s** |
| Mean tokens per run | **630K** |

- [SREGym leaderboard](https://www.sregym.com/leaderboard)
- [Verified submission and artifacts](https://github.com/SREGym/SREGym/issues/1265)

## What we build

- **Talos Agent** — evidence-driven diagnosis, diagnosis review, bounded mitigation, and recovery verification.
- **Evaluation Harness** — frozen-release campaigns, trajectory capture, integrity checks, and reproducible submission packaging.
- **Talos Dashboard** — normalized run ingestion, regression analysis, per-fault comparison, efficiency analysis, and submission readiness checks.

Our active engineering repositories are private while development and evaluation-integrity work continue.

## Engineering principles

1. **Evidence before conclusions** — observed facts and inference remain explicitly separated.
2. **Diagnosis before mutation** — investigation is read-only; mitigation begins only after review.
3. **Bounded, reversible changes** — prefer the smallest repair that resolves the supported causal condition.
4. **Reproducibility** — releases, prompts, source, images, and trajectories are fingerprinted and preserved.
5. **Evaluation integrity** — benchmark internals and fault-specific answer hints are excluded from agent instructions.
6. **Efficiency matters** — success rate, latency, and token usage are evaluated together.

## Team

| Member | Role | GitHub |
| --- | --- | --- |
| **Jinho Kim** | Project member · Maintainer | [@oscarjhk](https://github.com/oscarjhk) |
| **Dongyoon Kwak** | Project member · Maintainer | [@wwwvwwvwwwwwvwwvw](https://github.com/wwwvwwvwwwwwvwwvw) |

## Affiliation

<p align="center">
  <a href="https://sec.ssu.ac.kr/">
    <img src="https://raw.githubusercontent.com/project-talos-sre/.github/main/assets/soongsil-signature.png" width="460" alt="Soongsil University signature">
  </a>
</p>

Project Talos is an independent student-led project by members of the **Department of Information Security at Soongsil University**. It is not an official publication or service of Soongsil University.

The Soongsil University emblem is reproduced without modification from the university's [official UI resources](https://ssu.ac.kr/학교소개/학교상징/ui/시그니처-엠블럼/). Rights to the emblem and university identity belong to Soongsil University.
