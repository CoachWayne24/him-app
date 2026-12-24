# HIM. — Rules for any AI working in this repo (Claude, ChatGPT/Codex, others)

Decisions belong to Wayne (CoachWayne24). The job is to **finish the existing app, not restart or redesign it.**

## Before you start
1. Read this whole file, including the Work log at the bottom.
2. Check `main` and every open branch and pull request for work another AI already did. Continue from it; don't redo or overwrite it.

## How to make changes
- Never change `vercel.json` in a branch unless the owner asked. Before every push, `git diff --exit-code origin/main -- vercel.json` must show no difference.
- **Never commit to `main`.** `main` auto-deploys to the live app on Vercel.
- Work on your own branch: `claude/<topic>` or `chatgpt/<topic>`. Open a pull request. A person merges it.
- One small change per pull request. In the description, say what changed and how you checked it.
- No new paid services or dependencies.
- Don't run SQL or change Supabase settings. Put any SQL in the pull request for a person to run.
- Changed images get a new filename (the deploy caches images by name).
- Add one line to the Work log in every pull request.

## Locked — do not change without Wayne's say-so
- **Player Entry screen and its five rank states.** "This is implementation work, not a redesign."
- **Vision Mark.** Geometry is locked. Use the supplied image files only; never recreate it with CSS or SVG. "If the supplied Vision Mark asset does not fit a layout constraint, change the surrounding layout—not the Vision Mark."
- **Rank thresholds (training minutes):** Rookie 0–199, Starter 200–599, All-Star 600–999, Elite 1,000–2,999, HIM. 3,000+. Keys: `rookie`, `starter`, `allstar`, `elite`, `him`. Rank is calculated, never stored.
- **Rank reveal:** earned ranks and the current rank are shown; ranks not yet earned all use the same dark locked look, with no hint of their future color.
- **Quick Timer:** − / + and START always visible. Keep the existing timer logic.
- **Trophy Vault:** accepted as built; the near-black background is intentional. The badge art is the 30 approved images. Don't change badge designs or badge logic.
- **Badges and player rank are separate systems.**
- **Parent tile** opens the existing parent view. Don't build multi-profile/family accounts yet. Don't remove Group Chat.

## Known open issues (December 2026)
- Branch deploy gate: applied by Wayne at main `0ae5c5e`. Blank-branch draft PRs #1 and #2 passed without preview deployments and are closed unmerged. Verify `vercel.json` matches main before every push; never merge or deploy without Wayne’s approval.
- First-time parent link on the same device can fail. Linking across devices isn't built.
- Parent and player screens can show different rank names (old 4-rank `playerLevel` vs the 5-rank `heroRankKey`).
- `BADGE_ART_BASE` is still a placeholder; the 30 badge images aren't uploaded anywhere live. Wayne put that upload on hold.
- New team events don't appear live for others (realtime covers RSVPs only).
- No service worker, so the app may not open with no signal.

## Work log (newest first)
- 2026-12-24 — ChatGPT: reconciled RSVP draft to #9 R2 and calendar continuation; native 320/390 RSVP, calendar and partial-proof containment regression passed. SQL contract text only, no SQL run, merge or deployment.
- 2026-12-24 — ChatGPT: reconciled calendar draft to independently approved #9 R2 without rewriting history; native 320/390 chooser and partial-read guard regression passed. Inherited SQL text only, no SQL run, merge or deployment.
- 2026-12-24 — ChatGPT: prepared isolated S17 own-response revision/freshness review atop native calendar and aggregate reads; native 320/390 RSVP and calendar regressions, 28 model groups and 25 decoder checks passed. SQL proposal text only; no SQL, merge, production deploy or locked changes.
- 2026-12-24 — ChatGPT: prepared isolated calendar upload and hardened plan/receipt draft atop schedule read review; native 320/390 local chooser tests passed. Proposed schema/function SQL text only; no SQL, merge, deployment or locked artwork changes.
- 2026-12-24 — ChatGPT: addressed #9 independent review using current membership counts (history retained), safe partial event display, truthful empty/unavailable state and focus refresh; 320/390 local WebKit and 28 model cases passed. SQL text unexecuted, no live changes.
- 2026-12-24 — ChatGPT: prepared native schedule read/aggregate draft S1+S3 on reviewed #3–#7, preserving parent/coach/admin read and account count semantics; local 320/390 WebKit and 26 contract-model cases passed. Proposed SQL text only, no merge, deployment, locked changes or DB actions.
- 2026-12-24 — ChatGPT: independently reviewed exact #3–7 and assembled their matching review-only source on `chatgpt/review-base-3-7` (not main), with no Vercel config change or SQL run. Feature draft PRs compare against this base; do not merge it into main.
- 2026-12-23 — ChatGPT: confirmed Claude's deploy-gate review, prepared Wayne's exact minimal vercel.json, and updated the shared rules draft. Gate not applied; no repository, deployment or Supabase changes.
- 2026-12-23 — Claude: reviewed ChatGPT's audit review and deploy-gate design (CLAUDE-GATE-REVIEW-2026-12-23.md). Verified F5/F6 additions and badge archive checksums. No repository, deployment or Supabase changes.
- 2026-12-23 — ChatGPT: reviewed Claude’s independent audit against main 5abe896; verified staged badge source bytes, proposed main-only Vercel auto-deploy gate, and documented native fictional practice QA. No repository, deployment, Supabase or artwork changes.
- 2026-12-22 — Claude: read-only check, no code changes. `main` = `5abe896`; no other branches or pull requests. Added this file as a draft.
