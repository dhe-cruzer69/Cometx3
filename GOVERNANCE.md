# Governance — cruzx-isolator (Cometx3)

## Decision authority

- Repository owner: @dhe-cruzer69
- All merges to `main` require the Blacksteel CI baseline to pass.
- Security-sensitive changes (seccomp profiles, landlock rules, network/cgroup policy) require explicit owner review.

## Principles

1. **Evidence over claims** — isolation is only claimed when it has a failing test that proves the boundary.
2. **Fail-closed** — missing checks or untested paths are treated as failures.
3. **Real OS enforcement** — prefer kernel mechanisms (seccomp, landlock, cgroups, namespaces) over pure userspace policy.
4. **Human control on uncertainty** — high-impact actions remain behind explicit approval until proven safe.

## Change process

1. Open a pull request.
2. CI baseline must be green.
3. For isolation changes: document the threat model and the negative test that would catch a bypass.
4. Owner merges after review.

## Security reporting

See [SECURITY.md](SECURITY.md). Do not open public issues for vulnerabilities.

## Brand & naming

This repository is the living implementation of **cruzx-isolator** under the CruzX Blacksteel Protocol.  
Visual identity: Geometric Dragon + Hexagon.
