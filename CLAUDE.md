# BaseCamp — Claude Code Instructions

This is a family organiser Progressive Web App (PWA) built with Vue 3 and hosted on
Firebase Hosting. Family devices install it via the browser's "Add to Home Screen" flow.

---

## Quick reference

- **Stack:** Vue 3 (`<script setup>` only), Vite, Vuetify 3, Pinia, Firebase (Firestore + Auth + Hosting)
- **Users:** Parents (Android), children (Fire tablets via Google Family Link), Chromebook
- **Run:** `npm test` then `npm run test:integration` before every commit
- **Deploy:** Dev deploys via PR label — add `deploy-to-dev` to a PR to deploy that branch to dev (`deploy-to-dev` is removed on success; `on-dev` is added to show what is live, and removed automatically if a new commit is pushed to that PR). Dev can also be triggered manually via the Actions UI. Always ask before deploying. Prod auto-deploys on every merge to `main` via `.github/workflows/deploy-prod.yml` (also runnable manually with `npm run deploy:prod` from `main`)
- **Key complexity:** `src/stores/pocketMoney.js` uses UTC-based date math — read `src/stores/CLAUDE.md` before touching
- **Dependabot PRs:** reviewing one includes updating the overrides and dependency notes it makes stale, in the same PR. See **Reviewing Dependabot PRs**
- **Schema changes:** Follow expand–migrate–cut in `docs/schema.md` before any rename, removal, or restructure
- **Offline:** Update Pinia state immediately, fire Firestore write in background, never await write in UI
- **Theme:** "BaseCamp" is a provisional name — do not apply outdoor/camping visual theme

---

## Project structure

See `docs/project-structure.md` for the annotated file tree.

Key subdirectory docs: `src/stores/CLAUDE.md` (store internals), `src/views/CLAUDE.md` (UI principles), `src/firebase/CLAUDE.md` (emulator/App Check).

---

## Authentication flow

Understanding this flow is essential for any work on auth, routing, or store setup.

1. `src/main.js` calls `authStore.startAuthListener()` before mounting the app.
2. `startAuthListener` sets up Firebase `onAuthStateChanged`. It resolves an `authReady` promise when the initial auth state is known — this prevents routing decisions before Firebase has loaded the persisted session.
3. The router guard in `src/router/index.js` `await`s `authReady` on every navigation, then:
   - If not authenticated → redirect to `/login`
   - If authenticated → call `familyStore.resolveFamily(uid)` to look up `users/{uid}` in Firestore
   - If no family found → redirect to `/setup`
   - If family found → proceed to the requested route
4. `LoginView.vue` calls `authStore.signInWithGoogle()`, which opens a Google popup requesting the `profile.agerange.read` scope, then calls the Google People API to check whether the user is a minor. The `isMinor` flag is persisted to `localStorage` and restored by `startAuthListener` on subsequent visits.
   - **`isMinor` fails open by design.** If the People API call fails or returns no age data, `isMinor` defaults to `false` (treated as adult) with no error. This means the `profile.agerange.read` scope must be registered and granted on **each** Firebase project (a per-environment console step — see README); if it is missing on a project, children are silently treated as adults there. Note this is a UX guard only — the parent-only "Create family" restriction is enforced client-side, not in `firestore.rules`.
   - Children use Google Family Link managed accounts — these work fine via the browser OAuth flow without Play Store involvement.
5. `SetupView.vue` handles first-time setup:
   - **Create a family** (parents only — hidden when `isMinor` is true): writes a new `families/{id}` document and an `inviteCodes/{code}` document, then redirects home.
   - **Join a family** (all users): looks up the invite code in `inviteCodes`, adds the user to `families/{id}/members`, then redirects home.

---

## Store lifecycle

The data stores (`family`, `shopping`, `pocketMoney`, `jobs`, `wishList`) all follow the same pattern:

- `setup(...)` — subscribes to Firestore via `onSnapshot`, populates reactive state
- `teardown()` — unsubscribes the listener, clears state

`App.vue` watches `familyId` and calls `setup`/`teardown` on `shopping`, `jobs`, and `wishList` when it changes. Always call `teardown()` in `onUnmounted` when adding new listeners to a store.

**`pocketMoney` store exception:** `pocketMoney.setup(familyId, currentUser)` requires the user's `role` to decide whether to subscribe to the whole collection (parent) or a single document (child). `role` is only available after the `families/{familyId}/members` snapshot fires — which happens asynchronously after `familyId` becomes non-null. `App.vue` therefore watches `family.currentUser` (not `familyId`) to set up the pocketMoney store.

**`pocketMoney` write semantics and UTC date math** — payment accrual is UTC-anchored (do not change to local time; tracked in GitHub issue #15). Full detail in `src/stores/CLAUDE.md`.

**`shopping` store internals** — see `src/stores/CLAUDE.md`.

**`wishList` store** — one flat collection per family (`wishListItems`) with an `ownerUid` field, deliberately not a per-member subcollection. See `src/stores/CLAUDE.md`.

---

## Firebase data structure

Full schema and collection conventions: `docs/schema.md`.

Key rules that apply everywhere:
- Always read fields with a fallback: `data.field ?? defaultValue` — offline-cached documents may be in an older shape.
- New family-scoped collections must be subcollections of `families/{familyId}/`, not root-level.
- Before any rename, removal, re-type, or restructure: follow the expand–migrate–cut pattern in `docs/schema.md`.

---

## Firestore security rules

Full access table and self-write security model: `docs/security-rules.md`.

Two helper functions drive most rules:
- `isFamilyMember(familyId)` — checks `families/{familyId}/members/{uid}` exists
- `isParent(familyId)` — checks the member's `role` field equals `"parent"`

Whenever application logic changes who can read or write data, update `firestore.rules` in the same change. Deploy to both environments after updating rules.

---

## Testing

Run **both** test suites before every commit. Do not commit if any tests are failing. Always run unit tests first; only proceed to integration tests once they pass.

```bash
npm test                  # unit tests (no external dependencies) — run first
npm run test:coverage     # unit tests + coverage report + threshold enforcement (used by CI)
npm run test:integration  # integration tests (auto-starts/stops emulator) — run after unit tests pass
npm run test:watch        # unit tests in watch mode during development
```

Integration tests load the real `firestore.rules` file into the emulator. They verify that the rules you will deploy are actually enforced — if you change `firestore.rules`, the integration tests will catch any unintended access regressions.

**CI runs with no `.env` — and that makes one class of breakage invisible locally.** `.github/workflows/ci.yml` never writes a `.env`, but `src/firebase/config.js` calls `getAuth()` at module scope, so it throws `auth/invalid-api-key` the moment a test imports it — even transitively, through a store, a view, or the router. Every developer machine has a `.env` from the README setup, so a test that reaches `config.js` passes locally and fails only in CI, and the whole test *file* fails to load rather than an individual assertion (the run reports a failed suite and a reduced test count, not a failed test).

**So: any unit test whose import graph can reach a store, a view, or `src/router/index.js` must mock the config module** — `vi.mock('@/firebase/config.js', () => ({ auth: {}, db: {} }))`. Do not "fix" a local reproduction by creating a `.env`; that hides the failure instead of showing it. To reproduce what CI sees, move your `.env` aside and run `npm run test:coverage`. `guard.test.js` also stubs every route component, which keeps the router's view modules out of the test, but the config mock is what makes it safe to add a route without touching the test (issue seen when `/wish-lists` was added). Deploy workflows do write a `.env` from a secret, so they never hit this.

**Coverage thresholds** are configured in `vitest.config.js` and enforced by CI via `npm run test:coverage`. Thresholds are set to the measured baseline and must only ever be raised, never lowered — if CI goes red after a legitimate refactor, add tests in the same PR rather than dropping the floor. When raising thresholds, do it in the same PR as the tests that justify the increase.

---

## Offline behaviour

Two mechanisms work together to provide full offline support:

1. **Service worker** caches all app shell files on first visit. Configured via the Vite PWA plugin with `registerType: 'prompt'` and `clientsClaim: true`. `useServiceWorkerUpdate()` (called at `App.vue` setup scope) detects a waiting SW via `updatefound`/`statechange` and exposes `bannerVisible`, `applyUpdate()`, and `snooze()`. `App.vue` shows a `v-snackbar` when `bannerVisible` is true; **Update** posts `SKIP_WAITING` and reloads, **Later** hides the banner for 30 minutes. A `visibilitychange` check and hourly `setInterval` keep calling `registration.update()` to poll for new versions.

2. **Firestore IndexedDB persistence** (`persistentLocalCache()` in `src/firebase/config.js`) caches all family data locally. Offline writes are queued and synced automatically when connectivity returns.

When writing Firestore operations, never block the UI waiting for a write to complete. Write optimistically (update Pinia state immediately) and let Firestore sync in the background. Do not show error states for normal offline writes.

Conflict resolution is last-write-wins. For a shopping list this is acceptable — if two people tick the same item while offline, the last sync wins and the item ends up ticked, which is the correct outcome.

---

## Keeping documentation current

Update documentation in the same commit as the change that makes it stale.

| Trigger | What to update |
|---|---|
| File added/removed/moved | `docs/project-structure.md` |
| Firestore data model changed | `docs/schema.md` + **Data model** in `README.md`; follow expand–migrate–cut for breaking changes |
| Security rules changed | `docs/security-rules.md`; deploy to both environments |
| Auth or store lifecycle changed | Relevant section here + subdirectory `CLAUDE.md` |
| Env vars changed | `.env` block in `README.md` steps 3 & 6 |
| npm scripts changed | **Development workflow** here + `README.md` |
| Dependency bumped (including Dependabot PRs) | `overrides` + `_overridesNote` in `package.json`, and the dependency bullets in **Coding conventions** here; see **Reviewing Dependabot PRs** |
| Route added to `src/router/index.js` | Add a view stub in `src/router/__tests__/guard.test.js` (see **Testing**) + `docs/project-structure.md` |

**What goes where:** `README.md` — setup guide only · `CLAUDE.md` (root) — architecture, conventions · `docs/project-structure.md` — annotated file tree · `docs/schema.md` — data model + migration pattern · `docs/security-rules.md` — access table · `src/stores/CLAUDE.md` — store internals · `src/views/CLAUDE.md` — UI principles · `src/firebase/CLAUDE.md` — App Check, emulator · `docs/cloud-screenshots.md` — cloud session screenshot guide

---

## Development workflow

**Git workflow.** All changes to the app must go through pull requests — never commit or push directly to `main`. The `main` branch has GitHub branch protection enabled: direct pushes are blocked and CI must pass before a PR can be merged. Work on a feature branch, open a PR, wait for CI to go green, then merge manually. Never merge a PR without explicit decision to do so. **Merging to `main` automatically deploys to prod** — there is no separate manual deploy step afterward, so merging is itself a production deploy decision.

**Branch naming.** Name branches after the work being done, not after the session. Use kebab-case prefixed with a short type: `feature/`, `fix/`, or `chore/`. Examples: `feature/parent-only-shopping-items`, `fix/pocket-money-utc-rounding`, `chore/update-firestore-indexes`. Never use auto-generated session names like `claude/dreamy-davinci-*`. **Before pushing to GitHub or opening a PR**, always confirm the working branch has an appropriate name — if it doesn't, create a correctly-named branch from the current HEAD and push that instead.

**CI.** GitHub Actions runs on every pull request: unit tests with coverage, then `npm run build` and `npm run build:check` (`scripts/check-build.mjs` — fails if `dist/` is missing the manifest, icons, service worker, `SKIP_WAITING` handler, or the precached app shell), then `npm run test:integration`. The build step exists because nothing else builds a PR before merge — without it, a dependency bump that breaks `vite build` or the PWA output would first surface in the prod deploy that runs on merge. CI must pass before merging.

**Issue linking.** If a PR fully resolves a GitHub issue, include `Closes #NNN` in the PR body — this auto-closes the issue on merge. Only use `Closes` when the PR completely addresses the issue; if unsure, confirm with the user before adding it. For PRs that relate to but don't fully fix an issue, reference it with `Related to #NNN` instead.

**Deploy workflows.** Dev: add `deploy-to-dev` label to any open PR (removed on success; `on-dev` added, and automatically removed if a new commit is pushed to that PR, since dev would then be running stale code). Prod: auto-deploys on every push to `main` (i.e. every merged PR). Both write a `.env` from a repository secret, then run an env preflight check, then `firebase deploy --only hosting,firestore:rules,firestore:indexes`.

**The two workflows differ on tests, and it matters.** `deploy-prod.yml` runs `npm test` and `npm run test:integration` before deploying (and refuses to run off `main`). **`deploy-dev.yml` runs no tests at all** — it builds and deploys. A dev deploy therefore succeeds while CI on the same PR is red, so a green `on-dev` label is not a statement about test health; check the PR's CI separately. (This is the GitHub Actions path only — the local `npm run deploy:dev` script does run `deploy:checks`.) See `.github/workflows/` for full implementation detail.

**Always ask the user before deploying to any environment.** Never run `npm run deploy:*` or `firebase deploy` without explicit confirmation first. **Merging a PR to `main` triggers an automatic prod deploy** — treat "merge this PR" as equivalent to "deploy to prod" and get explicit confirmation before merging.

**Production deployments must only be run from the `main` branch.** Always verify with `git branch --show-current` before deploying to production.

**Working in a git worktree?** The `.env` file is gitignored, so a freshly created worktree will not have it. Copy it from the main checkout:

```bash
cp /path/to/main-checkout/.env .env
```

**Running integration tests in a cloud/remote session (e.g. Claude Code on the web)?** The `firebase` CLI is not pre-installed in cloud containers. Install it globally first:

```bash
npm install -g firebase-tools
npm run test:integration
```

**Taking screenshots in a cloud/remote session.** There is no display server; use Playwright (Puppeteer is **not** installed). Key environment facts:
- Playwright module: `/opt/node22/lib/node_modules/playwright`
- Chromium binary: `/opt/pw-browsers/chromium-1194/chrome-linux/chrome`
- Use `domcontentloaded` (not `networkidle0`) — the Firestore WebSocket keeps the connection open
- Sign in via the emulator REST API to get a real `idToken`, inject via `addInitScript` into `localStorage` before navigating
- Full boilerplate: `docs/cloud-screenshots.md`
- **Do not commit screenshots or Playwright scripts to the repo.** Write screenshots to a local path (e.g. `/tmp/` or an ignored `screenshots/` dir), display them in the chat via the Read tool, then discard. Screenshots are for in-chat review only.

**Deploy guardrails.** Both `deploy:dev` and `deploy:prod` run an env preflight check, then `npm run deploy:checks` (`npm ci && npm test && npm run test:integration`), then deploy `hosting,firestore:rules,firestore:indexes` in one command. Do not bypass these by calling `vite build` + `firebase deploy` directly.

**Before every deploy or merge to `main` — run this backward-compatibility checklist.** If any answer is "yes", follow the expand–migrate–cut pattern in `docs/schema.md` before proceeding.

1. Does this change remove, rename, or re-type any field in an existing Firestore document?
2. Does this change add a field that existing code reads without a `?? defaultValue` fallback?
3. Does this change add a security rule condition that reads a field not present on all existing documents?
4. Does this change restructure a subcollection (move, rename, or merge)?

If all four answers are "no", the change is safe to deploy as-is. Document the check outcome in the PR description.

**Rules changes must reach both environments.** Only use `deploy:rules:dev` / `deploy:rules:prod` when rules changed but no app code did — and run both so the two environments don't diverge.

### Reviewing Dependabot PRs

Dependabot edits `package.json` and `package-lock.json` and nothing else, but several files here describe the dependency tree and go stale silently when it changes. Finding and fixing those is part of the review, and **the fix belongs in the same PR as the bump**: "Keeping documentation current" applies to Dependabot's changes too.

For each Dependabot PR:

1. **Read the lockfile, not just `package.json`.** Check out the PR branch, run `npm ci`, and compare resolved versions with `main` (`npm ls <pkg>`). Transitive packages can appear, disappear, or move a lot further than the headline bump suggests (firebase-admin 14.6.0 dropped `uuid` entirely; firebase 13.5.0 moved `@grpc/grpc-js` from 1.9 to 1.14).
2. **Re-check every override** in `package.json`. For each entry in `_overridesNote`: has its removal condition been met, is the package still installed at all, and has the pinned version itself become vulnerable (`npm audit` on the PR branch)?
3. **Re-check every dependency note** in this file: the overrides bullet, the `npm audit fix --force` / accepted-advisories bullet, and any version facts quoted elsewhere (e.g. "still true in firebase@X").
4. **Check breaking changes against actual usage.** Search the release notes for ❗/"Breaking" and grep `src/` for the affected APIs. Say whether each bumped package is runtime (it reaches the PWA bundle) or dev-only.
5. **Say what CI can't see.** CI runs against the emulator, so App Check, the real Google sign-in and People API, and on-device behaviour are untested. If a bump touches those, recommend a `deploy-to-dev` smoke test before merging.
6. **Answer the backward-compatibility checklist** above, as for any merge to `main`.

If steps 2–3 turn up stale files, push the fix as an extra commit on the Dependabot branch itself. That's the one exception to the branch-naming rule, because the change has to land with the bump. Doing this has consequences:

- **Dependabot stops managing the PR** once someone else has pushed to it: it won't rebase it automatically any more, and `@dependabot recreate` would throw your commit away. So add the commit **last**, after the other Dependabot PRs in the batch have merged and this one is up to date with `main`.
- **Merge Dependabot PRs one at a time, and re-review after each merge.** When `main` moves, Dependabot may rebase the next PR, or close it and open a replacement with *different contents* (#283 was replaced by #284, which also pulled in a vue-router bump nobody had reviewed). Re-run the steps above on whatever is open now before merging, and get a fresh confirmation if the contents changed.
- **Keep lockfile edits minimal.** Running `npm install` with a different npm version from Dependabot's rewrites unrelated metadata (`libc`, `dev`/`devOptional` flags). Check that `git diff --stat package-lock.json` only touches the packages you meant to change; for a single version change, editing that one lockfile entry and checking it with `npm ci` is fine.


---

## Coding conventions

- **Vue 3 Composition API only** — always `<script setup>` syntax, never Options API
- **Component names** — PascalCase files and usage (`ShoppingItem.vue`, `<ShoppingItem />`)
- **Pinia stores** — Composition API style (`defineStore` with `ref` and `computed`)
- **Firestore listeners** — use `onSnapshot` for real-time data; always unsubscribe in `onUnmounted` to prevent memory leaks
- **Family colour system** — every member has a `colour` hex; use it consistently for avatars, badges, and vote indicators everywhere in the UI
- **Aisle ordering** — each item carries a single aisle **name**; aisle *ordering* is per-supermarket (issue #137 Part B) and resolved at render from the selected store's `aisles` (the "All items" view uses a deduplicated union). `sortOrder` (drag position within an aisle) is global. Items whose aisle is absent from the selected store fall to the bottom. `aisleOrder` on items is a denormalised fallback for old clients and no longer drives sorting; the store still falls back to `DEFAULT_AISLES` when no supermarkets/aisles exist. See `src/stores/CLAUDE.md`.
- **Bottom sheets with text inputs** — on Android, dismissing the virtual keyboard leaves `v-bottom-sheet` content (bottom-anchored) below the visible screen edge. Apply `useKeyboardAwareSheet(sheetRef, '--css-var-name')` from `src/composables/useKeyboardAwareSheet.js` to every `v-bottom-sheet` that contains a text input. Add `content-class="your-overlay-class"` to the `v-bottom-sheet` and an **unscoped** CSS rule `.your-overlay-class { margin-bottom: var(--css-var-name, 0px); transition: margin-bottom 0.15s ease; }`. Also add `max-height: 92dvh; overflow-y: auto` to the card inside the sheet. `v-dialog` is **not** affected — it uses centred positioning. See `ShoppingView.vue` for three worked examples and issues #49 / #109.
- **Keeping a focused field visible above the keyboard on a tall sheet** — the root cause is that Android's on-screen keyboard shrinks only the **visual** viewport; the **layout** viewport (`window.innerHeight`, and therefore `vh` *and* `dvh`) stays at full height. Note that `dvh` does **not** account for the keyboard — it accounts for retracting browser UI like the address bar. Anything that measures the layout viewport therefore sees no keyboard at all, and anything that scrolls is scrolling a viewport that never shrank. Fix the split rather than compensating for it: `index.html` sets `interactive-widget=resizes-content` on the viewport meta, which makes the keyboard shrink the layout viewport too. Once that holds, `dvh` means what you'd expect and the layout is purely declarative — `.add-item-overlay` (the **unscoped** `content-class` rule, which targets Vuetify's `.v-overlay__content`) is `height: min(92dvh, calc(100dvh - var(--add-item-sheet-bottom, 0px)))`, `.add-item-card` is `height: 100%; display: flex; flex-direction: column`, `.add-item-card > *` is `flex: 0 0 auto` so fields and buttons keep their natural height, and `.add-item-card > .chip-picker-section` is `flex: 1 1 auto; min-height: 0; overflow-y: auto` so the chip picker is the only thing that gives way as the sheet shrinks. The card itself keeps `overflow-y: auto` as an escape hatch: below roughly 320px of layout viewport (landscape with the keyboard up, split-screen) the picker is already at 0 and the fixed-height fields and button row still overflow — with `overflow: hidden` they were clipped and the Add button became unreachable (measured at 250px: a real wheel gesture moved `scrollTop` 0px). No JS measures anything. **The dvh height must sit on the overlay wrapper, not the card** — `.v-overlay__content` is a flex container whose own height is content-driven, so a `dvh` height on the card alone is silently ignored and the sheet stays content-sized (measured: 540px instead of 776px on an 844px viewport). **The `min()`/`calc()` around the `dvh` is not decoration** — on engines that ignore `interactive-widget` (WebKit, and Chromium before 108, which some Fire tablets still ship as Silk) `dvh` stays at full height while `useKeyboardAwareSheet` keeps reporting the real keyboard height, and a bare `height: 92dvh` would *stack* with that `margin-bottom` and drive the sheet off the top of the screen (measured: overlay top at −268px on an 844px viewport with a 336px keyboard — #162's original symptom, and worse than the content-sized card it replaced). Subtracting the same variable inside the height makes them compose instead. Where the meta tag is honoured the variable is `0px` and it resolves to plain `92dvh`. **Do not remove the `interactive-widget` meta tag** — the sheet's sizing depends on it, and without it the sheet extends underneath the keyboard again with no other visible symptom. `useKeyboardAwareSheet` is retained for the #49/#109 bottom-anchoring fix and self-neutralises under `resizes-content` (both viewport heights converge, so it emits `0px`).
  - **You cannot validate this locally — verify on a physical Android device.** Faking a keyboard by resizing the window (jsdom, Playwright, Chrome DevTools device mode, `Emulation.setDeviceMetricsOverride`) shrinks *both* viewports together, which removes the exact discrepancy being tested and makes broken code pass. Measured directly: a page with the meta tag and one without produce byte-identical `innerHeight`/`visualViewport.height`/`100dvh` readings under a simulated resize. There is also no way to drive `env(keyboard-inset-height)`. Treat any green local "keyboard test" as meaningless. The tests in `ShoppingView.test.js` under *keyboard-aware sheet sizing* deliberately guard only the wiring (meta tag present, `dvh` sizing, flex chain, no JS measurement), each of which is silently removable, and say so in a comment.
  - **Superseded approaches** (kept because the failure modes are non-obvious and easy to retry). Four reactive approaches were tried for issue #162 (Item name scrolled out of view on the Add item sheet when a family has many aisles/supermarkets) and none held up on a real Android device: `Element.scrollIntoView()` on the focused field (judges visibility against `window.innerHeight`, which doesn't shrink for the keyboard — only `window.visualViewport` does); a manual `visualViewport`-based `scrollTop` correction (same root problem, still didn't work on-device); a fixed-header/separately-scrolling-middle/fixed-footer split (with no scrollable ancestor near the field, the browser escalated to scrolling the *outer page*, making it worse); and sticky header/footer within one scroll region (still didn't fix it on-device). All four shared the same root cause described above. A fifth approach then avoided the keyboard entirely by bounding the sheet's height so it could never reach the keyboard: the Aisle and Available in pickers were capped in one shared scrolling region at a hand-measured 236px budget (`CHIP_PICKER_MAX_HEIGHT`), reduced at runtime by the Re-add row's live `offsetHeight` and floored at 58px. That worked, but it kept the sheet permanently small on every device regardless of available space, and the hand-measured constants had to be re-measured whenever Vuetify's chip size or the spacing scale changed. It was removed once `interactive-widget` made the viewport itself keyboard-aware.
- **Offline writes** — update Pinia state immediately, fire Firestore write in background, do not await in a way that blocks the UI
- **Defensive Firestore reads** — always read document fields with a fallback (`data.field ?? defaultValue`). Devices with offline-cached documents may have an older schema shape; never assume a field is present even if it is "required" in the data model.
- **Tests** — unit tests live alongside the code in `__tests__/` directories. Run `npm test` then `npm run test:integration` before every commit. Do not commit if any tests are failing.
- **npm install vs npm ci** — Use `npm ci` to install dependencies before running tests, building, or any task where installing is a prerequisite rather than the goal. Only use `npm install` (or `npm install <pkg>`) when the explicit task is to add or update a dependency; commit the resulting `package-lock.json` change in that same PR.
- **`package.json` `overrides`** — pin vulnerable *transitive* dependencies that Dependabot / `npm audit fix` can't reach through the parent's semver range. The adjacent `_overridesNote` field is the source of truth: it lists each override, the advisory it fixes, the dependency chain, and when it can be removed — keep it updated in the same change as any override edit, and verify removals with `npm ls <pkg>`. Pin a range (`^x.y.z`), not an exact version: an exact pin outlives its advisory and then blocks the next fix (the old `protobufjs: 7.6.5` pin did exactly that — GHSA-vr58-973w-rrxh). Current overrides: none.
- **`npm audit fix --force`** — never run it. Its suggested "fixes" are major-version *downgrades* (it has proposed `firebase` 9.x and `vite-plugin-pwa` 1.x). Plain `npm audit fix` isn't safe to run blind either: on npm 11 (which CI's Node 24 uses) it has *downgraded* `google-gax` 5.0.8 → 5.0.4 and `gcp-metadata` 8.1.4 → 8.1.2, and reshuffled 36 unrelated packages. Prefer a normal Dependabot bump, a targeted `npx npm@11 update <pkg>` (check that the lockfile diff is limited to that package), or a ranged override.
- **Accepted advisories** are ones deliberately left unfixed. Re-check them on each Dependabot run, and record any new one here with its IDs, why it's safe, and when to re-check it. (The former `@grpc/grpc-js` entry was resolved by `firebase` 13.5.0, whose `@firebase/firestore` 4.21.0 requires `~1.14.7`.) Current entries:
  - **`glob` / `minimatch`** (GHSA-3g3m-2fjr-6pw4, GHSA-c6wh-w8c3-cv3g, GHSA-qxr8-q827-836c, GHSA-c859-jr93-m5j4, GHSA-g3hv-75wg-m249; moderate). Pulled in by `vite-plugin-pwa` → `workbox-build`, and `@vue/test-utils` → `js-beautify`/`editorconfig`. Build and test tooling only, never given untrusted patterns, not in the PWA bundle. The only fix `npm audit` offers is a downgrade (`vite-plugin-pwa` 1.1.0, `@vue/test-utils` 2.4.0). Re-check when `workbox-build` or `js-beautify` release.
  - **`gaxios` / `gcp-metadata` / `google-gax` / `rimraf`** (no advisories of their own; `npm audit` lists them because `rimraf` depends on the vulnerable `glob`). Pulled in by `firebase-admin` (a dev dependency, used only by integration tests). The available "fix" is the downgrade described above. Re-check when bumping `firebase-admin`.
  - `npm audit` therefore still reports about 11 moderate findings. That is expected; a *new* package name in that list is not.

