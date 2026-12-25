# paperclip-adapters — shared agent instructions

Context marker: `paperclip-adapters:AGENTS.md`

Monorepo for external adapters that plug into [paperclipai/paperclip](https://github.com/paperclipai/paperclip) via its external-adapter system (`POST /api/adapters/install`). Each `packages/*` directory ships as its own npm package under `@superbiche/*`:

- `packages/cline-local` — `@superbiche/cline-paperclip-adapter`
- `packages/copilot-local` — `@superbiche/copilot-paperclip-adapter`
- `packages/qwen-local` — `@superbiche/qwen-paperclip-adapter`

For the project overview, install instructions, and full release flow, read [`README.md`](./README.md). This file is for directives that apply when working in the repo.

## Commands

- `pnpm install` — bootstrap workspace (`pnpm@10.16.1`, Node `>=20.0.0`).
- `pnpm -r build` (or `pnpm build`) — compile every package via `tsc`.
- `pnpm -r typecheck` (or `pnpm typecheck`) — type-only check across packages.
- `pnpm -r test` (or `pnpm test`) — run Vitest in every package.
- `pnpm check:packages` — run `scripts/check-packages.mjs` to check `README.md` table and `paperclip.adapterUiParser` drift (gated in `.github/workflows/check-packages.yml` and `.github/workflows/release.yml`).
- `pnpm exec changeset` — record a release intent. Required before merging any change that affects a published package.

## Conventions

- TypeScript ESM (`package.json#type: "module"`).
- Each adapter package depends on `@paperclipai/adapter-utils` for the runtime contract — that package's exported types are the source of truth.
- A new adapter is a new directory under `packages/`. Mirror an existing adapter (`cline-local`, `copilot-local`, or `qwen-local`) for layout: `package.json`, `tsconfig.json`, `vitest.config.ts`, `src/`, `tests/`, own `README.md`.
- `package.json#paperclip.adapterUiParser` declares the UI-parser ABI version the adapter targets (`"1.0.0"`), and every public package must appear in the root `README.md` Packages table.
- Build artifacts live in each package's `dist/` (gitignored). Don't commit them.

## Releases

Versioning + npm publish are automated via [changesets](https://github.com/changesets/changesets) and a [trusted-publisher](https://docs.npmjs.com/trusted-publishers) OIDC flow on push to `main` (`.github/workflows/release.yml` pins Node 24 for npm 11.5.1+ OIDC support). Full process and new-package bootstrap checklist live in [`docs/RELEASING.md`](./docs/RELEASING.md) and [`README.md` §Release process](./README.md#release-process). Never run `npm publish` manually for routine releases (only for the initial `0.0.1` stub bootstrap of a brand-new package per `docs/RELEASING.md`); never commit a long-lived `NPM_TOKEN`.

## Authoring gaps in upstream paperclip

Contract gaps discovered while building adapters are tracked in [`docs/authoring-gaps.md`](./docs/authoring-gaps.md), grouped **Active** (branch on `superbiche/paperclip` awaiting upstream review) vs **Deferred** (catalogued, no branch). When a fix merges upstream, move the entry to the **Landed upstream** section with the merged PR link.

## Contributing fixes back to paperclipai/paperclip

Before opening a PR against [`paperclipai/paperclip`](https://github.com/paperclipai/paperclip), read its `.github/PULL_REQUEST_TEMPLATE.md` (or `CONTRIBUTING.md` if no template file) and apply every required section in full — Thinking Path, What Changed, Verification, Risks, Checklist, or whatever the template expects. No ad-hoc structures, no section omissions.

## Inbox

Unprocessed captures live in [`inbox/`](./inbox/README.md); never link an inbox item from durable docs, code, or READMEs.
