# Avalanche Evergreen L1 — TxAllowList / ContractDeployerAllowList precompile test

## What this is
This runs Ava Labs' own, unmodified test suite for the two access-control precompiles
the article mentions for Avalanche L1s/Evergreen:

- **Transaction AllowList** (`precompile/contracts/txallowlist`), precompile address
  `0x0200000000000000000000000000000000000002`
- **Contract Deployer AllowList** (`precompile/contracts/deployerallowlist`), precompile
  address `0x0200000000000000000000000000000000000000`

No code was modified and no bypass was attempted. The tests (`simulated_test.go` in each
package, authored by Ava Labs) spin up a real `subnet-evm` VM against a simulated backend
and submit transactions through the normal path: deploy a contract from an address with
no role (should fail), grant/revoke roles through the precompile and through the on-chain
`IAllowList` interface, and confirm the gate's effect each time.

## What it covers, mapped to the article's claims
| Article claim | Covered by |
|---|---|
| "Transaction AllowList restricts which wallet addresses may submit transactions" | `TestTxAllowList/should_not_let_non-enabled_address_submit_txs` (deploy = a transaction; rejected with `ErrSenderAddressNotAllowListed`) |
| "Contract AllowList controls who can deploy smart contracts" | `TestDeployerAllowList/should_not_let_address_with_no_role_deploy_contracts`, `should_allow_enabled_address_to_deploy_contracts` |
| "Both can be updated by authorized operators" | `should_allow_admin_to_add_enabled_address_via_contract`, `should_allow_admin_to_revoke_enabled`, `should_allow_manager_to_add_enabled`/`revoke_enabled`, and the negative cases `should_not_allow_manager_to_grant_admin` / `revoke_admin` / `grant_manager` / `revoke_manager` (manager role is weaker than admin) |

## What this does NOT cover
- **Validator-set permissioning** (who runs a validator) is a separate mechanism
  (subnet/L1 validator management), not tested here.
- **Interchain Messaging** between two permissioned L1s is not tested here.
- This is the precompile in isolation (simulated backend), not a multi-node network
  test — it does not show allowlist *desync* between nodes the way the Besu
  account-permissioning test did. The precompile's state is consensus-level EVM state
  (changed by a transaction, replicated like any other state), which is a structural
  difference from Besu's file-based, per-node account allowlist; this test confirms the
  precompile's access-control *logic*, not a multi-node consensus guarantee.

## Versions
- Repository: https://github.com/ava-labs/subnet-evm
- Commit tested: `edc9ebe7129c6da86587b79af0d659bf3f7f2fb1` (Fri Dec 12 15:57:17 2025 -0500)
- Go: 1.27.5 (module declares `go 1.24.9`)
- `go.mod.mirrors.diff` in `results/` is the set of `replace` directives added only to
  resolve module downloads in a network-restricted sandbox (GitHub mirrors for
  non-GitHub import paths; a handful of unreachable test/vendor-only transitive
  dependencies — gioui, cel.dev/expr, codeberg.org fonts, etc. — were stubbed with empty
  modules because nothing in the tested packages imports them). No file under
  `precompile/` was changed.

## Steps to reproduce
```bash
git clone https://github.com/ava-labs/subnet-evm.git
cd subnet-evm
git checkout edc9ebe7129c6da86587b79af0d659bf3f7f2fb1
git apply go.mod.mirrors.diff   # only needed if your network can't reach the Go module proxy
go test ./precompile/contracts/txallowlist/... ./precompile/contracts/deployerallowlist/... -v -count=1
```
On a machine with normal access to proxy.golang.org, skip the `git apply` step entirely —
the stock `go.mod` already resolves.

## Results
- Run 1 and Run 2 (`results/run1.log`, `results/run2.log`): **154 passed, 0 failed**, both
  runs, same commit. Subtest order differs between runs (Go table-driven subtests do not
  guarantee order), but the set of tests and the pass/fail outcome of each is identical.
