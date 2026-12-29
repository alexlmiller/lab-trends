# Lab Trends

## Set up and run

With Node 24 in a fresh checkout, run `npm ci`. Set `DEMO_MODE=read-only` in a new ignored `.dev.vars`. Use an empty local database. Run `npm run db:migrate:local`, `npm run db:seed:local` and `npm run dev`. On the printed localhost URL, select Morgan and open `/history?m=mk_crp`. Verify the 38.2 mg/L spike. Stop with Ctrl+C.

No Cloudflare account or real records needed. Leave billed Workers AI off. For writable tests use [local development setup](CONTRIBUTING.md#run-it-locally).

## Access and privacy

- Keep code, config, docs, tests and commits account-neutral. Only README’s public demo link is exempt. Use [Worker settings](src/worker/lib.ts) or secrets, never Wrangler `vars` or example env files that trigger deploy prompts.
- Fail closed through [accessIdentity](src/worker/auth.ts) for `/api` and `/mcp` except public `/api/health`. Keep GET read-only and `sameOriginWrites` on other methods. Only `DEMO_MODE=read-only` may bypass deployed Access, GET only. Reject the entire demo database if any subject ID lacks the `demo` prefix. Extend [auth tests](test/auth.test.ts). Sync [setup](src/client/components/SetupScreen.tsx) with [sign-in](docs/deploying.md#turn-on-sign-in).
- Access owns OAuth and 401 challenges. [MCP](src/worker/mcp/tools.ts) reads through shared loaders and writes via `apiClient`. Keep record text explicitly untrusted in server instructions, mark mutations `destructiveHint: true` and exclude access management.
- Never commit or log health data or tool output. Use `logMessage` for errors. Keep client resources local and [CSP](public/_headers) intact. Ask before dependency changes.

## Records

Read the [product requirements](docs/PRD.md) and [design](docs/DESIGN.md) before product changes.

- Extractors propose `extraction_candidates.document`. Only [commit](src/worker/commit.ts) writes accepted panels and results in one D1 batch. Derive views client-side from the subject dataset, without cached tables.
- Preserve `raw_value`, `raw_units` and `reference_text`. Use [deriveResultFields](src/shared/semantics.ts). Reported flags win. Never infer from catalog ranges or convert units. Compare notation only for mixed-unit warnings. Use `dayNumber()` for calendar dates.
- Show range status only for outliers. Treat correlations as leads. Pair every r with n, 95% interval and change-on-change correlation.
- Add a [parser case](test/parsers.test.ts) first. Require full matches or retain text, warn and derive nothing. Use `resultStatus` everywhere. If saved derivations or normalized aliases change, bump [DATA_VERSION](src/worker/upgrade.ts) with bounded, idempotent steps.
- Hard-delete unreferenced [R2 files](src/worker/storage.ts) before rows. Keep files referenced by draws or open imports. Test hot [query plans](test/queries.test.ts) for indexed reads without sorts. Index child references and only other necessary columns.

## Delivery

Respect [free limits](docs/deploying.md#what-the-free-plans-allow). Use a Workers Free model, native buffer APIs and `READ_BUDGET` for the queue deadline. Avoid Wrangler `limits`. Keep [npm run deploy](scripts/deploy.mjs) universal. Additive migrations precede code except on first deploy.

Use `useParam`/`useListParam` with history for shareable state. Compose [UI primitives](src/client/components/ui.tsx), Tailwind and [SelectField/SearchField](src/client/components/SelectField.tsx) with search above five options. Avoid page CSS. Keep editable text at least 16px on touch and preserve pinch zoom.

Run `npm run check` and `npm run check:neutral` plus [UI checks](CONTRIBUTING.md#before-you-open-a-pull-request). Omit `DEV_AUTH_EMAIL` to check setup. Keep README to overview, screenshots, quick deploy, updates and privacy. Update [owning docs](docs/) with behavior. Use only [fictional data](scripts/demo-data.mjs) for screenshots.
