# Agent Tab

**Give your AI agent a tab, not your keys.**

Agent Tab is a [Gno.land](https://gno.land) realm that lets an AI agent spend
ugnot inside on-chain rules set by its owner — the Gno port of the
[Leash](https://github.com/line-gram/stellar-agent-wallet) agent-wallet concept
from Stellar/Soroban.

An agent that can pay for API credits, compute, or data needs a funded key —
and whoever holds that key can drain it. Agent Tab splits the keys:

- The **owner** (human) funds the realm and sets the rules.
- The **agent** (bot) can do exactly one thing: `Pay(to, amount, memo)`.

Every payment is checked by the realm before any coin moves:

- `to` must be on the owner-managed **payee whitelist**
- `amount` must be at or under the **per-transaction limit**
- cumulative spend per UTC day must stay at or under the **daily limit**
  (window rolls over from block time — no keeper)
- each payee can carry its own **per-payee daily cap** inside the global budget
- spending stops instantly when the owner calls **`Pause()`**
- the owner can **rotate the agent key** (`SetAgent`) after a leak, and
  **withdraw** at any time — withdrawals ignore agent limits and pause

If the agent key leaks, the worst case is bounded: whitelisted addresses only,
up to the daily cap, until the owner pauses or rotates.

## Status (2026-12-16)

Submitted to the Gno.land Onyx testnet and parked under its inert
package-approval policy, awaiting enable by the approval oracle
(addpkg tx `e4lbNznTWJvw+Kj+s0f5XyFEEeacEwroQ9VmcxG6NNE=`).
Realm path: `gno.land/r/g108dlflyehgntu895lm3fwdlpeqa23dqujjxdme/agenttab`.
Until enable, the realm is not live; the dashboard shows clearly
labelled mock data. Local verification: 13/13 unit tests pass
(`gno test . -v`), `gno fmt` / `gno lint` clean.

## Layout

```
agenttab/
  agenttab.gno        realm code (policy kernel + crossing entry points + Render)
  agenttab_test.gno   unit tests (fake banker, no chain needed)
  gnomod.toml         module path — set deployer address before deploying
web/
  index.html          single-file dashboard (mock until deployed, then reads RPC)
```

## Test locally

```sh
cd agenttab
gno fmt ./...
gno lint ./...
gno test . -v
```

## Deploy to Onyx testnet

Prerequisites: `gno` + `gnokey` installed, a key created, and testnet ugnot
from the faucet (https://faucet.gno.land — captcha, one claim).

```sh
# 1. Create keys (owner = deployer; agent = the bot's key)
gnokey add agenttab-owner
gnokey add agenttab-agent

# 2. Set the realm path namespace to the deployer address in gnomod.toml:
#    module = "gno.land/r/<owner-g1-address>/agenttab"

# 3. Simulate, then deploy (storage deposit is charged per byte; check the
#    simulated gas/storage before broadcasting)
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<owner-g1-address>/agenttab" \
  -pkgdir ./agenttab \
  -gas-fee 1000000ugnot -gas-wanted 20000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
  -simulate only \
  agenttab-owner
# re-run without -simulate only to broadcast

# 4. Configure: set agent, limits (ugnot), whitelist a payee with a cap
gnokey maketx call -pkgpath "gno.land/r/<owner>/agenttab" -func SetAgent \
  -args "<agent-g1-address>" -gas-fee 100000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 agenttab-owner
gnokey maketx call -pkgpath "gno.land/r/<owner>/agenttab" -func SetLimits \
  -args 10000000 -args 1000000 -gas-fee 100000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 agenttab-owner
gnokey maketx call -pkgpath "gno.land/r/<owner>/agenttab" -func AddPayee \
  -args "<payee-g1-address>" -args 8000000 -gas-fee 100000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 agenttab-owner

# 5. Fund the realm (owner sends ugnot with the call)
gnokey maketx call -pkgpath "gno.land/r/<owner>/agenttab" -func Fund \
  -send 20000000ugnot -gas-fee 100000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 agenttab-owner

# 6. Agent pays within limits (signed by the agent key)
gnokey maketx call -pkgpath "gno.land/r/<owner>/agenttab" -func Pay \
  -args "<payee-g1-address>" -args 500000 -args "api-credits" \
  -gas-fee 100000ugnot -gas-wanted 2000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 agenttab-agent

# 7. View state
#    https://onyx.testnets.gno.land/r/<owner>/agenttab
```

Notes:

- Realm paths cannot be redeployed — pick the path once; fixes go to a new
  path (e.g. `agenttab2`).
- Gas fee must be in ugnot. Always `-simulate only` first and size
  `-gas-wanted` from the simulation.
- After deploying, set `REALM_PATH` in `web/index.html` to read live state.

## Status

Built for Gnome Tavern (DoraHacks, deadline 2026-12-18 09:00 CST).
Realm + tests complete locally (13/13). Submitted to Onyx testnet 2026-12-15
(addpkg tx `e4lbNznTWJvw+Kj+s0f5XyFEEeacEwroQ9VmcxG6NNE=`, height 1868944).
Onyx uses the inert code-submission policy: the package is parked until the
gpao approvals oracle enables it, after which it is live at
https://onyx.testnets.gno.land/r/g108dlflyehgntu895lm3fwdlpeqa23dqujjxdme/agenttab
Note: under inert, `init()` runs in the approver's transaction, so the owner
is an address literal in the source, not `unsafe.OriginCaller()`.
Post-enable configuration + live pay/reject test: `./configure-and-test.sh`.

## License

MIT
