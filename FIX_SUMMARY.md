# FIX SUMMARY — kOaDT/oss-oopssec-store #265 & #267

Repo: kOaDT/oss-oopssec-store (MIT) — intentionally-vulnerable e-commerce CTF app
(Nest/Next.js + Astro docs site). Two fully-verifiable docs issues handled; #266
documented as deferred.

## #267 — EDUCATORS.md says Node 18+, project requires Node 20+  ✔
- **Verified root cause:** both `package.json` and
  `packages/create-oss-store/package.json` declare `"engines": { "node": ">=20.0.0" }`,
  but `EDUCATORS.md`'s requirements table said `Node 18+, npm`.
- **Fix:** table cell `Node 18+, npm` → `Node 20+, npm` (column alignment preserved).
- **Verify:** `grep -rn "Node 18" EDUCATORS.md README.md CONTRIBUTING.md` → nothing.
- **Branch `docs/educators-node-20` @ `813fd2c`** → TheThingInTheThing/oss-oopssec-store.
  Verified via `git ls-remote`. No PR (per mandate).

## #265 — Remove the leftover AstroPaper demo post from the docs site  ✔
- **Verified root cause:** `docs/src/data/blog/adding-new-post.md` (the AstroPaper
  theme's demo post) was the only non-walkthrough post, live on the docs site; the
  only reference was `CONTRIBUTING.md:211` (a dead link to that post).
- **Fix:** deleted `docs/src/data/blog/adding-new-post.md`; repointed `CONTRIBUTING.md`
  link at the upstream AstroPaper documentation per the issue's spec.
- **Verify (the issue's own gate):** `npm run docs:build` succeeded end-to-end —
  `astro check` + `astro build` + `pagefind` → 112 pages built; the demo post is
  absent from `dist/` (0 refs) and from `dist/posts/`.
- **Branch `chore/remove-astropaper-demo` @ `15a1d31`** → same fork.
  Verified via `git ls-remote`. No PR (per mandate).

## #266 — README has no screenshot (and an empty div)  — DEFERRED
- Removing the empty `<div align="center"></div>` is trivial, but the substantive
  half of the issue asks for an actual storefront/player-dashboard screenshot
  captured at 1280px and dropped into `public/`. Producing a *meaningful* product
  screenshot headlessly (auth flows, seeded data, real UI state) is not reliably
  possible without the live app + browser; a stock/blank capture would be worse
  than the current state. Documented; left for a session with a browser toolchain
  rather than half-done.

## Environment note
Docs build was run locally (node v22, 527 packages, ~1m40s build) for honest
verification. No attribution lines in commits per AGENTS.md-style norms.