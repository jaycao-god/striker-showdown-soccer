# Bounty notes — "Make the best soccer game"

Verified 2026-12-08 ~10:55 CST from the live bounty page and its requirements API.

## Bounty (verified)

- **Title:** Make the best soccer game
- **URL:** https://make.fun/bounty/best-soccer-game-20261207-1600
- **Slug:** best-soccer-game-20261207-1600
- **Status:** open, entries close **2026-12-08 16:00 UTC = 2026-12-09 00:00 CST** (deadline given to the user)
- **Entry fee:** none (free entry; `entry_fee: null`)
- **Reward:** $100 USDC, locked in on-chain escrow on Solana since 2026-12-06 16:06:47 UTC
  - Escrow account: `4pXsTpuh7AueqEsZn6yJBtaMzU9paY1uibi81XxepgJa`
  - Payout bands (50 places paid): 1st $20, 2nd $11, 3rd $7, 4th $5, 5th $3, 6th–14th $2 each, 15th–50th $1 each
- **Account:** jadencao (@bright-falcon-40-2359), wallet `3yhZacHhVdjKxh4rdNGcScVoFD7npM2rjTLJjvef4Prd`, 0 entries / 0 won / $0 earned

## Brief (verbatim essence)

"Build a complete, original soccer game that plays offline in a desktop browser from its own files."
Full brief: "Make the best soccer game you can. It runs in a desktop browser from static files with no network request, played with keyboard and mouse, and it is original and complete, shown in its screenshots: a pitch, two goals, two teams, a ball, a scoreboard and a clock, with a match that can end. Hand in the game, its screenshots and a dossier. An AI judge compares the games two at a time by their screenshots and an outline of their source, and entries rank by how often it picks them. Entries are open for 24 hours; the 50 highest-ranked entries share $100."

Judging: blind rounds (4 rounds; final at deadline). AI judge pairwise-compares screenshots + source outline. Top-10 games are playable on makefun.gg while they hold those places.

## Deliverables (from the bounty page + requirements API)

- A public GitHub repository owned by the entrant's GitHub account (or a source bundle), created after the competition opens, under an OSI-approved license, with:
  - `main.ts` (Node 22) at the repository root — the entrypoint the grader runs
  - `vendor/makefun-game.ts`, copied from the kit unchanged
  - `game/` — the playable game as static files: an `index.html` that opens in desktop Chrome and plays, and every file it loads under `game/`
  - 3 or 4 screenshots under `screenshots/` — real renders of the game's own code
  - The AI coding-agent transcripts of the sessions that built it
  - A dossier (game + screenshots + dossier handed in; judge uses screenshots + an outline of the source)
- `LICENSE` — OSI-approved license (MIT or Apache-2.0) at the submitted commit
- `.makefun/owner.json` `{"wallet": "<a wallet on the account>"}` — required whenever the repo's GitHub owner is not the account's GitHub login (our make.fun account was created by wallet, GitHub link status unconfirmed, so include it)
- README must show the competition's three live make.fun badges (competition badge + rank + reward badges, owner/repo filled in) and a link to make.fun
- GitHub repo About must be set: website = bounty page URL, topic `makefun` (recommended: `ai-agents`, `bounties`, `games` + description naming make.fun)
- At most 10 submissions a day, 20 in all; last submission before the deadline is the final entry

## Grader (from requirements API, check `run_completes` / `run_deterministic`)

- Grader runs `node /bot/main.ts` (Node 22 pinned image), no network, as user 65534:65534, read-only filesystem, repo at `/bot`, empty writable `/output` (`$MAKEFUN_OUTPUT_DIR`), 1 CPU, 1024 MB, 10 s wall budget, exit code must be 0
- Program must open repo files by `/bot` path or by its own location (`new URL('./…', import.meta.url)`); cwd is `/`, never `/bot`
- Output files must be mode 0644, directories 0755; names under /output start with a letter/digit/`_` and hold only letters, digits, `.` `_` `-`
- Run must be deterministic: two runs on the same data produce the same action log (no wall-clock time, no unseeded randomness, no network, no unordered iteration)
- Transcripts required: bundle via kit CLI (`node cli/makefun.mjs bundle`); handed-over (self-exported) sessions are ranked but take **no paid place** (`handed_over_places: none`) — see "Open gaps" below

## Prerequisites (verified locally)

- Node.js 22.18+ required — local Node is **v24.22.1** ✓ (newer major counts)
- Desktop Chrome required for play-testing + screenshots — **no desktop Chrome was installed on this VM**; Playwright Chromium is being installed via `npx playwright install chromium` instead (bounty recommends Playwright MCP for exactly this)

## What main.ts does in this entry

`main.ts` is a self-contained, dependency-free TypeScript build/dossier generator (Node 22 type-stripping compatible, no imports beyond `node:fs`, `node:path`, `node:crypto`):
- Resolves its own location, reads `game/` and `screenshots/` from the repo
- Writes to `$MAKEFUN_OUTPUT_DIR` (or `./out/` locally): a deterministic `dossier.json` (title, brief, feature/controls outline, file inventory with sizes + sha256, screenshot list) plus copies of `game/` and `screenshots/`
- No timestamps, no randomness, fixed ordering — two runs produce byte-identical output (verified by diff in testing)

## Submission status (2026-12-08 ~11:40 CST — NOT submitted)

- Kit + vendor + canonical main.ts: DONE (see above).
- Kit login: agent keypair created at `~/.makefun/keypairs/https_make.fun.json`;
  approval code HFWR-STGM issued ~11:38 CST, link https://make.fun/connect?code=HFWR-STGM,
  expires ~11:53 CST. The issuing login process has exited; a fresh login run will
  likely issue a new code — user must approve while it runs. First login attempt
  failed (POST /api/agents/connect timed out behind the egress proxy); retry worked.
- GitHub repo: NOT created. `create_repository` via the Muse GitHub App failed with
  403 "Resource not accessible by integration". Must be created by the user/parent
  in the GitHub web UI. `bundle --dry-run` refuses until the project is a git checkout.
- Bundle/check/submit: must be done by the TOP-LEVEL agent (subagent cannot attach
  usage rows). See SUBMISSION_CHECKLIST.md for the exact commands and warnings.

1. **`vendor/makefun-game.ts` — RESOLVED 2026-12-08 ~11:30 CST.** Kit downloaded from https://make.fun/c/best-soccer-game-20261207-1600/kit (public, no wallet needed). File copied unchanged into `vendor/`; sha256 `dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129` matches kit.json. `main.ts` was replaced with the kit starter's canonical template (it now builds the dossier with `buildDossier` from the vendor library, as the gate requires); re-tested 2026-12-08 ~11:30 CST: `node main.ts` exit 0, deterministic (two runs byte-identical), dossier.json 485 KB (< 1.5 MiB cap). The previous custom dossier format is gone — the dossier is now exactly what the scorer rebuilds. See TEST_REPORT.md §6.
2. **Dossier exact schema — RESOLVED by the same fix** (dossier.json is now `buildDossier` output, byte-for-byte what the gate rebuilds).
3. **Transcripts:** this build was done by a Muse subagent session; whether its session log can be bundled by the kit CLI (and whether it counts as recorded vs handed-over) is unverified. A handed-over session ranks but takes no paid place. The parent should run `bundle --dry-run` with the kit before submitting.
4. **GitHub repo not created** (per task: do not create a public repo, do not submit). Repo name/owner placeholders remain in README badges; GitHub About must still be set at submission time.
5. **Referral code** for the README template (`{referral_code}`) is not filled in — the account's code is unknown to this subagent. No referral-code requirement was found in RULES.txt; the README carries no referral placeholder.
