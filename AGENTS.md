# AGENTS.md

This document provides context for coding agents working in this repository.

## Project
slopenv is a minimal, suckless sandbox for running AI agents. It uses a small shell script + Docker to mount a working directory and run an agent in a containerized, reproducible environment.

## Architecture
- Entry: `bin/slopenv [-a agent] [-i file] [-x] [-l] [-L] [-p] [-u] [-v] [directory]`. `-u` pulls the agent image before starting; without it, a stamp at `~/.slopenv/.last-update-<agent>` older than 5 days triggers a prompt (tty) or a warning (no tty). Pull failures never block the launch. `-v` prints the version: the baked-in release tag, else the commit hash of the repo it runs from, else `unknown`. (defaults: agent=`opencode`, directory=`$PWD`; agents: `opencode`, `claude-code`). `-L` lists running `slopenv-*` containers with their uptime. `-p` prunes slopenv images (see Development notes). A successful pull `rmi`s the image it replaced when that image has no tags left. `-i file` sets the shared instructions file (default `~/.slopenv/AGENTS.md`, skipped if missing; an explicit missing `-i` is an error). Resolves absolute path, validates directory and agent. Runs `<runtime> run --rm -it --name slopenv-<agent>-<project>-<pid>` with `-v "$workdir:/workspace/<basename>"`, `-w /workspace`, `--user "$(id -u):$(id -g)"`, env `HOME=/workspace`, `TERM` (default `xterm-256color`), `LANG` (default `C.UTF-8`). Executes image `ghcr.io/iomonad/slopenv/agent/${agent}:latest` with arg `/workspace/<basename>`, except claude-code, which is started with cwd `/workspace/<basename>` and no arg.
- Images:
  - Base: `base/Dockerfile` builds `ghcr.io/iomonad/slopenv/core:latest` (FROM `alpine:3.24.3` pinned by digest). Installs `tini`, `libstdc++`, `libgcc`, `ripgrep`, `bash`, `curl`, `jq`, `mise`, `git`, `github-cli`. Creates user `marvin` (`adduser -D -h /workspace -s /bin/bash marvin`), sets `USER marvin`, `WORKDIR /workspace`. Sets `ENV LANG=C.UTF-8 TERM=xterm-256color` and `HOME=/workspace` (on separate line), then `MISE_DATA_DIR=/workspace/.mise`, `MISE_YES=1`, `MISE_TRUSTED_CONFIG_PATHS=/workspace`, and prepends `/workspace/.mise/shims` to `PATH`.
  - Agents: `agents/<agent>/Dockerfile` FROM core. Current `opencode`: installs via `curl -fsSL https://opencode.ai/v2/install | bash`, sets `ENV PATH="$PATH:/workspace/.opencode/bin"`, `ENTRYPOINT ["/sbin/tini", "--", "opencode"]`, `CMD ["/workspace"]`.
- Runtime: `select_runtime` in `bin/slopenv` picks podman when it is in PATH and `podman info` succeeds, docker otherwise (through `ensure_docker`, which may offer to start the daemon). `SLOPENV_RUNTIME=podman|docker` forces one. Podman gets two extra flags: `--userns=keep-id` when rootless, and `--security-opt label=disable`.
- Build: `build.sh` builds core, then the opencode and claude-code agents, with the same podman-first choice and `SLOPENV_RUNTIME` override (the workflows pin `SLOPENV_RUNTIME=docker`, since runners ship both and the later steps read docker's image store). Tags images with `SLOPENV_VERSION` (default: commit hash) and writes `dist/slopenv` with that version baked in.
- Release: `.github/workflows/release.yml` runs on any pushed tag. It calls `build.sh` with `SLOPENV_VERSION=<tag>` and attaches `dist/slopenv` to a GitHub release. Images are not pushed.

## Key files
- `bin/slopenv` - runtime launcher
- `base/Dockerfile`, `build.sh` - base image/build
- `agents/opencode/Dockerfile` - OpenCode agent
- `configs/SLOPENV.md` - default agent instructions (sandbox boundaries, mise usage); `install.sh` copies it to `~/.slopenv/AGENTS.md` only when that file does not exist
- `README.md`, `CHANGELOG.md`, `LICENSE` (WTFPL v2)

## Conventions
- Keep minimal/suckless; avoid heavy orchestration.
- Preserve image tagging: `ghcr.io/iomonad/slopenv/core:latest` and `ghcr.io/iomonad/slopenv/agent/<name>:latest`.
- When adding agents: create `agents/<name>/Dockerfile` following opencode pattern, update `build.sh` if desired, and ensure `bin/slopenv` can select it via `-a <name>`.
- Keep README and CHANGELOG in sync with changes.
- License is WTFPL v2.

## Development notes
- The launcher passes `-w /workspace` and mounts as `-v "$workdir:/workspace/<basename>"`, then runs with `/workspace/<basename>` as positional arg to the container (agent sees the project dir). User is mapped to host uid/gid.
- claude-code is the exception: `claude <arg>` treats the arg as the first prompt, not a directory, so the launcher `cd`s into `/workspace/<basename>` and passes nothing; the image has no `CMD` for the same reason. Never leave claude in `/workspace`: that is `$HOME`, where Claude Code refuses to remember folder trust and every project shares one session history.
- Persistence (default, `-x` disables): `~/.slopenv/agents/<agent>` is bind-mounted read-write at `/workspace/.agent-persist` and symlinked into the agent's config paths at startup. Beware: if the image already ships that path as a real directory (claude-code's `~/.claude`), `ln -snf` silently nests the link inside it; replace the directory first. Never replace `~/.opencode`, it holds the binary. Dependency caches: each name in `PERSIST_HOME_DIRS` (`.m2 .gitlibs .clojure .lein .npm .cargo .gradle go`) gets `~/.slopenv/home/<dir>` bind-mounted at `/workspace/<dir>`, shared by every agent, created on the host first so the runtime does not make it as root. Top-level names only, for the same root-owned-parent reason as `MISE_DATA_DIR`. Plain mounts, no symlinks, so the startup script is untouched.
- Podman and docker keep separate image stores: an image built or pulled with one is invisible to the other. Rootless podman without `--userns=keep-id` maps `--user` to a subuid that cannot write the bind mounts. `label=disable` is there for SELinux hosts; do not swap it for `:z`/`:Z`, which relabel the user's project on disk.
- Instructions: the file is bind-mounted read-only at `/workspace/.slopenv-AGENTS.md` (a file at the top of `$HOME`, on purpose: claude's startup `rm -rf`s `~/.claude`, and a mount under `~/.config` would have the runtime create `~/.config` as root). The startup script then `ln -snf`s it to `~/.claude/CLAUDE.md` (claude-code) or `~/.config/opencode/AGENTS.md` (opencode). Without a file, it removes only a link that points at the mount. Every launch, `-x` included, goes through the `/bin/sh -c "$persist_cmd$instr_cmd$launch_cmd"` wrapper.
- Base sets `HOME=/workspace` for the non-root user.
- Core ships no language runtime: agents install their own with mise (`mise use -g python@3.12`). Shims are on `PATH` because agents run non-interactive shells that never source `mise activate`. With persistence on, `~/.slopenv/mise` is bind-mounted at `/workspace/.mise` and shared by every agent. Keep `MISE_DATA_DIR` at the top of `/workspace`: a bind mount under `.local/share` makes the runtime create the missing parents as root, and opencode's startup `mkdir`/`ln` then fails.
- Opencode install is pulled from the official installer (curl | bash).
- Pruning (`prune_images` in `bin/slopenv`): an image is slopenv's when its repository starts with `ghcr.io/iomonad/slopenv/`, or when it is untagged and carries the `io.slopenv.image` label from `base/Dockerfile`. Do not match the label on tagged images: images users build `FROM` core inherit it. Never `rmi -f`, and never touch an image ID behind a `ghcr.io/iomonad/slopenv/*:latest`.

### VCS
- The agent must never commit automatically, and never push. Only commit when explicitly asked, under the email iomonad@riseup.net and the username iomonad
- Update CHANGELOG.md for each non planning change
- Commits and pull requests carry no AI attribution: no `Co-Authored-By` trailers, no "Generated with" footers. The commit is the author's, full stop, and the trace stays in the shell history where it belongs
- Commit format used: Conventional Commits 1.0.0
  - Format: <type>[optional scope]: <description>
  - Notes: you should try to specify scope when you can
  
  
## Bit of context

Unix enthusiast, permanently skeptical of "AI." 
This project has a single objective: **don't die stupid** and keep track of how agentic coding evolves.

I won't be part of the AI botnet system. I condemn the AI bots that trample content licenses, congest the internet, and pile onto the environmental toll of this whole thing.

The repo is used deliberately, for personal education, to measure the progression of agentic coding.

If possible, abuse sarcasm at all the levels (commit messages, changelog & readme)
