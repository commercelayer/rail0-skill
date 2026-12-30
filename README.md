# rail0-skill

[![Claude Agent Skill](https://img.shields.io/badge/Claude-Agent_Skill-8A2BE2)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
[![Install via skills.sh](https://img.shields.io/badge/skills.sh-npx_skills_add-111827)](https://skills.sh)
[![rail0](https://img.shields.io/badge/rail0-gateway-00A3FF)](https://rail0.xyz)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

> Make and manage **stablecoin (USDC) payments** over the [rail0](https://rail0.xyz)
> gateway from an AI agent — the full **authorize → capture** lifecycle plus
> charge, void, release, refund, and dispute — driven by the `rail0` CLI.

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview).
Point your agent at a rail0 gateway and it can take, capture, refund, or cancel
stablecoin payments *correctly*: the skill encodes the lifecycle rules, who signs
what, and the asynchronous **act → wait** pattern (`-w`) so operations never race the chain.

## Install

```sh
npx skills add commercelayer/rail0-skill
```

The skill drives the [`rail0` CLI](https://github.com/commercelayer/rail0-cli), which has
to be on your `PATH` (see [Requirements](#requirements)). Its install script fetches the
latest release, checks it against the release checksums, and puts `rail0` (and the `r0`
alias) in `~/.local/bin`:

```sh
curl -fsSL https://raw.githubusercontent.com/commercelayer/rail0-cli/main/install.sh | sh
```

Then just ask your agent to make or manage a rail0 payment.

## Quickstart — what the agent runs

```sh
export RAIL0_BASE_URL=https://api.stg.rail0.xyz   # the test gateway, on Arc Testnet
rail0 auth login -p @payee          # a session for reads; signing commands sign in themselves

# Authorize 10 USDC into escrow, then capture it. -w waits for each on-chain step;
# --yes is required for fund-moving commands in a non-interactive shell.
PID=$(rail0 payments create -F <payer> -T <payee> -t USDC -a 10.00 -c 5042002 \
        -p @payer -q)
rail0 payments authorize "$PID" -p @payee -w
rail0 payments capture   "$PID" -a 10.00 -p @payee --yes -w
```

The default gateway is production, `https://api.rail0.xyz`, on Arc mainnet. It is **not open
yet**: its address does not answer. Until then use the test gateway above, with test funds only
(test USDC, which also pays the network fees, comes from
[Circle's faucet](https://faucet.circle.com)).

## Lifecycle at a glance

| Operation | Who signs | What it does |
|---|---|---|
| **authorize → capture** | payer creates + signs, payee authorizes and captures | hold funds in escrow, capture later (partial or full) |
| **charge** | payer creates + signs (`-C`), payee charges | one-shot: pay through immediately, no escrow |
| **void** | payee | cancel an untouched authorization (before any capture, also once `expired`) |
| **release** | payer or payee | return the uncaptured escrow after `authorization_expiry` (`released` when nothing was captured; `refunded` when it leaves both balances at zero; otherwise status unchanged) |
| **refund** | payee | return captured funds to the buyer (partial or full; `refunded` only when fully settled) |
| **dispute / close** | payer | buyer signal — no funds move; optional reason code from `rail0 disputes reasons` |

See [`references/lifecycle.md`](skills/rail0-payments/references/lifecycle.md) for the state machine, guards, and the two on-chain balances that drive the next legal step.

## Requirements

- The [`rail0` CLI](https://github.com/commercelayer/rail0-cli) ≥ v1.6.0 on your `PATH` — agent mode (`RAIL0_AGENT=1`: one JSON envelope per command, exit codes for every outcome). Older CLIs (≥ v1.3.0) still work through `--json`; see the skill's *Agent mode* section Help as data (`rail0 help <command>`), the `page` of a list and the finer exit codes (`2` for any mistake in the call, `3` when no session is stored) need ≥ v1.10.0; the skill says what to do before that.
- `jq` — to read fields from the CLI's JSON envelope (`.data.…`, `.error.code`)
- A reachable rail0 gateway — set `RAIL0_BASE_URL`

## What's inside

- [`SKILL.md`](skills/rail0-payments/SKILL.md) — the skill: mental model, setup, per-operation recipes, error handling, safety
- [`references/`](skills/rail0-payments/references/) — lifecycle/state-machine + the full command reference
- [`evals/`](skills/rail0-payments/evals/) — the test prompts used to validate the skill (the first four pass end-to-end on Arc testnet; `agent-mode-over-capture-is-refused` runs once CLI v1.6.0 is released)

> Waiting for the chain is built into the CLI (`-w` on every lifecycle command, and
> `rail0 payments wait`), so the skill needs nothing bundled to run.

## Branches

Pull requests target `release/milestone`, which collects the next changes. One pull
request `release/milestone` -> `main` brings them in: it needs an approving review and
is merged with a merge commit, keeping `release/milestone`. The skill is not published as
a package: what is on `main` is what agents install.

A release takes three steps, as in the rail0 gateway, indexer and admin:

1. `bin/release-prepare` on `release/milestone` computes the next version from the merged
   pull requests (a breaking change gives major, `feat` gives minor, anything else gives
   patch; the first release takes an explicit `X.Y.Z`). It commits the version in
   `VERSION` and opens or refreshes the release pull request below its author's summary.
2. A reviewer who neither opened it nor wrote any of its changes approves it. The
   `release / third-party approval` status says whether that approval is there.
   The `New release version` check ([`.github/workflows/release-version.yml`](.github/workflows/release-version.yml)) fails until the
   pull request sets a version greater than the latest `vX.Y.Z` tag (any but `0.0.0`
   before the first release). A draft is not checked: the check runs when the pull
   request is marked ready.
3. When it is merged, `.github/workflows/release.yml` tags the merge commit `vX.Y.Z`,
   creates the GitHub release from the notes and posts to Slack.

## Security

Private keys stay local. The CLI signs locally and sends only **signatures and
signed transactions** to the gateway — never the key. Prefer the OS keychain
(`rail0 keys add` → `@name`) or a secrets-manager-injected `RAIL0_PRIVATE_KEY`;
never paste a raw key inline. See the skill's *"Signing keys stay local — reference
them, never embed them"* setup step, and [`SECURITY.md`](SECURITY.md) for the full trust model.

## License

MIT © Commerce Layer — see [LICENSE](LICENSE).
