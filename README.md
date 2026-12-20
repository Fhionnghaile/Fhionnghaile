# Pádraig Fhionnghaile

**Security & platform engineer.** I build systems whose correctness and security you can **check yourself** — signed releases, machine-checked proofs, reproducible benchmarks, sandboxed-by-design. Don't take my word for any claim below; every project ships a one-command way to verify it.

🌐 [padraigfhionnghaile.com](https://padraigfhionnghaile.com) · 🎓 [Derry Training](https://derrytraining.com) (platform I built end-to-end) · 💼 [LinkedIn](https://www.linkedin.com/in/padraigfhionnghaile/) · 🧪 [Live product demo — no login](https://derrytraining.com/demo/)

---

### How to verify this is real (the point of the profile)

I'd rather be checkable than vouched for. Across these repos:

- ✅ **CI runs on every push** — green badges are live build results, not decoration.
- 🔏 **Signed, provenanced releases** — each `v1.0.1` carries a SLSA-style `.intoto.jsonl`; verify authorship with `cosign`.
- 🧮 **A machine-checked proof** — [`veritas-tla`](https://github.com/Fhionnghaile/veritas-tla) is a TLA+ model you can re-run through TLC and get the same result I did.
- 📈 **Reproducible benchmarks** — numbers below come with a `Reproduce` command; run it and compare.
- 📦 **SBOM + pinned deps** — every release lists exactly what's in it.

> Recency note, stated plainly: these repos were built recently (public history from late 2026). They're current work, not a decade-old archive — so judge them on what the code, tests and proofs show today.

---

### Flagship work

**Security operations — Aegis** · an ingest → detect → dashboard pipeline
- [`aegis-gateway`](https://github.com/Fhionnghaile/aegis-gateway) (Go) — high-throughput event ingest. *Reproduce the throughput benchmark from the README.*
- [`aegis-detector`](https://github.com/Fhionnghaile/aegis-detector) (Java) — streaming detection consumer with measured MTTD/MTTR.
- [`aegis-dashboard`](https://github.com/Fhionnghaile/aegis-dashboard) (TypeScript/React) — live SOC dashboard.

**Trust & verifiable credentials**
- [`veritas`](https://github.com/Fhionnghaile/veritas) (PHP) — cross-language Ed25519 credential issuance & checking.
- [`veritas-tla`](https://github.com/Fhionnghaile/veritas-tla) (TLA+) — a **machine-checked proof** of the protocol's safety properties.
- [`memora`](https://github.com/Fhionnghaile/memora) (Python) — spaced-repetition scheduler; benchmarked against SM-2 and FSRS-lite with a reproducible harness.

**Offensive/defensive & risk**
- [`jailrunner`](https://github.com/Fhionnghaile/jailrunner) (Shell) — runs untrusted code in a throwaway container and emits a **self-asserting containment proof**.
- [`llm-injection-eval`](https://github.com/Fhionnghaile/llm-injection-eval) — prompt-injection evaluation harness with a measured attack-success-rate reduction.
- [`riskboard`](https://github.com/Fhionnghaile/riskboard) + [`risk-optimizer`](https://github.com/Fhionnghaile/risk-optimizer) — FAIR-style Monte-Carlo risk quantification, in money, board-ready.
- [`cve-radar`](https://github.com/Fhionnghaile/cve-radar) — partitioned-Postgres CVE pipeline with proven pruning.

**Cloud security & platform**
- [`cloudguard`](https://github.com/Fhionnghaile/cloudguard) · [`securebaseline`](https://github.com/Fhionnghaile/securebaseline) · [`ansible-cis`](https://github.com/Fhionnghaile/ansible-cis) · [`azure-landing-zone`](https://github.com/Fhionnghaile/azure-landing-zone) · [`gcp-threat-hunting`](https://github.com/Fhionnghaile/gcp-threat-hunting) — hardening baselines and cloud detection, tested against real cloud accounts.

➡️ **[All repositories →](https://github.com/Fhionnghaile?tab=repositories)**

---

### What I'm building now

**[Derry Training](https://derrytraining.com)** — a career-placement platform I built end to end: a PWA learning app with a spaced-repetition engine, server-authoritative lab grading in a hardened sandbox, and a cryptographically **verifiable Skills Passport** ([verify a credential yourself](https://derrytraining.com/verify-keys/)). [Open the live demo — no login.](https://derrytraining.com/demo/)

---

### Stack

`Go` · `Python` · `TypeScript/React` · `Java` · `PHP` · `Shell` · `TLA+`  
Security operations · detection engineering · cloud security (AWS/Azure/GCP) · verifiable credentials (Ed25519, W3C VC) · formal methods · CI/CD & supply-chain security (SLSA, SBOM, Scorecard)
