# Project context and handoff notes

Status of the Upgraded RE Academy website project, for anyone picking it up
in a new Claude session or account. How the code is laid out and how to make
changes is in `CLAUDE.md`; this file covers who has access, what has been set
up, and what is still open.

Last updated: 2026-12-01.

## The project

- **Site:** marketing site for Upgraded RE Academy, a real estate licensing
  and professional development school. Built originally in Google AI Studio,
  now maintained only through this GitHub repo.
- **Repo:** https://github.com/rkorda1234/upgraded-1 (public). Owned by
  `rkorda1234`, the agency that built and maintains the site.
- **Hosting:** Vercel, in the owner's account (Pro plan), project
  `upgraded-1`. Pushes to `main` deploy to production; every other branch gets
  a preview URL that Vercel posts on its pull request.
- **Arrangement:** the site owner keeps the repo and Vercel account and bills
  the client monthly for maintenance. The client can request and publish
  changes herself through her own Claude account.

## Who has access

| Who | GitHub account | Access |
|---|---|---|
| Agency (owner) | `rkorda1234` | Admin. Claude GitHub App installed on this account with "All repositories". |
| Client (Upgraded RE Academy) | `upgradedreacademy` | Write, as a collaborator on this repo only. |

The client also has a second GitHub account, `upgradedacademy` (no "re").
At one point her Claude was connected to that account, which is not a
collaborator, so her connectors page said it could not see
`rkorda1234/upgraded-1`. The fix is either to reconnect her Claude while
signed in to GitHub as `upgradedreacademy`, or to invite `upgradedacademy` as
a collaborator as well. Check which account she is using if she reports
access problems.

## How editing works

Both the owner and the client ask Claude for changes in plain English at
claude.ai/code with this repo selected. Claude makes the change on a branch,
opens a pull request, and shares the Vercel preview link. When the person
says "publish it" (or similar), Claude merges the pull request into `main`
itself. The full routine is under "Workflow for the people editing this
site" in `CLAUDE.md`.

Neither person needs the other's approval to publish.

## Done so far

- Pull request #1 (merged): added `CLAUDE.md` and `package-lock.json`.
- Pull request #2 (merged): added the publishing workflow to `CLAUDE.md`.
- Verified that the project installs, builds (`npm run build`) and
  type-checks (`npm run lint`) cleanly, and that no API keys are committed.

## Open items

- **Pull request #3, "Protect the chat endpoint from abuse"** (branch
  `claude/kind-turing-nr6hrc`): open, Vercel preview build passing, no merge
  conflicts. It locks `/api/chat` to same-site requests and adds rate and
  size limits, because the open endpoint could run up Gemini costs (a $770
  spike was suspected to come from a similar endpoint). It is waiting for the
  owner to review and merge:
  https://github.com/rkorda1234/upgraded-1/pull/3
- **Vercel deploys of the client's commits:** not yet confirmed. On her first
  pull request, check that Vercel builds a preview. If Vercel blocks it
  because she isn't on the Vercel team, add her as a team member or have the
  owner merge her changes.
- **API keys:** `GEMINI_API_KEY` and `GOOGLE_MAPS_PLATFORM_KEY` are set in the
  Vercel project and billed to the owner's Google account. They are not in
  the repo.
- **GoHighLevel:** the contact form, waiting-list form and chat bubble are
  GoHighLevel embeds. Changes to those forms are made in GoHighLevel, not in
  this repo.

## Picking this up from another Claude account

1. Connect that Claude account to GitHub as `rkorda1234` (Claude settings →
   Connectors → GitHub). The Claude GitHub App is already installed on that
   account.
2. Start a session at claude.ai/code with `rkorda1234/upgraded-1` selected.
   Claude reads `CLAUDE.md` automatically; point it at this file for the
   history and open items.
3. For Vercel tasks, connect the Vercel connector to the owner's Vercel
   account.
