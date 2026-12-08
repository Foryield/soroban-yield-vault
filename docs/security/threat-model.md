# Threat model (STRIDE)

Scope of the Stellar Audit Bank request: the three Soroban contracts in this
repository, at the audit freeze commit.

| Contract | Path | Role |
|---|---|---|
| YieldVault | `contracts/vault` | Holds one asset (USDC or EURC through its SAC), mints proportional shares, allocates to DeFindex-compatible strategies, charges management and performance fees, emits the compliance event trail. |
| AquariusLpStrategy | `contracts/strategy-aquarius` | DeFindex strategy that provides liquidity to one Aquarius constant-product pool and values its LP position at a fair price derived from a keeper-published reference rate. |
| SwapRouter | `contracts/router` | Swaps through Aquarius with a minimum output, records per-pair statistics for the dashboard. |

Method: [Stellar threat modeling guide](https://developers.stellar.org/docs/build/security-docs/threat-modeling)
(what are we working on, what can go wrong, what are we doing about it, did we
do a good job). Architecture and invariants: [`docs/the-arch.md`](../the-arch.md).

## 1. What are we working on

### Data flow

```
 Depositor wallet ──deposit/withdraw (require_auth)──▶ YieldVault ──transfer──▶ Asset SAC (USDC / EURC)
                                                         │
             Keeper / Admin ──rebalance (require_auth)───┤
                                                         ├──deposit/withdraw──▶ Blend v2 strategy (DeFindex)
                                                         └──deposit/withdraw──▶ AquariusLpStrategy ──▶ Aquarius pool
                                                                                      ▲
                          Keeper / Admin ──set_reference_price (require_auth)─────────┘
 Anyone ──checkpoint (no auth, once per UTC day)──▶ YieldVault ──events──▶ RPC ──▶ indexer ──▶ dashboard
 User wallet ──swap_exact_in (require_auth)──▶ SwapRouter ──▶ Aquarius router ──▶ Aquarius pool
```

### Trust boundaries

1. Wallet to contract: every value-moving entry point authenticates its
   `from` / `caller` with `require_auth`.
2. Vault to strategy: the vault trusts a strategy's reported `balance` only
   within bounds it checks itself (caps, loss margin, shortfall check).
3. Strategy to Aquarius pool: pool reserves are read but not trusted for
   valuation, which uses the fair-value formula and the reference price.
4. Off-chain keeper to chain: the keeper chooses timing and publishes the
   reference rate; it cannot choose allocation (fixed by admin targets) and its
   price moves are rate-limited.
5. Chain to off-chain reporting: events are public and sequence-numbered; the
   dashboard and the daily job are out of the audit scope (section 6).

### Actors and privileges

| Actor | Can call | Key |
|---|---|---|
| Admin | vault: `set_keeper`, `set_targets`, `set_fees`, `pause`, `unpause`, `emergency_exit`, `rebalance`; strategy: `set_keeper`, `set_reference_price`; router: `set_aqua_pool` | Ops key on testnet. Mainnet: multisig account (see R1). |
| Keeper | vault: `rebalance`; strategy: `set_reference_price` | Ops bot key held as a GitHub Actions secret. |
| Depositor | vault: `deposit`, `withdraw`; router: `swap_exact_in` | User wallet (Stellar Wallets Kit, DFNS). |
| Treasury | receives fee shares, redeems them through `withdraw` like any holder | Set by admin, cannot be the vault itself. |
| Anyone | vault: `checkpoint` and read-only views | None. |

There is no upgrade entry point in any contract (no
`update_current_contract_wasm`): bytecode is immutable, and a change means a
new deployment and a migration by withdrawal and deposit.

## 2-3. What can go wrong, and what we do about it

Each line names the threat, the mitigation in code and the test that
exercises it. Tests are in `contracts/*/src/test*.rs`.

### S: Spoofing

| # | Threat | Mitigation | Evidence |
|---|---|---|---|
| S1 | A third party calls an admin function. | `admin.require_auth()` on every admin entry point. | `admin_functions_reject_anyone_else`, `set_fees_requires_the_admin`, `pause_rejects_non_admin`, `unpause_rejects_non_admin`, `set_aqua_pool_rejects_non_admin` |
| S2 | A third party triggers a rebalance or publishes a price. | `caller.require_auth()` and an explicit admin-or-keeper check. | `rebalance_is_reserved_to_the_keeper_and_the_admin`, `a_silent_keeper_is_covered_by_the_admin_publishing_the_price` |
| S3 | Someone moves a depositor's funds or shares. | `from.require_auth()` on `deposit`, `withdraw`, `swap_exact_in`; the authorization tree is recorded in tests. | `swap_records_only_user_auth_against_real_aqua_stack`, `swap_records_only_user_auth_venue_pull_preauthorized` |
| S4 | A wrong asset or a fake strategy is wired at deployment. | Vault configuration is set in `__constructor` (atomic with deployment), the strategy list is immutable and checked: asset match, no duplicates, at most 4, targets within caps and 100%. The Aquarius strategy checks that the pool exists for the pair and is constant-product. | `check_strategies`; `set_targets_stays_under_the_caps_and_100_percent` |
| S5 | Front-running `SwapRouter.initialize` between deployment and initialization. | Single-call guard (`AlreadyInitialized`) only. **Open, see O2.** | `initialize_stores_admin_venue_and_fee` |

### T: Tampering

| # | Threat | Mitigation | Evidence |
|---|---|---|---|
| T1 | Share-price inflation by the first depositor or by a donation. | Genesis absorbs any prior donation into the total and locks `MINIMUM_LIQUIDITY` (1,000) dead shares; deposits that round to zero shares revert; rounding always favours the vault. | `first_deposit_locks_minimum_liquidity`, `first_deposit_at_minimum_liquidity_panics`, `donation_before_first_deposit_is_absorbed_into_genesis`, `deposit_rounding_favors_vault`, `withdraw_rounding_favors_vault`, `deposit_rounding_to_zero_panics` |
| T2 | Pool reserve manipulation (flash swap) inflates the LP valuation. | Fair-value LP pricing `2·sqrt(r_a·r_p·p)` from the keeper reference price, not spot reserves; slippage bound on every strategy swap. | `lp_value`, `check_slippage`; `a_leaver_does_not_capture_the_gain_of_a_displaced_pool`, `donations_to_the_strategy_benefit_its_depositors_only` |
| T3 | A compromised keeper key publishes a false reference price. | Price step bounded by `max_step_bps` per publication, at most one publication per hour (`MIN_PUBLISH_INTERVAL`); stale price (`max_age`) blocks every valuation instead of using an old one. | `a_stale_reference_price_blocks_every_valuation` |
| T4 | A strategy overstates its balance or loses value during a rebalance. | Per-strategy caps checked on the final state; loss above 1% of the volume moved reverts the whole batch. | `a_strategy_overstating_its_value_beyond_its_cap_reverts_the_batch`, `the_loss_margin_holds_exactly_at_1_percent_of_the_volume_moved`, `a_rebalance_beyond_the_pool_supply_cap_reverts_atomically` |
| T5 | A venue returns less than promised in a swap. | `min_out` enforced after the venue call, whole transaction reverts. | `lying_venue_serving_under_min_hits_slippage_exceeded` |
| T6 | Fee abuse: excessive rates, retroactive changes, fees on recovered losses. | Caps `MAX_PERF_FEE_BPS` 30% and `MAX_MGMT_FEE_BPS` 5%/year; fees due are accrued at the old rates before a change; high-water mark never below the current price. | `fee_config_is_bounded`, `performance_fee_is_charged_above_the_high_water_mark_only`, `holders_at_a_loss_pay_nothing_on_their_recovery`, `management_fee_accrues_pro_rata_temporis` |
| T7 | Arithmetic overflow corrupts balances. | `checked_*` arithmetic with explicit `MathOverflow` errors; large-pool test. | `a_pool_of_1e15_units_per_side_values_and_trades_without_overflow`, `invariants_hold_over_any_sequence` (property-based) |
| T8 | Re-entrancy through a token or strategy call. | Checks-effects-interactions order in `deposit` and `withdraw`; Soroban forbids re-entrant calls into the same contract. | Code review item for the auditor. |

### R: Repudiation

| # | Threat | Mitigation | Evidence |
|---|---|---|---|
| R1 | A privileged action leaves no trace. | Every state change emits a structured event (deposit, withdraw, allocate with decision maker and algorithm, fee_minted, nav, pause, keeper and fee changes with previous value, emergency exit with amount written off). | `pause_unpause_and_keeper_changes_are_recorded`, `set_fees_records_old_and_new_values`, `a_write_off_requires_the_pause_and_records_what_was_lost` |
| R2 | Events are lost or reordered in the audit trail. | Gap-free sequence number `seq` on every event; a reverted call consumes no number; the daily job archives events beyond RPC retention. | `a_reverted_call_leaves_no_hole_in_the_sequence` |

### I: Information disclosure

| # | Threat | Mitigation |
|---|---|---|
| I1 | Positions of identified clients become public. | All on-chain state is public by design; the contracts hold no personal data. Client identity stays off-chain (KYC provider). Position masking is a dashboard feature, out of scope here. |

### D: Denial of service

| # | Threat | Mitigation | Evidence |
|---|---|---|---|
| D1 | A frozen or broken strategy blocks withdrawals. | Withdrawals are served from idle balance first, then strategies in list order; `emergency_exit` recovers a strategy, and with explicit `write_off` (only while paused) retires a broken one so the vault works again. | `withdraw_is_served_by_idle_first_then_strategies_in_list_order`, `a_write_off_retires_a_broken_strategy_and_unblocks_the_vault`, `a_write_off_of_a_frozen_strategy_retires_it_with_nothing_recovered` |
| D2 | A partial return silently loses depositor funds. | A shortfall reverts the whole withdrawal; emergency exit without write-off refuses a partial return beyond the 1% exit cost. | `a_shortfall_reverts_the_whole_withdrawal`, `emergency_exit_without_write_off_refuses_a_partial_return` |
| D3 | Storage expires (TTL) and the vault becomes unusable. | Instance and holder entries extended on every deposit and withdraw (30-day threshold, 120-day target); the daily `checkpoint` extends the instance. | `extend_ttls`, `checkpoint` |
| D4 | Unbounded loops exceed resource limits. | At most 4 strategies; one read of each strategy before and after a rebalance. | `MAX_STRATEGIES` |
| D5 | The admin pauses and withdrawals stop. | Pause blocks deposit, withdraw and rebalance by design (incident response). **Accepted, see O3.** | `deposit_while_paused_panics`, `rebalance_is_blocked_by_the_pause` |
| D6 | The keeper stops publishing and valuations go stale. | Admin can publish the price; staleness reverts instead of mispricing; `checkpoint` can be called by anyone. | `a_silent_keeper_is_covered_by_the_admin_publishing_the_price`, `checkpoint_needs_no_signature_and_works_in_pause` |

### E: Elevation of privilege

| # | Threat | Mitigation | Evidence |
|---|---|---|---|
| E1 | The keeper sets allocation or fees. | Keeper can only trigger `rebalance` toward admin-set targets and publish a bounded price. | `rebalance_is_reserved_to_the_keeper_and_the_admin` |
| E2 | The admin redirects depositor funds. | No function lets the admin transfer depositor assets; strategies are fixed at construction; fee rates are capped; the treasury cannot be the vault. Admin power is limited to pausing, retiring a strategy and setting targets and bounded fees. | `fee_config_is_bounded`, `admin_functions_reject_anyone_else` |
| E3 | Admin key loss or compromise. | No admin rotation and no upgrade path. **Open, see O1.** | |

## Residual risks and actions before mainnet

| # | Risk | Decision |
|---|---|---|
| O1 | Single admin key, no rotation. | Mainnet admin will be a Stellar multisig account (thresholds on the account), so rotation happens on the account signers, not in the contract. |
| O2 | `SwapRouter.initialize` is not atomic with deployment. | Deploy and initialize in the same transaction or move to `__constructor` before mainnet; question for the auditor. |
| O3 | Pause also blocks withdrawals. | Accepted for incident response; to be reviewed with the auditor. |
| O4 | Pooled shares at a common price. | Mainnet use restricted to the team's own capital until the regulatory framework allows otherwise (grant contingency clause). |
| O5 | Dependence on external protocols (Blend v2, Aquarius, DeFindex interface). | Per-strategy caps, loss margin, emergency exit. |

## 4. Did we do a good job

- 375 tests in CI, 96.63% line coverage on production code, property-based
  invariant test over random operation sequences.
- Security tooling (clippy, cargo audit, CoinFabrik Scout) and its results:
  [`tooling-report.md`](tooling-report.md).
- The open items O1 to O3 are listed for the auditor.

## 5. Out of scope

Web front-end, DFNS embedded wallets, the off-chain keeper and the daily
GitHub Actions job, the event indexer and dashboard, and the external
protocols themselves (Blend v2, Aquarius, Stellar Asset Contracts).
