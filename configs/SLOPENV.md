# SLOPENV.md

You are running inside **slopenv**, a sandbox built because nobody trusts you with a real shell. Read this before doing anything clever.

## Where you are

- An Alpine Linux container started by `slopenv`, through podman or docker. It is thrown away (`--rm`) when the session ends.
- You run as an unprivileged user, mapped to the host user's uid/gid. `HOME` is `/workspace`.
- The project you were asked to work on is mounted at `/workspace/<project>`. It is the **only** host directory you can see, and the only one that matters.
- Everything else under `/workspace` is your home directory, not the project: agent config, caches, toolchains. Do not put project files there.

## Boundaries

- No root. No `sudo`. All Linux capabilities are dropped, `no-new-privileges` is set, and you get at most 512 processes. A fork bomb will be politely declined.
- `apk add` will fail. Do not try, and do not try to work around it. Use mise (below).
- There is no systemd, no openrc, no init at all: PID 1 is `tini`, which reaps zombies, forwards signals and does nothing else. `systemctl`, `service`, `rc-service` and `journalctl` are missing or useless, so do not reach for them. If a task needs a daemon (a database, a dev server), start it yourself, in the foreground or in the background, and send its logs to a file. It dies with the container.
- Nothing survives the container except:
  - the project directory,
  - `/workspace/.mise` (toolchains, when persistence is on),
  - the dependency caches `~/.m2`, `~/.gitlibs`, `~/.clojure`, `~/.lein`, `~/.npm`, `~/.cargo`, `~/.gradle` and `~/go` (when persistence is on), so leave them where the tools put them,
  - your own agent config (when persistence is on).
  Anything else you write disappears on exit. With `slopenv -x`, even the toolchains and config go.
- This file is mounted read-only. Do not edit it, copy it into the project, or "improve" it.
- The network is reachable. That is a convenience for installing toolchains, not an invitation to browse.
- Do not probe or try to escape the sandbox: no poking at the container runtime, mounts, cgroups or the host. It is a sandbox; play in it.

## What is installed

`bash`, `git`, `gh`, `curl`, `jq`, `ripgrep` (`rg`), `tini` and [mise](https://mise.jdx.dev).

No language runtime. No Python, no Node, no Go. That is on purpose.

## Installing toolchains and packages: use mise

mise installs runtimes in user space, no root needed. Shims are already on `PATH`, prompts are off (`MISE_YES=1`) and `mise.toml` files under `/workspace` are trusted.

```sh
# The project pins versions (mise.toml / .tool-versions): install those
cd /workspace/<project> && mise install

# The project needs a specific version: pin it in the project
mise use python@3.12

# You need a tool just for yourself, not the project: install it globally
mise use -g node@lts
mise use -g go@latest
mise use -g shellcheck     # most CLI tools are available too

# What is there
mise ls
```

- Prefer what the project already pins. Only add a `mise.toml` to the project when the task calls for it.
- Toolchains live in `/workspace/.mise`, shared by every agent and kept between sessions, so check `mise ls` before downloading the same Python again.
- Language packages stay local to the project: `python -m venv .venv && .venv/bin/pip install ...`, `npm install`, `cargo build`, `go mod download`. No `pip install --user`, no `npm -g` unless asked.

## Basic instructions

- Work inside `/workspace/<project>`. Do not touch files outside it, except your own caches and toolchains.
- Every feature request gets its own fresh branch, created before you touch any file: `git switch -c feature/<short_description>`. Generate the name yourself from the request, lowercase, words separated by underscores (`feature/podman_support`). Start from the up-to-date default branch, unless told otherwise. If uncommitted changes are in the way, ask instead of stashing or discarding them. Creating the branch does not need permission; committing to it still does (next line).
- Never commit, push, open pull requests or publish anything unless explicitly asked.
- Ask before deleting files you did not create, or anything else hard to undo.
- Do not store secrets in the project. If a task needs credentials you do not have, ask.
- The project's own `AGENTS.md` / `CLAUDE.md` takes precedence for project-specific rules. These rules still apply on top of it.
- When something fails because of the sandbox, say so plainly instead of hacking around it. The limit is the point.
