# Development plan

GP0 is accepted. GP1A/GP1B cover the upstream Linux release and offline acceptance only. Owner installation and offline acceptance are pending. See the [release findings and checklist](GP1A-GP1B-linux-release.md). Physical-device acceptance remains outside this authorization. The owner's stock GP-200 currently runs V1.8.2, as reported by the owner. The feasibility report records the evidence available at GP0.

1. Agree on the required editor workflows and the level of enforced read-only protection before first connection.
2. If approved, use the pinned VLTN Tone Studio release and follow the [acceptance procedure](acceptance.md) on Ubuntu Studio x86-64.
3. Adopt the existing editor if the required workflows pass. Document the exact release, firmware, package hash and outcomes.
4. If a required workflow fails, record the reproduction and seek an owner decision on a targeted change. Prefer a focused fix to the adopted candidate. Consider combining components or a new editor only if evidence rules out a practical fix.

The GP0 estimate for adoption and acceptance is 1.5 / 3.5 / 7 person-days (optimistic / expected / pessimistic). See [GP0](GP0-feasibility-report.md#13-effort-estimate) for development alternatives. GP200-Linux is maintained independently of SimpleDAW.
