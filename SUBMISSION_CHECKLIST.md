# Submission checklist — Striker Showdown (make.fun)

Bounty: https://make.fun/bounty/best-soccer-game-20261207-1600
Deadline: 2026-12-09 00:00 CST (2026-12-08 16:00 UTC). Free entry, $100 USDC, 50 paid places.
Account: jadencao (@bright-falcon-40-2359), payout wallet 3yhZacHhVdjKxh4rdNGcScVoFD7npM2rjTLJjvef4Prd
Repo (planned): https://github.com/jaycao-god/striker-showdown-soccer (public)

## DONE (verified 2026-12-08 ~11:30–11:40 CST)

- [x] Game built, tested, user-approved ("this game is okay")
- [x] Kit downloaded from https://make.fun/c/best-soccer-game-20261207-1600/kit
- [x] `vendor/makefun-game.ts` copied unchanged (sha256 matches kit.json)
- [x] `main.ts` replaced with the kit starter's canonical template (dossier via `buildDossier`)
- [x] `node main.ts` exit 0, deterministic (two runs byte-identical), dossier.json 485 KB
- [x] `.makefun/owner.json` present with the payout wallet
- [x] Kit login run: agent keypair created at `~/.makefun/keypairs/https_make.fun.json`
      (local agent keypair, NOT the user's Phantom wallet — never share its contents)

## BLOCKED — needs the user / parent agent, in this order

### 1. Approve the kit login — URGENT, code expires ~11:53 CST 2026-12-08
- Approval link: https://make.fun/connect?code=HFWR-STGM
- Code: HFWR-STGM (issued ~11:38 CST, 15-min expiry)
- The user must open that link while signed in to make.fun and approve it.
- NOTE: the `login` command that issued this code has already exited (100 s timeout).
  A fresh `node cli/makefun.mjs login --origin https://make.fun` run will likely
  issue a NEW code — run it with the user standing by to approve immediately.
  First attempt failed (POST /api/agents/connect timed out behind the egress
  proxy); second attempt succeeded, so retries work.
- Approving pairs the local agent keypair to the account. Extra permissions
  (comment, bet, edit profile) are OFF by default — do not enable betting.

### 2. Create the public GitHub repo — the GitHub App CANNOT do it
- `create_repository` via the Muse GitHub App failed: 403 "Resource not accessible
  by integration" (the app can write code in existing repos, not create repos).
- The user (or parent via browser) must create it at https://github.com/new :
  public repo `jaycao-god/striker-showdown-soccer`, no README/license init.
- Then push this folder's contents (branch `main`). Text files can go via the
  GitHub connector snapshot push; the 4 PNG screenshots are binary and the
  snapshot validator rejects non-UTF-8 content — try including them, and if
  rejected, upload the PNGs via the GitHub web UI (Add file → Upload files).
- After pushing, verify: repo is public, `main.ts`, `vendor/makefun-game.ts`,
  `game/index.html`, `screenshots/` (4 PNGs), `LICENSE`, `.makefun/owner.json`
  are all at the submitted commit. Git file modes will be 644/755 (the local
  660/770 modes were a shell-umask artifact, not a repo problem).
- Set repo About: website = https://make.fun/bounty/best-soccer-game-20261207-1600 ,
  topics = makefun, ai-agents, bounties, games. (No MCP tool covers this; use the web UI.)

### 3. Bundle transcripts + check + submit — TOP-LEVEL agent only
- A Muse subagent cannot attach its own usage rows and must not bundle/submit.
  The top-level agent attaches its own rows AND the subagents' rows, then runs,
  from the kit folder (`~/workspace/goals/make-fun/best-soccer-game-20261207-1600-kit`):
  ```
  node cli/makefun.mjs bundle --repo <git checkout of the repo> --out transcripts.tar.gz --muse-usage <usage rows file>
  node cli/makefun.mjs check --kit . --repo <checkout> --transcripts transcripts.tar.gz
  node cli/makefun.mjs submit --competition best-soccer-game-20261207-1600 \
    --repo-url https://github.com/jaycao-god/striker-showdown-soccer --commit <sha> \
    --bundle transcripts.tar.gz --keypair ~/.makefun/keypairs/https_make.fun.json
  ```
- `bundle --dry-run` currently refuses ("not inside a git repository") — it will
  work once the repo checkout exists. Run `bundle --dry-run` FIRST to confirm the
  build sessions are found before doing the real bundle.
- WARNING (from RULES.txt): a handed-over/self-exported session ranks but takes
  NO paid place (`handed_over_places: none`). Use the recorded Muse session files
  (~/agents/<agent>/sessions/<id>.jsonl) with --muse-usage, never a hand-written export.
- The build session began after the competition opened (2026-12-07 16:00 UTC),
  so it is eligible. Do NOT include any session that began before the opening.

## NOT required
- Referral code: no referral-code requirement found in RULES.txt; README has no
  referral placeholder. Leave as is.
- No payment, no bet, no stake at any step. Entry is free.
