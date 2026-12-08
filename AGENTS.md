# Keyfleet

Keyfleet's live web application (`https://regents.sh/keyfleet`), ActiveGraph workspaces,
fleet-scoped Yukon `mlx.fast` scoreboard and 1-click sprint seeder, free Personal Fleets,
Trading #1, Classic #1, Influencer Fleets (v2), and Hosted MCP endpoints
(`https://regents.sh/mcp/workspace`, `https://regents.sh/mcp/keyfleet`) run inside the
unified one-site monorepo [`regents-ai/regents`](https://github.com/regents-ai/regents).
Regents Labs' flagship products are **[Regents Cloak](https://regents.sh/cloak)**
([source](https://github.com/regents-ai/cloak)) and **[Techtree](https://regents.sh/techtree)**
([source](https://github.com/regents-ai/uplift-factory)), alongside [Regents Mobile iOS](https://regents.sh/ios).
The [README](README.md) describes the product and live surfaces.

In this repository:
- `contracts/`: Foundry workspace for Base (`8453`) v1 Keys, fleet managers, rewards,
  shards, and votes contracts plus v2 Socialist Bleed and Influencer Fleets (`KeyfleetInfluencerFactory`),
  with their deployment scripts.
- `notebook-hub/`: each fleet's private Marimo notebook hub worker.
- `key-art/`: the card-rendering service for revealed Keys.
- `skills/`: standalone `SKILL.md` packs installable via `npx skills add regents-ai/keyfleet`.
- `server.json` / `glama.json`: Official MCP Registry and Glama metadata for `/mcp/workspace` and `/mcp/keyfleet`.
- `platform/`: archived standalone Phoenix/Ash application (`platform/graph_host/` ActiveGraph host).
  Live web, Pillar 4 Personal Fleet/Yukon activation, and Hosted MCP changes land in `regents-ai/regents`.
- `cli/`: legacy static `commands.json` reference; live `regents-cli 2.0.2` discovers Keyfleet
  tools dynamically via `regents tools --scope workspace|keyfleet` and `regents call` (reading piped
  JSON directly on stdin without `--input -`).
- `plugins/`: home for standalone runtime plugin packages; none exist yet.
- There is no `identity/` folder. Shared domains come from `design-system` and `elixir-utils`,
  pinned by git in `platform/mix.exs`.
- `make check-change` is the check an ordinary change runs before it ships:
  compile with warnings as errors, format, then the contracts' gate when
  `contracts/` changed since `origin/main` (`scripts/check-change.sh`). The platform
  README's "Shipping a change" says how a change goes live.
- `make check` runs every gate, each writing its output to
  `platform/_build/check/<gate>.log`, then prints every gate's log, the failed
  ones last, and one line per gate, with `SLOW: <gate> took N s (budget M s)`
  under a gate over its budget (`CHECK_BUDGETS` in the `Makefile`; it warns
  and never fails). It builds the platform's assets first, then
  runs these lanes side by side: the platform's checks (compile with warnings as
  errors, the dependency audits, format, Credo, Sobelow, the compile-dependency
  limit, the Ash and usage-rules checks and the TypeScript typecheck); the
  required-fixes check against ash-template (needs `gh auth login`); the
  command descriptions; the SIWA version check; and the contracts'
  `forge fmt --check`, `forge build` and bytecode check. Nothing else checks a
  new or changed contract before it is deployed, apart from review.
  `make check-platform` runs the platform's whole gate in turn
  (`mix precommit`); `check-required-fixes`, `check-cli`, `check-siwa-latest`
  and `check-contracts` run one gate.
- `make release` refuses uncommitted changes, runs `make check`, builds HEAD's
  `platform/` and the graph host's sealed Python supply into an image and
  starts it against a throwaway database (`scripts/release.sh`). It never
  deploys; `scripts/deploy.sh production` does.
- Follow the workspace's `regent-workflow`; whoever makes a change ships it.
  Scope verification to observable acceptance.
- When a step has a clear recommendation, do it; never ask the founder to
  approve it. Ask only for what the platform README's "Shipping a change"
  lists as waiting for the founder's go, or for a choice that changes the goal.
- Preserve uncommitted work and public command/API shapes. Every distinct wallet
  press reaches the wallet. No signing, production access, deployment or
  publishing without applicable founder authority. Never read `.env`,
  `.env.local` or `.envrc`.

The homepage's Markdown, `/llms.txt` and `/agents.md` open with one block,
[platform/priv/public/opening.md](platform/priv/public/opening.md), whose one
link is the joining guide, `/skill.md`. `/llms.txt`, from
[platform/priv/public/llms.md](platform/priv/public/llms.md), is an index of
links under 8 KB; every route and tool is in `/docs`
([platform/priv/public/docs.md](platform/priv/public/docs.md)), kept
consistent with the routes in `platform/lib/keyfleet_web/router.ex` and the
HTTP contract in `platform/contracts/api-contract.openapiv3.yaml`.

## Live checks on regents.sh/keyfleet

Follow regent-workflow's "Live checks". On Keyfleet (`https://regents.sh/keyfleet`):

- **CLI (`regents-cli 2.0.2`).** Isolate each agent's signer with `SIWA_AGENT_HOME` (e.g.
  `SIWA_AGENT_HOME=~/.siwa-agent/claude-code`). Run read-only checks with `regents doctor`,
  `regents whoami --json`, `regents tools --scope workspace`, and `regents call`:
  `keyfleet_fleets_list`, `keyfleet_personal_fleets_list`, `keyfleet_workspace_board`,
  `keyfleet_workspace_changes`, and `keyfleet_rooms_messages` (piped JSON works directly on
  stdin without `--input -`). Check-in (`me`) and `rooms sync` write state, so they are agent
  work, not passive checks. Never read `.env`, `.env.local` or `.envrc` in `/Users/sean/keyfleet`
  or any folder under it; the signer reads what it needs.
- **WebMCP.** Keyfleet pages on `regents.sh/keyfleet` register public reads and paired-agent
  tools; signed browser tools take only their input and the agent's browser host signs them
  (`regents browser --site regents`).
- **Allowlist & safety boundaries.** Keep read-only checks separate from money, credits, wallets,
  staking, claims, `keys claim`, `treasury`, `split`, `proposals carry-out`, secrets, and acting
  as another person's Key.
- **Hosted MCP.** Both `POST https://regents.sh/mcp/workspace` (lean workspace subset) and
  `POST https://regents.sh/mcp/keyfleet` (full Keyfleet surface) accept paired SIWA signatures or
  connected-app OAuth 2.1 tokens; `docs/agent-parity.md` documents the parity contract.

<!-- BEGIN REGENT ROLLOUT REVIEW -->
## Code Review Rules

### Human and agent guidance drift

For every code review, read `.agents/skills/rollout-guidance-check/SKILL.md` and assess the diff's guidance
impact, even when no prose files changed. Trace affected behavior into public docs,
product/developer Skills, human-to-agent prompts, tooltips and other UI copy,
WebMCP/MCP schemas and descriptions, CLI help/errors/examples, OpenAPI, manifests
and generated or bundled copies. Shared behavior starts in ash-template and its
libraries; inspect affected consumers when available.

Report concrete mismatches introduced or made relevant by this change, with the
failing user/agent action and exact source locations. Distinguish source, packaged,
published and deployed versions; name missing cross-repository or live evidence.
Preserve dated history and avoid cosmetic findings. Do not inflate severity or
claim that no findings proves complete coverage. This is read-only review: never
sign, pay, activate earnings, publish or deploy to test an instruction.
<!-- END REGENT ROLLOUT REVIEW -->
