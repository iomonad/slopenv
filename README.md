# slopenv

Personal sandboxed environment for domain-specific tasks

## Rationale

Most existing sandboxing solutions for AI agents are either bloated, overly complex, or closed-source.

`slopenv` takes a minimal, suckless, and non-intrusive approach to safely experimenting with AI agents. By combining a simple shell script with Podman or Docker, it provides a lightweight, reproducible workflow that just works out of the box.

## Installation

Install `slopenv` to your user bin path (defaults to `~/.local/bin`):

```bash
./install.sh
# or: ./install.sh ~/.local/bin
```

If the install directory isn't in your `PATH`, add it to your shell rc as suggested.

## Usage

Run an agent in a sandboxed environment:

```bash
slopenv [-a agent] [-i file] [-x] [-l] [-L] [-p] [-u] [-v] [directory]
# or from repo: ./bin/slopenv [-a agent] [-i file] [-x] [-l] [-L] [-p] [-u] [-v] [directory]
```

- `-a agent` - Agent type to use (default: `opencode`). See [Available Agents](#available-agents).
- `-i file` - Instructions file injected into the agent (default: `~/.slopenv/AGENTS.md`, if it exists). See [Agent instructions](#agent-instructions).
- `-x` - Disable persistence (by default, agent configuration is persisted)
- `-l` - List available agents
- `-L` - List active sessions with their uptime
- `-p` - Prune old slopenv images, keeping `:latest`. See [Disk usage](#disk-usage).
- `-u` - Pull the agent image before starting it
- `-v` - Show the version: the release tag for a built script, the commit hash when run from the repo, `unknown` otherwise
- `[directory]` - Working directory to mount (default: current directory)

Containers run with all Linux capabilities dropped, `no-new-privileges` set, and a limit of 512 processes. Agents run as an unprivileged user and do not need more.

When docker is the runtime and its daemon is not running, `slopenv` asks whether to start it through `systemctl` (systemd) or `rc-service` (openrc), using `sudo` or `doas` when not root. Answering anything but yes aborts, and so does running without a terminal. Because apparently remembering to start a daemon is now also a task worth automating, but not one worth automating *without asking*.

### Container runtime

`slopenv` uses podman when it is installed and answers `podman info`, and docker otherwise. A podman that is installed but sulking (a stopped `podman machine`, say) gets a warning and a fallback to docker when there is one. Set `SLOPENV_RUNTIME=podman` or `SLOPENV_RUNTIME=docker` to end the debate yourself.

Under podman, two flags are added to the usual set:

- `--userns=keep-id` when rootless, so the container user is your host user and can actually write to the project it was handed.
- `--security-opt label=disable`, so SELinux hosts allow the bind mounts without relabeling your project on disk. The container loses SELinux confinement, and keeps everything else listed above.

Podman and docker do not share images. Whatever you built or pulled with one does not exist for the other, a fact both will report with a confident "not found".

### Image refresh

Agent images are built by the release workflow and pulled from `ghcr.io` on request. The time of the last successful pull is kept per agent in `~/.slopenv/.last-update-<agent>` (so pulling `opencode` says nothing about `claude-code`). Pass `-u` to pull the image before starting. Without `-u`, if that file is missing, unreadable or older than 5 days, `slopenv` asks whether to pull now when run from a terminal, and only warns otherwise. Saying no, or a failed pull, never blocks the launch: the local image is used instead.

### Disk usage

Every pull of a new `:latest` and every run of `build.sh` leaves the previous image behind. With agent images weighing hundreds of megabytes and the weekly rebuild changing them every week, your disk was slowly turning into a museum of fossilised agents.

- After a successful pull, `slopenv` removes the image the pull replaced, but only if nothing names it anymore. If a running session or a `:<commit>` tag from `build.sh` still uses it, it is left alone.
- `slopenv -p` removes the rest: every `ghcr.io/iomonad/slopenv/*` image not tagged `:latest` (the `:<commit>` tags `build.sh` keeps adding), plus untagged images carrying the `io.slopenv.image` label that `base/Dockerfile` sets. It prints what it removed and what it kept.

`-p` never forces anything. `:latest` stays, images used by a container stay, and images that are not slopenv's (including your own images built `FROM` the core) stay. Only the runtime `slopenv` picks is cleaned: podman and docker each keep their own stash, so set `SLOPENV_RUNTIME` and run it again for the other one.

### Persistence

By default, slopenv persists agent configuration in the current user's home directory under `~/.slopenv/agents/<agent-name>/`. This directory is mounted into the container and symlinked to the agent's expected configuration locations, so authentication and settings persist across runs. Use `-x` to run without persistence.

The core image ships no language runtime, only [mise](https://mise.jdx.dev). Agents install what they need (`mise use -g python@3.12`, `mise use -g node@lts`) and the shims are already on `PATH`. With persistence on, installed toolchains live in `~/.slopenv/mise/`, shared by all agents, so the next run does not download Python again. With `-x`, they die with the container.

Dependency caches get the same treatment. A short whitelist of home folders is kept in `~/.slopenv/home/<dir>/` and mounted at `~/<dir>` in the container, shared by all agents:

- Clojure/JVM: `.m2`, `.gitlibs`, `.clojure`, `.lein`, `.gradle`
- Node: `.npm`
- Rust: `.cargo`
- Go: `go`

So the second `clojure -P` no longer downloads half of Maven Central again, which Maven Central probably appreciates more than you do. `-x` turns them off with everything else. The whitelist is `PERSIST_HOME_DIRS` at the top of `bin/slopenv`: add a name, and it is persisted from the next launch. Top-level names only. A nested path like `.cache/foo` would make the runtime create `~/.cache` as root, and the agent would then trip over it.

### Agent instructions

Write your house rules once in `~/.slopenv/AGENTS.md` and every agent, in every project, gets them. Point `-i` at another file to use that instead. The default is optional and skipped quietly when missing. A file passed with `-i` that does not exist is an error, since you asked for it.

The file is mounted read-only at `/workspace/.slopenv-AGENTS.md`, then linked into each agent's user-level instructions at startup:

- `claude-code`: `~/.claude/CLAUDE.md`
- `opencode`: `~/.config/opencode/AGENTS.md`

The project's own `AGENTS.md`/`CLAUDE.md` is still read on top of it. Read-only means the agent can read the rules but cannot "improve" them. It works with and without `-x`.

With persistence on, those paths sit inside `~/.slopenv/agents/<agent>/`. A hand-written `CLAUDE.md` or `AGENTS.md` you left there gets replaced by the link, so move its contents into `~/.slopenv/AGENTS.md`. When there is no file to inject, the link from an earlier run is removed and your own files are left alone.

`install.sh` seeds `~/.slopenv/AGENTS.md` from [`configs/SLOPENV.md`](configs/SLOPENV.md) when you have none: a short briefing telling the agent it lives in a sandbox, what it cannot do, to install toolchains with mise instead of hunting for a `sudo` that is not there, and to start each feature request on its own `feature/snake_case_name` branch instead of redecorating `master`. An existing file is never overwritten, so edit it freely.

## Agents & Free Tier

- `opencode` (default): Provider-agnostic. You can use local models (e.g., [Ollama](https://ollama.com/)) or free models from providers like [OpenRouter](https://www.openrouter.ai/) without a paid Anthropic subscription. Some providers may require API keys or have rate limits. Authentication and provider configuration are handled inside OpenCode within the container.
- `claude-code`: Requires authentication with Anthropic (Pro, Max, Enterprise, or API credits). There is currently no widely available free tier for Claude Code usage.

## Build

You can build all images with the provided script. It picks podman or docker the same way the launcher does, `SLOPENV_RUNTIME` included, so the images land where `slopenv` will look for them:

```bash
./build.sh
```

Images are tagged with the commit hash, plus `latest`. Set `SLOPENV_VERSION` to tag them with a release name instead, which also writes `dist/slopenv` with that version baked in:

```bash
SLOPENV_VERSION=0.1.0 ./build.sh
```

Pushing a tag runs `.github/workflows/release.yml`, which builds the images, pushes them to `ghcr.io` under that tag and `latest`, and attaches `dist/slopenv` to a GitHub release. The release is created only after the images are pushed.

Every Sunday, `.github/workflows/weekly.yml` rebuilds all the images from scratch and pushes them to `ghcr.io` under `latest` and the commit hash, so the agents pick up whatever their upstream installers ship. It can also be started by hand from the Actions tab.

New packages on `ghcr.io` start private. After the first release, set each of `slopenv/core`, `slopenv/agent/opencode` and `slopenv/agent/claude-code` to public in the package settings, or anonymous pulls will fail.

Or build them manually (swap `docker` for `podman` at will, the flags do not care):

```bash
# Build core/base image
docker build -t ghcr.io/iomonad/slopenv/core:latest base

# Build OpenCode agent image
docker build -t ghcr.io/iomonad/slopenv/agent/opencode:latest agents/opencode

# Build Claude Code agent image
docker build -t ghcr.io/iomonad/slopenv/agent/claude-code:latest agents/claude-code
```

## License

This project is licensed under the [WTFPL](LICENSE).
