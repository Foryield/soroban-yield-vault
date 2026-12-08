# Security tooling report

Date: 2026-12-08. Scope: `contracts/vault`, `contracts/router`,
`contracts/strategy-aquarius`. Workflow: [`.github/workflows/scout.yml`](../../.github/workflows/scout.yml)
(runs on every pull request to `main`). Threat model: [`threat-model.md`](threat-model.md).

## Tools in use

| Tool | What it checks | Status |
|---|---|---|
| `cargo clippy -D warnings` | Rust lints, warnings fail the build | In CI since July 2026, clean. |
| Property-based tests (proptest) | Vault invariants over random operation sequences | In CI, `invariants_hold_over_any_sequence`. |
| Coverage gate (`cargo llvm-cov --fail-under-lines 90`) | Untested production code | In CI, 96.63% lines. |
| `cargo audit` (RustSec) | Known advisories in dependencies | Added 2026-12-08, results below. |
| CoinFabrik Scout (`coinfabrik/scout-actions@v3.2`) | Soroban-specific static analysis | Added 2026-12-08, **blocked upstream**, see below. |

## cargo audit, 2026-12-08

5 vulnerabilities and 15 warnings reported. **None reaches the contract wasm.**
Dependency paths were traced in `Cargo.lock`.

| Advisory | Crate | Path | Contract wasm? |
|---|---|---|---|
| RUSTSEC-2026-0387 (timing) | crypto-bigint 0.5.5 | soroban-sdk testutils > soroban-env-host > k256 | No, native test host only |
| RUSTSEC-2026-0620 (AVX-512 backend) | curve25519-dalek 4.1.3 | soroban-sdk testutils > soroban-env-host > ed25519-dalek | No, native test host only |
| RUSTSEC-2026-0649, -0650, -0659 | serde_json 1.0.150 | soroban-env-common > crate-git-revision (build script) | No, build time only |

These five are listed with their reason in [`.cargo/audit.toml`](../../.cargo/audit.toml),
so any new advisory fails the job. They are re-checked on every `soroban-sdk` bump.

Warnings (do not fail the job):
- **heapless 0.8.0, unsound** (RUSTSEC-2026-0574 to -0582), through `stellar-strkey`.
  The affected APIs are `SortedLinkedList`, `IndexMap`, `Deque`, `Spsc`,
  the treiber stack and `FindMutView`. The contracts do not use heapless
  directly. Whether `stellar-strkey` reaches these APIs in the guest build is a
  question for the auditor; the fix is upstream (heapless >= 0.9.4).
- **rustix 1.1.4, unsound** (RUSTSEC-2026-0486), through `tempfile` (tests only).
- **Unmaintained**: chrono, derivative, paste (Soroban host and SDK dependencies).
- **Yanked**: pin-project-lite 0.2.17, spin 0.9.8.

## Scout, 2026-12-08

The Scout job runs on each contract but stops before any detector: the official
image (`coinfabrik/scout:0.3.17`, used by `scout-actions@v3.2`) fails to build
`dylint_driver 4.1.2` (`revparse_ext failed for master`). This is a known
upstream issue, reported on 2026-11-18 and still open:
[CoinFabrik/scout-audit#350](https://github.com/CoinFabrik/scout-audit/issues/350).

The job stays in CI and does not block merges; it will produce its report as
soon as CoinFabrik ships a fixed image, and the findings will be triaged here.
