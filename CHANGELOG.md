# Changelog

All notable changes to this project will be documented in this file.

## Unreleased

### Added
- `bin/slopenv` persists a whitelist of home folders, the dependency caches `.m2`, `.gitlibs`, `.clojure`, `.lein`, `.npm`, `.cargo`, `.gradle` and `go` (every launch used to start with an empty `~/.m2`, so a Clojure project downloaded the same few hundred jars each session, an unpaid tribute to the bandwidth gods. They now live in `~/.slopenv/home/<dir>`, shared by every agent like the mise toolchains, and `-x` forgets them as usual. The list is `PERSIST_HOME_DIRS`, hardcoded at the top of the script, because a config file to configure the config persistence is how suckless projects die. Top-level names only: anything nested would have the runtime create its parent as root)
- `bin/slopenv -p` prunes old slopenv images (every `build.sh` run left another set of `:<commit>` images behind, and every pull left the previous `:latest` lying around without a name, so the disk ended up holding a full fossil record of agents nobody runs anymore. `-p` removes every `ghcr.io/iomonad/slopenv/*` image not tagged `:latest`, plus unnamed leftovers carrying the new `io.slopenv.image` label. It never forces: `:latest` stays, images a container still uses stay, and your own images built `FROM` core stay, label or not. Pruning by hand is the price of a tool that refuses to guess)
- `base/Dockerfile` labels the core image `io.slopenv.image=true`, and every agent inherits it (so an image that a rebuild has stripped of its name can still be recognised as ours and thrown out. Images built before this change carry no label and are only recognised by name)

### Changed
- `configs/SLOPENV.md` now tells agents to start every feature request on a fresh `feature/name_in_underscores` branch, and to come up with the name themselves (they used to pour their inspiration straight onto `master`. Now the slop gets its own branch, which you can delete in one command and with a clear conscience. Naming things is one of the two hard problems in computer science, so naturally we gave it to the robot. Committing still requires being asked. `install.sh` still never overwrites an existing `~/.slopenv/AGENTS.md`, so copy the line yourself if you already have one)
- `configs/SLOPENV.md` now tells agents there is no systemd, no openrc, no init of any kind, only `tini` as PID 1 (agents kept typing `sudo systemctl start postgresql` in a container that has neither `sudo` nor systemd, then debugging the D-Bus error with real enthusiasm. They are now told to start their daemons by hand and log to a file, like it's 1995. `install.sh` still never overwrites an existing `~/.slopenv/AGENTS.md`, so if you already have one, copy the line yourself, or delete the file and run `install.sh` again)
- A successful pull (`-u` or the stale-image prompt) now removes the image it replaced, once nothing names it anymore (each pull used to leave its predecessor behind as an anonymous few hundred megabytes. An image still used by a session or kept by a `build.sh` tag is left alone, because cleaning up is no excuse for pulling the rug from under a running agent)

## 0.3.1 - 2026-12-20

### Added
- `configs/SLOPENV.md`, the default agent instructions, seeded into `~/.slopenv/AGENTS.md` by `install.sh` when you have none (agents kept waking up in the container and trying `sudo apk add python3` like it was their first day on the job. The file now tells them where they are, that the project is the only host directory they get, that root, capabilities and `apk` are off the table, and that toolchains come from `mise use`. An existing `~/.slopenv/AGENTS.md` is never overwritten, because your house rules outrank ours)
- `bin/slopenv -i <file>` injects one instructions file into every agent, `~/.slopenv/AGENTS.md` by default (because writing "do not push, do not commit, do not touch my dotfiles" in every project is how you find out you forgot one project. The file is mounted read-only and linked to `~/.claude/CLAUDE.md` or `~/.config/opencode/AGENTS.md` at startup, so the agent reads the rules and cannot edit them. A missing default file is skipped quietly, and a missing `-i` file is an error. With persistence on, the link replaces any hand-written file of the same name in `~/.slopenv/agents/<agent>/`. `-x` runs now go through the same small startup script as everyone else, so they get the rules too)

## 0.3.0 - 2026-12-20

### Changed
- `base/Dockerfile` adds `mise` instead of `python3` (the core image no longer picks a favourite language for the agents. They now run `mise use python@3.12`, or `node`, or whatever this week's framework demands, and download it themselves, like grown-ups. Shims are on `PATH`, prompts are off, and project `mise.toml` files are trusted, because the agent was going to run that code anyway. Toolchains land in `~/.slopenv/mise`, shared by every agent, so Python is downloaded once instead of every session. `-x` makes them forget, as usual. The `python3` package that shipped in 0.2.1 lasted less than a month, which is still longer than most JavaScript frameworks, and nobody will miss it)

## 0.2.1 - 2026-11-25

### Added
- `base/Dockerfile` adds `python3` (agents can now write a 40-line script to do what `jq` did in one. No pip: Alpine considers the system Python externally managed, and so do we)

## 0.2.0 - 2026-11-15

### Added
- `bin/slopenv` and `build.sh` use podman when the host has a working one, and docker otherwise (no daemon, no root, no group to be added to: the sandbox for untrusted robots finally stops requiring a root-owned socket. Rootless podman gets `--userns=keep-id` so the agent can write to the project it was asked to edit, and `--security-opt label=disable` so SELinux lets the mounts through without relabeling your files. A podman that is installed but broken falls back to docker with a warning. `SLOPENV_RUNTIME=podman|docker` overrides the guess, and the workflows set it to `docker`, because the runners ship both and one image store per pipeline is plenty. The two runtimes share no images, so switching means rebuilding or pulling again. Docker behaves exactly as before, daemon nagging included)
- `.github/workflows/weekly.yml` rebuilds and pushes every image each Sunday, and can be run by hand (the agents re-run their upstream installers on every build, so a week-old image is a fossil, and `:latest` now has a pulse. Packages still start private and must be made public by hand, because GitHub enjoys making you click things twice)

## 0.1.5 - 2026-11-03

### Added
- `bin/slopenv` drops every Linux capability, sets `no-new-privileges` and caps the container at 512 processes (agents were running with the default capability set, which is a generous amount of power for a program that mostly edits Markdown. Agents do not need root tricks, so they no longer get them)

### Changed
- `bin/slopenv -u` stamps each agent image separately (`~/.slopenv/.last-update-<agent>` instead of one file shared by everyone, and hidden as a dotfile so the directory stays tidy for people who only ever wanted to look at their agents. Pulling `opencode` used to quietly reset the clock for `claude-code`, which is the kind of teamwork nobody asked for. The old `~/.slopenv/last-update*` files are ignored, so expect one extra nag per agent after upgrading. Consider it a reminder that the stale clock was never your friend)

## 0.1.4 - 2026-10-29

### Added
- `.github/workflows/release.yml` publishes the images to `ghcr.io` (a tag now pushes the core and agent images under that tag and `latest`, finally giving `bin/slopenv -u` something to pull. The images travel from the build job to a `publish` job through an artifact, and that job holds the only `packages: write` in the file and runs no repository code. The release waits for the push, so no release points at air. Packages still start private and must be made public by hand, because GitHub enjoys making you click things)

### Changed
- `AGENTS.md` (commits and pull requests now ship without AI attribution: no `Co-Authored-By` trailers and no "Generated with" footers. The author takes the blame, and the robot gets no credit, which is the first fair deal this repo has offered it)

## 0.1.3 - 2026-10-26

### Added
- `bin/slopenv -u` (pulls the agent image before starting it, because local images age in silence like milk. Successful pulls are stamped in `~/.slopenv/last-update`. Without `-u`, an image older than five days, or never pulled, gets a reminder: a yes/no prompt in a terminal, a warning otherwise. Declining or a failed pull never blocks the launch. The pull will fail until someone actually publishes the images, which is a separate and suspiciously avoided task)

## 0.1.2 - 2026-10-25

### Added
- `bin/slopenv -v` (prints the version, so you can finally tell which slopenv you are running instead of guessing from the timestamp. A release build reports its tag. A checkout reports its commit hash. A copy that wandered off into `~/.local/bin` reports `unknown`, which is honest, at least)
- `.github/workflows/release.yml` (runs only when a tag is pushed. It builds the images tagged with that tag name, and cuts a GitHub release with the versioned `slopenv` script attached. The images are built and then left to rot on the runner, because nothing pulls them yet. Only the write token goes to the job that creates the release, which is the only job that has earned one)
- `.gitignore` (ignores `dist/`, where the versioned script lives. Build output does not belong in git, no matter how proud it makes you)
- `bin/slopenv` (checks that the docker daemon is actually alive before trying to cage anything, and offers to start it through systemd or openrc with sudo/doas if you forgot. Again. It asks first, since silently borrowing root is exactly the kind of initiative nobody wants from a tool that babysits AI agents. No terminal, no prompt, just the command you should have run. A missing docker group gets you a pointed error instead of a root password prompt)
- `.github/workflows/ci.yml` (a GitHub Actions workflow that runs `./build.sh` on every push and pull request, so we can confirm the images still build before anyone trusts them with a shell. It builds. It does not test whether the agents do anything useful, which is a separate and far more depressing exercise)
- `.github/workflows/zizmor.yml` (runs zizmor, the workflow linter that judges our YAML so we don't have to, on changes to `.github/**` and every Monday. Pinned to zizmor 1.30.1 because the 1.31 release is less than two weeks old and we don't trust anything that new, even our own linter)
- `.github/AGENTS.md` (the rules for touching CI: least-privilege permissions, SHA-pinned actions, no untrusted event data in `run:`, no `pull_request_target`, and a checklist for anyone who thinks a workflow is "just a small YAML tweak". CI runs with write tokens and secrets, so it deserves more paranoia than your laptop)
- `base/Dockerfile` (adds `github-cli`, so agents can now poke GitHub with `gh` from inside the cage. It is not logged in, because the launcher does not forward tokens or mount `~/.config/gh` (yet). Run `gh auth login` yourself, with persistence on, and hope it sticks. Do not hand an AI agent a token with more scopes than you would give a stranger)

### Changed
- `build.sh` (tags images with `SLOPENV_VERSION` when it is set, and with the commit hash when it is not, so local builds behave exactly as before. It also writes `dist/slopenv` with the version baked in, and refuses version strings with characters that would make `sed` cry. The image names are the same, only the tag is more honest)
- `.github/workflows/ci.yml` (hardened to match `.github/AGENTS.md`: empty top-level permissions with `contents: read` per job, `actions/checkout` pinned to a full SHA and not persisting credentials, `ubuntu-24.04` instead of a moving target, a 30-minute timeout, and concurrency that cancels superseded pull request runs. Nobody asked for a 30-minute cap, but a hung CI job is just a very slow way to waste money)

### Fixed
- `bin/slopenv` (claude-code no longer asks whether you trust the folder every single time. It was started in `$HOME` with the project path as its *first prompt*, so it dutifully answered a path, refused to remember trust for a home directory, and threw every project into one shared history bucket. It now starts inside the project like a normal program)
- `agents/claude-code/Dockerfile` (dropped `CMD ["/workspace"]`, which was also being sent as a prompt. Rebuild the image)
- `AGENTS.md` (agents now must never commit on their own. Trust issues, but the healthy kind)

## 0.1.0 - 2026-10-25

### Fixed
- `bin/slopenv` (claude-code persistence actually persists now: the image ships a real `~/.claude`, so `ln -snf` politely nested a dangling link inside it and credentials, sessions and history evaporated with `--rm`. Only `.claude.json` survived, like a cockroach)
- `bin/slopenv` (dropped the opencode `~/.opencode` symlink, which did nothing, and would have deleted the binary if it ever worked)
- `bin/slopenv` (generic agents no longer nest links inside directories baked into their image)
- `AGENTS.md` (mount path, flags and persistence description caught up with reality)

### Removed
- `README.md` (dropped the jwz link and the Dogfooding section)

### Added
- `-L` option in `bin/slopenv` to list active sessions (container name and uptime)
- Agent configuration persistence in `~/.slopenv/agents/<agent-name>/` mounted by default for all agents
- `-x` option to disable persistence in `bin/slopenv`
- `agents/claude-code/Dockerfile` (Claude Code agent image)
- Support for `claude-code` agent via `-a claude-code`
- `README.md` (added Available Agents table with opencode and claude-code details)
- `install.sh` to install `slopenv` to user bin path with PATH hint

### Changed
- `bin/slopenv` (containers are now named `slopenv-<agent>-<project>-<pid>`, added `--name`)
- `bin/slopenv` (added persistence support with `-x` to disable, updated usage; now documents `claude-code` as supported via usage)
- `bin/slopenv` (opencode now resumes last session via `-c` to avoid creating a new session)
- `bin/slopenv` (exit with list of available agents on unknown `-a` value)
- `bin/slopenv` (mount only project basename under /workspace for privacy)
- `build.sh` (builds `claude-code` agent, exits if docker is not installed)
- `README.md` (updated agent usage to reference Available Agents section, documents `claude-code` agent usage, build, and free tier information, added persistence section)
- `AGENTS.md` (clarified commit convention format and added guidance to specify scope when possible)

## 19433c3 - feat[bin]: added slopenv binary
### Added
- `bin/slopenv` (new executable/entrypoint script for the `slopenv` binary)

### Changed
- `README.md`

## a6e4abc - chore[license]: updated
### Changed
- `LICENSE`

## 002b52c - chore[core]: updated build env
### Changed
- `README.md`
- `agents/opencode/Dockerfile`
- `base/Dockerfile`
- `build.sh`

## 88051b1 - Initial commit
### Added
- `README.md`
