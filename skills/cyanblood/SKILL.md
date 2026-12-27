---
name: cyanblood
description: Build, change, upgrade or port a backend with cyanblood (formerly vein), the generator for Blood apps. Use when a repo has vein.lock, vein.commit or a model.blood with @derive(Table), when cyanblood or vein is mentioned, or when a new Blood REST API is wanted.
---

# cyanblood

The app holds what the business says in `.blood` files; cyanblood generates the rest into `gen/`. The checkout is `~/www/cyanblood` (elsewhere: two levels above this file, after its link). The command is `cyanblood`, or `~/www/cyanblood/bin/cyanblood` when it is not on the PATH.

## Start here

| Task | Read, then do |
|---|---|
| New app | `cyanblood new <dir>`, then the new `<dir>/AGENTS.md` |
| Change an app | the app's `AGENTS.md`, then its `llms/api.md`, `modules.md` or `idioms.md` as the task needs |
| Upgrade an app | "Upgrade an app" in the checkout's `CHANGELOG.md` |
| Port a backend | `template/AGENTS.md` and `template/llms/idioms.md` in the checkout; `@Table(existing: ...)` keeps the tables it has |

The language itself is in the app's `llms/blood/`: read it instead of guessing syntax.

## Done

`cyanblood check` passes in the app. It typechecks, runs every scenario against the real API on a throwaway PostgreSQL and starts the server. A change to behaviour comes with a scenario that fails without it.

## Before you write

- **A ready part may exist.** Login, teams, API keys, webhooks, e-mail, audit, safe retries: `llms/modules.md`, one `//@use` line.
- **Decide who sees each table.** `owner: true` is per user. Under `//@use` it is refused, and every account reads and changes the rows of `model.blood` tables: rows of one account go in your own SQL with a row level security policy. There `Caller.id()` is 0; the account is `Caller.principal().owner`.
- **Test isolation yourself** when `//@use` or your own `authenticate` says who calls: cyanblood generates no API test then. Two accounts, one of them refused.
- `gen/` is output: read it, fix the input. `vein.lock` is committed and written by cyanblood only; removing, renaming or retyping what it holds is refused.
- The `vein` names in `vein.lock`, `vein.commit`, generated code and the database are right as they are.
- The default Blood compiler must be the one the app's `package.lock` names (`blood toolchain list`). The default is machine-wide: switch back after building an app on another version.
- Each app directory keeps about 400 MB in `~/.cache/blood/v1/ws/`. After building a temporary copy, delete its store (the one whose `origin` file names it).

A bug in the generator is fixed in the checkout (`bin/cyanblood`, `modules/`), with its own `AGENTS.md`, never around it in the app.
