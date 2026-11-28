# Security report — 2026-11-28

Two independent production bugs on `tsbvt-pyaaa-aaaar-qafva-cai`. Read-only reproductions, no funds moved,
no state changed. Reported publicly because the repository has issues and discussions disabled.

## 1. `claim_airdrop` cannot succeed — 348 469 WTN are stranded

`claim_airdrop` pays out of the canister's **default** WTN account (`water_neuron/src/main.rs:516`,
`from_subaccount: None`). That account holds **0**:

```
icrc1_balance_of({owner: tsbvt-pyaaa-aaaar-qafva-cai, subaccount: []}) on jcmow-…   ->  0
```

A full scan of the WTN ledger (all 196 000 archived blocks through `icrc3_get_blocks` plus the live tail,
168 198 transfer blocks parsed) finds exactly **one** inbound transfer ever:

```
block 165759, 2026-03-31, 1 000 WTN, from gcf6q-uait4-lqu7c-7762q-rxkqo-ei2u5-wobai-5skcn-rxqex-7slzj-nae
  to {owner: tsbvt-…, subaccount: 08b25252…2fd8c744}      <- a subaccount, not the default account
outbound: 0 transfers
```

The 1 000 WTN therefore sits in a subaccount no claim path reads, and the account every claim debits has never
held anything.

The airdrop itself is still open: `/metrics` reports `airdrop_participants_count 1581` and
`airdrop_wtn_allocated 348469675000000` (348 469.675 WTN), `get_airdrop_allocation(<depositor>)` returns healthy
numbers, the reward budget is far from exhausted (363 218 of 10 160 000 ICP deposited, so the
`all rewards must be allocated` trap does not fire), and the event log contains **zero `ClaimedAirdrop` events
in 64 875 events** since genesis.

Every call therefore reaches the transfer and returns `Err.TransferError(InsufficientFunds { balance: 0 })`,
after the 21 M-stake gate, the owner lookup and the fee check have all passed. ICRC-21 still returns a consent
message advertising the claim, so wallets show a screen for an operation that cannot succeed.

**Fix:** fund `(tsbvt-…, None)` with at least the outstanding 348 469 WTN, or sweep `08b25252…c744` into it, or
make the claim debit that subaccount.

## 2. `cancel_withdrawal` exhausts the canister's cycle reservations at ~22 concurrent calls

`cancel_withdrawal` is an unauthenticated `#[update]` that costs the caller nothing and performs one
inter-canister call to NNS governance (`get_full_neuron`). That call reserves **110 114 079 075** cycles and
consumes ~248 132 317 (5 sequential calls: balance 2 477 853 645 871 -> 2 476 612 984 283).

At ~22 in flight the reservations saturate the balance and further calls fail at the application layer instead of
queueing:

```
Err.GenericError { message: "Error while calling Governance canister: insufficient liquid cycles balance,
                            available: 57 913 792 622, required: 110 114 079 075" }
```

84 calls at 25 threads produced 8 such failures (10 %); 22 threads for 606 s produced 1 735 calls and none.
`MAX_CONCURRENT = 100` in `guards.rs` is therefore never reachable. 365 B cycles (15 % of the balance) burned in
~25 min of intermittent work; a steady 22-thread run sustains ~447 M cycles/s and reaches the freeze threshold
in ~80 min for 0 ICP of attacker cost. `freezing_threshold` is 2 592 000 s x `idle_cycles_burned_per_day`
(4 938 533 888) and rises as you burn, so the threshold itself moves up to ~148 B.

This matters now: the 6-month neuron is dissolving (162 days left) and `nicp_to_icp` / `cancel_withdrawal` are
the only refund paths. While the reservations are saturated, `process_disburse` and the reward timers fail the
same way, adding latency to a queue already measured in months (47 requests, 43 534 ICP outstanding, oldest
request 221 days).

**Fix:** derive `MAX_CONCURRENT` from `canister_cycle_balance` instead of hard-coding 100, drop `get_full_neuron`
from the hot path for the owner check (the receiver is already cached in the withdrawal request), and/or raise
the balance and set `reserved_cycles_limit`.

## Reproducing

Candid interface: `water_neuron/water_neuron.did`, called over `https://<canister>.raw.icp0.io`.
Deployed `module_hash`: `7fa041dc85b6d72861d8253dea31790bdbb52dcffa8c31f65a365cbd6a657b47`.

- finding 1: `icrc1_balance_of` on `jcmow-hyaaa-aaaaq-aadlq-cai` for the canister's default account, then
  `get_airdrop_allocation(opt principal)` and `claim_airdrop()` from any holder.
- finding 2: `cancel_withdrawal({id: <any neuron id>})` from N distinct principals at once; watch `/metrics`
  (`guards`, `cycle_balance`) and count `insufficient liquid cycles balance` errors.

Contact: github.com/Adituacc
