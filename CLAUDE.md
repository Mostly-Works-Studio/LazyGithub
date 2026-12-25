# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**LazyGitHub** — a Chrome MV3 extension that injects one-click action buttons into GitHub PR pages. Buttons in the PR header and comment threads trigger workflows, post comments, create deployments, and fire repository dispatch events without leaving the page.

- Repo: `https://github.com/Mostly-Works-Studio/LazyGithub`
- Live on Chrome Web Store: `https://chromewebstore.google.com/detail/bkcfpabfdbkiillkanaeabaplcodppol`

## Development Setup

There is no build step, no bundler, and no unit test suite. The extension is plain JavaScript.

The one automated check is the **GitHub UI compatibility canary** (`.github/workflows/github-ui-check.yml`, script in `.github/ui-check/check-github-ui.mjs`). Every 6 hours, and on any change to `content.js`, it loads real PR pages in headless Chrome and asserts that every GitHub selector `content.js` depends on still resolves. Failures open an issue labelled `github-ui-break`. The `CONTRACT` array in the script is cross-checked against `content.js`: if you add, remove, or rename a `querySelector` for GitHub markup in `content.js`, update `CONTRACT` in the same commit or the job fails with a drift error. Run it locally with `cd .github/ui-check && npm ci && npx puppeteer browsers install chrome && node check-github-ui.mjs`.

To load for development:
1. Open `chrome://extensions` in Chrome
2. Enable **Developer mode**
3. Click **Load unpacked** and select this directory

After editing any file, click the refresh icon on the extension card in `chrome://extensions`. For `content.js` and `config-defaults.js` changes, also reload the GitHub tab.

## Architecture

LazyGitHub is a Chrome MV3 extension with three JavaScript execution contexts, each with different APIs:

**`background.js`** — Service worker. The only context that makes GitHub API calls. Handles all four action types (`comment`, `workflow`, `repositoryDispatch`, `deployment`). Receives messages from the content script via `chrome.runtime.onMessage`. Uses `importScripts('config-defaults.js')` to load the default config.

**`content.js`** — Injected into every `github.com` page. Detects PR pages via URL pattern and `MutationObserver` (GitHub is an SPA). The observer watches `document.documentElement`, not `body`, because GitHub's Turbo navigation swaps the `<body>` element wholesale (e.g. PR page → Actions tab); `scan()` also runs on `turbo:load` / `turbo:render` / `popstate` and re-attaches the injected `<style>` and the `wd-token-missing` body class if the swap dropped them. Resolves the layered config client-side (`resolveConfig`), injects buttons into the DOM, handles the `{input:"Label"}` prompt modal via `resolveActionForDispatch`, and sends `{type: 'action'}` messages to the background worker. Loaded alongside `config-defaults.js` per `manifest.json`.

**`options.js` / `onboarding.js`** — Settings and first-run pages. `options.js` is the bulk of the UI: tabbed editor (Global / Groups / Repos), card builders for each action type, stack management, drag-to-reorder, JSON import/export, save/discard/reset. `onboarding.js` handles the first-run token setup with inline GitHub API validation.

**`config-defaults.js`** — Single source of truth for `DEFAULT_CONFIG`. Loaded in all three contexts. In the background service worker via `importScripts`; in content scripts and options page via the HTML `<script>` tag or manifest injection.

## Key Data Flows

**Config layering** (resolved in `content.js:resolveConfig`):
```
Global config → first matching Group (regex or exact) → per-Repo override
```
`prActions` and `commentActions` arrays default to `replace` mode; set `prActionsMode: "extend"` or `commentActionsMode: "extend"` to append instead. `actionsMode: "extend"` applies to both arrays at once.

**Internally**, the config stores all actions in a single `actions` array with a `trigger` field (`'prHeader'` or `'comment'`). The UI and README split these into `prActions` / `commentActions` for clarity, but `deepMergeConfig` in `content.js` translates between the two representations.

**Pre-dispatch resolution** (`content.js:resolveActionForDispatch`):
Before a message is sent to background, `content.js`:
1. Scans action fields for `{input:"Label"}` placeholders
2. For workflow actions with a static file path, fetches the workflow's YAML input schema via `getWorkflowInputs` message and auto-fills defaults; required inputs get added to the modal
3. Shows the input modal if anything needs collecting
4. Substitutes all `{input:...}` values into the action before dispatch

**Token extraction** (`background.js:extractRows`, `resolveTokenValue`):
- `commentBody` tokens scan the comment line-by-line. A line becomes a row when **any** token's regex matches it directly. Tokens that don't match on a given line walk their `fallbacks` list, in order, via `resolveTokenValue`: `{type:'value', value}` (a literal — empty string doesn't count as resolved), `{type:'pattern', regex}` (retried against the same line), or `{type:'input', label}` (prompts the user — see below). The first rule that resolves wins; if none do, the row is skipped.
- All other source types (`prTitle`, `prBranch`, etc.) are scalar — resolved once and shared across rows, using the same fallback walk against the raw source value.
- `token.default` (legacy string field) is still read at runtime as `fallbacks: [{type:'value', value: default}]` via `normalizeFallbacks` — options UI always saves the new `fallbacks` array once a token card is touched.
- `input` fallbacks are terminal for that token in a given pass: if reached with no answer yet, extraction keeps scanning everything else (to collect every pending prompt in one batch) and `handleAction` returns `{needsInput: true, prompts}` *before* dispatching anything — no rows are trusted until every prompt is answered. `content.js`'s `dispatchActionMessage` shows one modal (title = the fallback's `label`, context = the matched line/source) and resends the same message with `resolvedInputs: {"<lineIndex|scalar>:<tokenName>": value}` attached; background reruns extraction with those answers filled in and dispatches. No speculative/preview fetch — background always does its real fetch first, and this round-trip only happens when that fetch genuinely needs input.
- `onMultiple: "first"` slices rows to one; `"all"` dispatches for every matched row (with a 1-second delay between dispatches).
- If a regex has a capture group, group 1 is the value; otherwise the full match is used.
- `token.skip` — if the extracted value is in this array, the entire row is discarded.
- `token.replace` — one or more `{ pattern, flags?, with }` objects applied via `applyReplaceSteps` after the regex extracts a value. Each step runs `String.replace(new RegExp(pattern, flags ?? 'g'), with)` in sequence. A single step can be an object; multiple steps must be an array.
- Deduplication is keyed on the full set of extracted `commentBody` token values — rows with identical values are dropped.

**Template resolution** — `{placeholder}` substitution happens in `background.js` at dispatch time. `{input:"Label"}` prompts are collected and shown in a modal by `content.js` *before* the message is sent to background.

**Conditional values** — any primary string field (`comment`, `file`, `eventType`, `environment`, workflow inputs, payload values) can be an array of `{if?, value}` rules instead of a plain string. The first rule where `if` evaluates to true is used. `if` syntax: `"tokenName:contains:VALUE"` or `"tokenName:notContains:VALUE"`. Unknown operators fail-open (treated as true). Resolved via `resolveConditional` in `background.js`.

## Config Schema

Key fields in `DEFAULT_CONFIG` (`config-defaults.js`):

```js
{
  repoFilter: { mode: 'exclude', patterns: [] },
  tokenPresets: [],       // global-only reusable extraction templates
  stacks: [],             // global stack definitions: [{ id, label, color }]
  showPrInfoBox:            true,   // floating PR info card in bottom-right corner
  prInfoBoxShowRepo:        true,   // show repo name row
  prInfoBoxShowAuthor:      true,   // show PR author row
  prInfoBoxShowHead:        true,   // show head branch row
  prInfoBoxShowBase:        true,   // show base branch row (with refresh button)
  showRetryButtons:         true,   // retry icon on failed checks (PR merge box) and failed runs (Actions list)
  retryMode:                'failed', // 'failed' re-runs only failed jobs | 'all' re-runs the whole workflow run
  prDropdownThreshold: 3,
  commentDropdownThreshold: 4,
  actions: [              // all actions in one array; trigger field distinguishes PR vs comment
    {
      trigger: 'prHeader' | 'comment',
      label: '',
      color: '',
      stacks: [],         // array of stack IDs this action belongs to
      filter: { hideOnStates: [], authors: [] },
      tokens: [           // extracted variable definitions
        {
          name: '',       // placeholder name used in templates
          source: 'commentBody' | 'commentAuthor' | 'prTitle' | 'prBranch' | 'prNumber' | 'prAuthor' | 'repo',
          regex: '',      // capture group 1 is the value; full match if no groups
          fallbacks: [    // ordered list, tried in turn when regex misses (legacy `default: ''` string still read as [{type:'value', value: default}])
            { type: 'value',   value: '' },    // literal fallback; empty string doesn't count as resolved
            { type: 'pattern', regex: '' },    // alternate regex retried against the same source text
            { type: 'input',   label: '' },    // prompts the user inline (see Pre-dispatch resolution / needsInput)
          ],
          skip: [],       // discard row if extracted value is in this list
          replace: { pattern: '', flags: 'g', with: '' }, // or array of these; applied after extraction
        }
      ],
      onMultiple: 'all' | 'first',
      action: { type: 'comment' | 'workflow' | 'repositoryDispatch' | 'deployment', ... },
      feedback: { pending, success: { label, toast, redirect }, failure: { label, toast } },
      target: { repo, ref, prNumber },  // optional cross-repo targeting; all fields are templates
    }
  ],
  groups: [],   // [{ name, repos: [], config: { prActions, commentActions, ... } }]
  repos: {},    // { 'owner/repo': { prActions, commentActions, ... } }
}
```

**Important field names** (use exactly these — not old aliases):
- `filter.hideOnStates` — not `hiddenOnStates`
- `filter.authors` — not `authorFilter`
- `{input:"Label"}` — user prompt placeholder syntax, not `{ask:"Label"}`
- `token.fallbacks` — not `token.default` (legacy string still read as a backward-compat synonym, see Token extraction)

## Retry Buttons

`content.js:injectRetryButtons` (called from `scan()`) adds a retry icon button on two surfaces when `CONFIG.showRetryButtons` is on and a token is configured:

| Page | Anchor it keys on | Placement | Lookup message | Retry message (`retryMode` failed / all) |
|---|---|---|---|---|
| PR conversation page (merge box rows) | row headings `[class*="titleHeader__"]`. A heading whose name links to the job is matched by the id in that link; a heading with plain text is matched to API checks by displayed name `"<workflow> / <job> (<event>)"` (`matchCheckByDisplayName`; the API lookup attaches `workflowName` + `event` per run) | inside the row heading, after the link / text (`.wd-retry-inline`) | `getFailedChecks` (PR head SHA → `/commits/{sha}/check-runs`) | `rerunJob` / `rerunRun` |
| PR page, any other link carrying a check-run id (`?check_run_id=N`, `/actions/runs/R/job/N`, legacy `/runs/N`) | matched by id | right after the last link for that check | same data | same |
| PR merge box header ("retry all") | `section[aria-label="Checks"]` → `button[aria-label="Collapse checks" or "Expand checks"]` | before the chevron that follows the toggle (`z-index` above GitHub's overlay button) | same `getFailedChecks` data | `rerunRuns` with every distinct `runId` |
| `/actions`, `/actions/workflows/<file>` | `a[href*="/actions/runs/"]` run links | last child of the link (`.wd-retry-inline`), hugging the end of the title. Legacy list only: the title span gets `width:auto !important` and `min-width: min(<text width>px, calc(100% - 72px))` so short titles stay natural and long ones still truncate without growing the table cell; the button cancels the link's click | `getRunStatuses` (one list call + capped per-run fallback) | `rerunFailedJobs` / `rerunRun` |

Deliberately **not** covered: run detail pages and the PR `/checks` tab, where GitHub ships its own Re-run controls.

Design rules:
- **The DOM only supplies ids or names; the API decides what is failed.** Never read status icons. Merge box rows are matched by the job link in their heading when there is one and by text otherwise; the fetch is triggered whenever `section[aria-label="Checks"]`, a row, or a check link is present. For GitHub Actions, a check-run id *is* the job id (`RETRYABLE_CONCLUSIONS` in `background.js` = failure / timed_out / cancelled; only `app.slug === 'github-actions'` checks qualify).
- **One cached lookup per page** (`retryState`, `RETRY_CACHE_TTL` = 30 s). The run-list key is per repo, so `injectRunListRetryButtons` forces a refetch when any run on screen is missing from the cached statuses (SPA navigation between "All workflows" and a per-workflow list, live-inserted runs). `withRetryData` allows one request in flight; because GitHub navigates without reloading, the response may land on a different page than the one that asked, so the callback always ends with another `injectRetryButtons()` pass for whatever page is current (otherwise the Actions list stays empty after PR → Actions navigation until a reload). `retryNeedsWork` decides whether a scan needs to (re)process anchors: different page key, stale cache, or anchors without the current `data-wd-retry-stamp`. A successful retry does **not** reset the cache: the page reloads once the re-run registers, and an early refetch would remove the tick from under the user.
- Buttons are icon-only everywhere (the merge-box header one adds `.wd-retry-all` for a bordered look and a z-index above GitHub's overlay; id `pr-all`): `button.wd-retry-btn[data-wd-retry-id="job-<id>|run-<id>|pr-all"]` holding an inline octicon (`RETRY_ICONS`), unique per id on the page (`findRetryBtn` / `placeRetryBtn` are global by id). States: `.wd-loading` (icon spins), `.wd-success` (green tick), `.wd-failure` (red x, reverts after 3 s). The tooltip carries the label.
- **Reload after success is API-gated.** GitHub's live status lags its API, so `reloadWhenRetryRegistered` polls every `RETRY_POLL_INTERVAL` via the surface's `isRegistered` poller (`prChecksRegistered`: the old failed check-run ids are gone from latest check runs; `runRegistered`: run status is no longer `completed`) and reloads on the first positive answer, or after `RETRY_POLL_TIMEOUT` regardless.
- `teardownInjectedButtons` removes `.wd-retry-btn` and clears `data-wd-retry-stamp`.
- The merge-box section selectors are signed-in-only; the canary lists them with `pages: []` so the drift check tracks them even though it can't evaluate them anonymously. That is a blind spot: when GitHub renamed its CSS-module classes from `StatusCheckRow-module__titleHeader__<hash>` to `titleHeader__<hash>` the canary stayed green. Match those classes by their shortest stable part (`[class*="titleHeader__"]`), never by the `<Component>-module__` prefix.
- `init` resolves `CONFIG` with `parseRepoFromUrl()` so repo/group overrides apply on Actions pages too, not just PRs.

## Stacks

Stacks group actions under a shared dropdown button. Defined globally in `config.stacks` as `[{ id, label, color }]`. Each action holds an array of stack IDs it belongs to (`action.stacks`). The options page fires a `stack-card-sync` CustomEvent on `document` whenever a stack's name or colour changes, so chips in action cards update in real time.

## Options Page UI Patterns

- **`makeActionCard`** — builds one collapsible action card. Contains: trigger selector, label/colour, Variables section (`makeTokenCard`), action form (`buildActionFormEl`), target override, and Additional Settings collapsible (`buildFeedbackSection`) which includes stacks, loading/success/failure labels, and redirect.
- **`makeOverrideSection`** — builds a group/repo override row (checkbox toggle, inherited badge, +Add Action button, Replace/Extend mode pill).
- **`buildActionFormEl`** — builds the action-type-specific sub-form (comment body, workflow file+inputs, event type+payload, environment+payload). The sub-form sits flush below the Action type selector with no indent.
- **`makeStackChips`** — renders the stack assignment chips inside an action card. Uses a popup menu to add stacks and fires/listens to `stack-card-sync` for live label/colour sync.
- **`makeConditionalRules`** — builds the if/value conditional routing UI used in comment, file, eventType, and environment fields.
- **Tag lists** use `.tag-inline-row` (flex-wrap row) rather than a vertical column for compact display.

## GitHub Markup Notes

GitHub ships several generations of PR markup at once (feature flags, signed-in vs. anonymous), so every lookup must tolerate all of them:

- **PR header.** Buttons go into `[data-component="PH_Actions"]`. GitHub gives that container `d-none` when it has no native buttons to show (e.g. anonymous visitors), so the injected stylesheet forces it visible while it holds a `[data-wd-build]` child. In the updated header the native buttons are icon-only; `nativeButtonStyle` snapshots a native button's size but never its horizontal padding. The updated header renders no separate sticky copy, so there the buttons live only in the action container; in the older one the sticky copy is the `[class*="stickyHeader"]` element that contains a `[data-component="TitleArea"]` — other elements share that class name (the diff viewer's sticky bar) and are ignored.
- **Comments.** The classic timeline puts `id="issuecomment-<id>"` on the whole comment; the React timeline puts it on the comment *header* only, where the first `[data-hovercard-type="user"]` link is the avatar (no text) and the name link may read `Display Name (login)`. `getCommentAuthor` therefore reads the login from `data-hovercard-url` / `href`, not from link text. Only header timestamps get buttons; permalinks inside a `.markdown-body` are skipped.
- **Re-renders.** React can drop injected nodes while keeping the element that carries our "already processed" flag. Guards therefore check for the injected node itself (`[data-wd-build]` child, `.wd-btn` sibling), not only the flag. `data-wd-attached` is `'1'` (buttons attached) or `'0'` (processed, nothing to show).

## DOM Injection Conventions

Injected elements in `content.js` use a `wd-` CSS class prefix:
- `.wd-btn` — base class for all action buttons (comment action buttons)
- `.wd-build-btn` — PR header action buttons (always visible, inline in the PR header)
- `.wd-visible`, `.wd-loading`, `.wd-success`, `.wd-failure` — state classes applied to buttons
- `.wd-retry-btn` — retry icon buttons next to failed checks / runs (see Retry Buttons); anchors they were resolved against carry `data-wd-retry-stamp`

**PR Info Box** (`#wd-info-box`) — a fixed floating card in the bottom-right corner injected by `injectInfoBox()`. It slides in with a spring animation on first render and collapses off-screen to show only the 16px side-tab when dismissed. Collapsed state persists in `localStorage` under `wd-info-box-collapsed`. The card shows up to 4 rows (repo, author, head branch, base branch) controlled by the `prInfoBoxShow*` config flags. The base branch row includes a refresh button that calls `refreshPrBase` to re-PATCH the PR base and resolve stale diffs. Extension assets (e.g. `icon16.png`) used inside content scripts must be listed in `web_accessible_resources` in `manifest.json`.

## Storage

Config and token are stored in `chrome.storage.sync` under keys `githubToken` and `extensionConfig`. Changes hot-reload without a page refresh via a `chrome.storage.onChanged` listener in `content.js`.

## Message Protocol

All messages are sent from content script → background via `chrome.runtime.sendMessage`.

**`action`** — dispatch a configured action:
```js
// content → background
{ type: 'action', trigger: 'prHeader'|'comment', repo, prNumber, tokens, action, onMultiple, resolvedInputs?, ... }
// background → content (response)
{ success: true|false, count?, commentUrl?, error? }
// — or, if an `input` fallback needs an answer before anything can dispatch —
{ needsInput: true, prompts: [{ id, label, context }] }
```
`content.js`'s `dispatchActionMessage` (not a raw `sendMessage`) handles the `needsInput` round-trip transparently: it shows a modal built from `prompts`, then resends the same message with `resolvedInputs: {[id]: value}` merged in. `id` is `"<lineIndex|scalar>:<tokenName>"`.

**`getWorkflowInputs`** — fetch and parse workflow YAML input schema:
```js
// content → background
{ type: 'getWorkflowInputs', repo, workflowFile }
// background → content (response)
{ success: true|false, inputs: [{ name, description, required, default, type }] }
```

**`openOptions`** — navigate to the options page (no response):
```js
{ type: 'openOptions', reason: 'no-token' | string }
```

**`getPrBranch`** — fetch PR metadata for the info box:
```js
// content → background
{ type: 'getPrBranch', repo, prNumber }
// background → content (response)
{ repo, repoUrl, headRef, headUrl, baseRef, baseUrl, author, authorUrl } | null
```

**Retry lookups and commands** (all `{ success, ... } | { success: false, error }`; handled by `RETRY_HANDLERS` in `background.js`):
```js
{ type: 'getFailedChecks', repo, prNumber }   // → { success, headSha, checks: [{ jobId, runId, name, conclusion }] }
{ type: 'getRunStatuses',  repo, runIds }     // → { success, statuses: { [runId]: { status, conclusion } } }
{ type: 'rerunJob',        repo, jobId }      // POST /actions/jobs/{jobId}/rerun
{ type: 'rerunFailedJobs', repo, runId }      // POST /actions/runs/{runId}/rerun-failed-jobs
{ type: 'rerunRun',        repo, runId }      // POST /actions/runs/{runId}/rerun
{ type: 'rerunRuns',       repo, runIds, mode } // one POST per run: mode 'failed' → rerun-failed-jobs, 'all' → rerun; → { success, count, errors }
```

**`refreshPrBase`** — re-PATCH the PR base to force diff recalculation against the latest HEAD:
```js
// content → background
{ type: 'refreshPrBase', repo, prNumber }
// background → content (response)
{ success: true } | { success: false, error: string }
```

The background listener must `return true` from `onMessage` for async responses (`action`, `getWorkflowInputs`, `getPrBranch`, `refreshPrBase`, and every `RETRY_HANDLERS` type).
