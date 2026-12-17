# cruzx-isolator

**Real OS-level sandboxing for agents.**  
seccomp + landlock + no-network + cgroups. Proof-not-theater. Blacksteel Protocol.

> Status: **Skeleton — Blacksteel Phase 1 complete**  
> Evidence-first. No isolation claims until kernel-enforced proofs and fail-closed CI are green.

## Mission

Provide a hardened execution environment for untrusted or high-risk agent workloads using real OS mechanisms rather than pure userspace policy.

## Current scope (Phase 1)

- Fail-closed CI baseline (SHA-pinned actions, no credential persistence)
- Required security & governance files enforced
- SECURITY.md + GOVERNANCE.md present
- Apache-2.0 licensed

## Next gates (not yet claimed)

- seccomp / landlock / cgroup profiles + self-tests that run *inside* the sandbox
- Network and filesystem boundary proofs
- Negative tests (escape attempts must fail)
- Cosign + SBOM on release artifacts
- OpenSSF Scorecard ≥ 7.5

## Brand

Geometric Dragon + Hexagon visual system (CruzX Blacksteel).  
Palette: near-black / steel / electric cyan / amber accents.

## Links

- [SECURITY.md](SECURITY.md) — vulnerability reporting
- [GOVERNANCE.md](GOVERNANCE.md) — decision process
- Portfolio: [dhe-cruzer69](https://github.com/dhe-cruzer69)

---

*Evidence over claims.*
