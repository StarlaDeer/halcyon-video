# CLAUDE.md — halcyon-video (StarlaDeer fork)

## What this is

A fork of [halcyon-video](https://github.com/halcyon-video/halcyon-video) — a walkable
first-person 1990s video rental store for your Jellyfin **or Plex** library.

This fork originally existed to add Plex support. **Upstream shipped Plex itself** (v0.4→,
issue #32, closed) with a mature provider architecture, so that goal is done — we track
upstream for it rather than maintaining our own. The fork's purpose is now the creative
divergence the upstream author explicitly points forkers to (their CONTRIBUTING: *"If you
want this project to go a different direction, fork it"*):

- **Reskin** — the store wearing its own identity.
- **Horror layer** — a net-new atmosphere/mode over the 1990s store.
- **VRChat world** — the store as a walkable social space.

Fork home: <https://github.com/StarlaDeer/halcyon-video>. Synced to upstream **v0.11.0**
on 2026-08-28.

## The prime invariant: stay mergeable with upstream

Upstream is one person, moving fast, and accepts **no pull requests** — so our only way to
keep getting their work (Plex hardening, mobile, touch, fixes) is to **pull from them, often,
cleanly.** Every divergence we add is future merge cost. So:

- **Prefer the seams that don't touch tracked upstream files.** In order of preference:
  1. **Data drop-ins** — brand packs / art under `public/user-assets/` (git-ignored by
     design → *zero* divergence, survives every upstream pull untouched).
  2. **New modules** — a feature is a new `store-*.ts` file taking `StoreScene` as its first
     param; new art is a new slot; new fixture is a registry entry. New files rarely conflict.
  3. **Editing an existing upstream file** — last resort. Keep the edit small and localized;
     every line here is a line a future merge can fight over.
- **Do not diverge on the core media/provider layer.** Plex/Jellyfin/demo backends are
  upstream's, done and tested — leave them to upstream so their fixes keep flowing.
- A "regression" for this fork includes **an upstream pull that no longer fast-forwards
  cleanly** because we edited files we didn't need to.

## Branch strategy (keeps upstream pulls trivial)

- **`master` mirrors upstream exactly** — never commit fork work to it. That's what keeps
  `merge-upstream` a clean fast-forward.
- **Fork work lives on `starla-main`** (this doc, and creative modules). Sync = fast-forward
  `master`, then merge `master` into `starla-main`.
- `plex-adapter` + tag `archive/plex-adapter-step1-3` — our superseded independent Plex work,
  kept as a record. Do not build on it.

### Pull the latest upstream

```bash
# master is a pure upstream mirror — sync it server-side (needs gh, StarlaDeer auth):
gh api -X POST /repos/StarlaDeer/halcyon-video/merge-upstream -f branch=master
git fetch origin master && git checkout master && git merge --ff-only origin/master
# then bring it into the fork line:
git checkout starla-main && git merge master
```

## Architecture at a glance (v0.11.0)

- **`src/three-scene.ts` is the spine** — renderer, render-on-demand loop, mode state. Every
  feature is a `store-*.ts` module that takes the scene as its first parameter. **New feature
  = new module** (this is upstream's own extraction rule, and our mergeability rule too).
- **The media boundary is `src/providers/`** — `media-source-provider.ts` is the interface
  (neutral `Title` / `Library` types), with `jellyfin-provider.ts`, `plex-provider.ts`, and a
  demo backend behind `provider-registry.ts` / `active-provider.ts`. `src/jellyfin.ts` /
  `src/plex.ts` hold each backend's HTTP + mapping. **Creative work should not need to touch
  any of this.**
- **Brand / theme / fixtures / signage are data, not code.** A reskin is a brand pack
  (`public/user-assets/brands/<id>/brand.json`: palette, fonts, emblem, wordmarks, rental
  wraps) plus art in the slots — there's even a brand editor in the settings drawer. Five
  store themes already exist (1990, 1993, …) in the theme system.

## Where the creative work goes

- **Reskin → almost entirely data.** Build the store's identity as a brand pack under
  `public/user-assets/` (git-ignored). Little or no tracked-code change → merges for free.
  Run `node tools/list-slots.mjs` for the art-slot manifest.
- **Horror layer → new modules + art + maybe a theme.** A new `store-*.ts` (lighting/audio/
  atmosphere over the existing store), new art slots, possibly a new theme entry. Keep it
  additive; gate it behind a mode/toggle so the base store is untouched when it's off.
- **VRChat world → its own target, scoped separately.** The largest piece and the least like
  the others (a different runtime/export, not a store-*.ts module). Treat as its own project
  phase; don't let early exploration sprawl into core files.

## Guardrails — extract, don't grow

`npm run build` runs, in order: file-budget check (`tools/check-file-budget.mjs`) →
provider-boundary check (`tools/check-provider-boundary.mjs`) → slot/signage check
(`tools/list-slots.mjs --check`) → `tsc` → `vite build`. It must pass before any change is
done.

- **File line budgets** fail the build if a budgeted file grows past its cap. Policy:
  **don't raise the ceiling — extract a new module** (the `store-*.ts` pattern). This also
  serves mergeability: new files conflict less than fattened ones.
- **The provider-boundary check** guards the media abstraction. If it complains, you're
  reaching into a backend from the wrong side — route through the provider interface instead.

Run the full suite after each change:

```bash
npm run test
```

Dev loop: `npm run dev`. **Demo mode** (`src/demo-library.ts`) runs the whole store with no
server — the fastest way to see a reskin or a horror-mode change without touching a real
library. Treat "demo mode still looks right" as the creative checkpoint.

## Commit conventions

The commit log is the fork's own record — write each commit for the person reading history.

- **Branch discipline:** fork work on `starla-main`, never on `master` (see above).
- **Never push without Rikka asking.** Local by default.
- **Every commit builds green** (`npm run test` + `npm run build`) — never commit red. A
  data-only change (brand pack under `user-assets/`) can note `Verified: data-only`.
- **One logical change per commit.** Subject: `type(scope): imperative summary`, ≤72 chars
  (`feat`, `fix`, `refactor`, `docs`, `tools`, `art`).
- **Body explains WHY,** and for anything touching a tracked upstream file, says why the edit
  couldn't be a new module or a data drop-in (the mergeability tax). End with a `Verified:`
  line naming the gates that passed.
- **Trailer:** `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`.

## What not to do

- **Do not commit third-party brand assets.** No real chain's logos, wordmarks, type, or
  store photography — ever, not even "for reference." `public/user-assets/` is git-ignored by
  design precisely so your recreation stays on your machine. This is upstream's one hard rule
  and it is ours.
- **Do not re-solve Plex (or Jellyfin).** Done upstream. Don't resurrect the `plex-adapter`
  branch's code.
- **Do not diverge the core media/provider layer**, or edit tracked upstream files when a new
  module or a `user-assets/` drop-in would do — it breaks clean upstream pulls.
- **Do not raise a file line budget** to pass the build. Extract instead.
- **Do not send fork feature ideas to upstream's tracker** — they're closed unread by policy.
  The fork *is* the venue for them.
