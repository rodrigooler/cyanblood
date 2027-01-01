# cyanblood

Business apps in Blood (pre-alpha) with only the business written: the app holds `.blood` files, cyanblood generates the rest into a git-ignored `gen/`. This repository is the generator, not an app.

- How to write an app: [template/AGENTS.md](template/AGENTS.md). `cyanblood new <dir>` copies `template/` and writes the Blood guides of the installed compiler to `llms/blood/`. Its code examples are an app that `tests/cli.sh` runs.
- Install: `ln -s "$PWD/bin/cyanblood" ~/.local/bin/cyanblood`.
- The agent skill for any repository that uses cyanblood: `ln -s "$PWD/skills/cyanblood" ~/.claude/skills/cyanblood`. Keep it true when behaviour changes.
- Blood 0.0.30: `blood toolchain install 0.0.30`, then `blood toolchain default 0.0.30`, or `BLOOD_TOOLCHAIN=0.0.30` for one command. `template/package.lock` must name the version of the compiler: after an upgrade run `blood pkg update` in `template/` and in every app. Back to 0.0.26: `blood toolchain default 0.0.26` and revert the commit that upgraded. Blood keeps a store of about 400 MB for each app directory in `~/.cache/blood/v1/ws/`, not in the app: `blood cache prune` does not free those, delete the directory.
- Change the generator in `bin/cyanblood` (python standard library only): the Blood templates there, never their output. `cyanblood fmt` is written in Blood, in `fmt/`. The generated server must stay as fast and as small as the same API written by hand: open no transaction that protects nothing.
- `./check.sh` is the gate: `bin/cyanblood selftest`, every app in `tests/`, and `tests/cli.sh` (an app made by `cyanblood new`). Done means it passes.
- `tests/*/model.blood` together use every feature: extend them with yours. `tests/demo` is the smallest app.
- Never production, never real money: Blood is pre-alpha. The server uses AWS-LC for TLS and the crypto providers (AWS-LC is audited, Blood's wrapper around it is not), and `modules/` call `std.crypto`, which is unaudited.
