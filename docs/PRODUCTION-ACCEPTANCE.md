# Production acceptance — 2026-11-29

Operator-reported results for the deployed v0.2.0 build with local monitoring enhancements, not yet a validation of this branch.

| Check | Result |
|---|---|
| NAS sync | 7 copied, 1262 identical, zero conflicts |
| Independent SHA-256 | 1269/1269 verified, zero missing, mismatches or errors |
| Verification duration | 30.4 minutes |
| Automatic sync | Timer enabled, 2 min after boot, 5 min after completion |

## v0.2.1 integration gates

- Consolidate the installed source, excluding historical copies and private deployment configuration.
- Make dashboard access configurable and default to loopback; document LAN access risks.
- Integrate monitor and UPS units into installer, upgrade, rollback and package tests.
- Keep UPS enforcement and shutdown in dry-run mode until hardware acceptance.
- Validate battery estimation, transfer rates, repeated timer runs, and telemetry recovery.
- Run regression tests and fresh-install/upgrade/rollback checks before release.
