# CLAUDE.md

This checkout is our own fork of `larpcity/larp`. We build our own work on it and pull in upstream's updates. Nothing goes back upstream. Upstream's rules are in `AGENTS.md` (imported below); this file says which of them we follow and adds our own.

@AGENTS.md

## Ground rules

- We never contribute to `larpcity/larp`: no pushes, PRs, issues, comments or reviews there. Reading its issues and PRs to learn about fixes is fine.
- `gh` defaults to our fork (`gh repo set-default g-campillo/larp`). Still pass `--repo g-campillo/larp` to any `gh` command that creates or changes something.
- The fork is public: everything pushed to `origin` is visible.

## Which `AGENTS.md` rules we follow

`AGENTS.md` is written for upstream contributors. We keep its technical rules and engineering standards and skip its project process.

**Follow as written:** §1 Hard Invariants. That's PSO blob scoping, AMD/Linux workarounds gated behind `is_amd()` / `on_wine()`, no binaries or copyrighted assets, pure LF in `linux/*`, valid `locales/*.json`, and registering new `crates/larp-shader/src/` modules in `larp_shader::sources()`. Its milestone and `amd-test` / `linux-test` targeting is upstream bookkeeping and doesn't apply.

**Follow as standards for our own changes** (from §3 and §5):
- One focused change per commit, so `git bisect` stays useful.
- Bug fixes and code changes come with a regression test.
- Perf, shader and GPU changes come with before/after numbers; for `larp-shader/`, both wave32 and wave64.
- No new `LARP_*` env vars or `options.ini` switches without a plan to make them the default or remove them.
- Only report checks that were actually run.
- When one of our changes causes a regression, revert it first instead of stacking fixes on top.

**Skip** (upstream process): the backlog issues (`#2714`, `#2704`), filing or commenting on issues, `goal:*` labels and the "Should This Land?" PR gate, reviewing upstream PRs, milestones, and the release-candidate soak.

If something here seems to conflict with `AGENTS.md`, point it out instead of silently picking one.

## Skills

Project skills live in `.claude/skills/`. They are machine-local (listed in `.git/info/exclude`) and never pushed.

- On every prompt, check each available skill against it before starting the work. If a skill has even a 1% chance of helping, invoke it with the Skill tool first. Don't skip one because the task looks simple or because you think you already know what it says.
- Several skills can apply to one prompt: use every one that does, and invoke more as the work changes (for example, `verification-before-completion` once a fix is ready).
- A skill's steps add to this file and `AGENTS.md`. If one seems to conflict with them, point it out instead of silently picking one.

Where they usually apply here (examples, not limits):

| Skill | When |
|-------|------|
| `systematic-debugging` | Any crash, device removal, test failure or odd `play.log` line, before proposing a fix. |
| `git-bisect-debugging` | Anything that worked at an earlier commit or release, including after an upstream merge. |
| `unsafe-checker` | Reading or changing `unsafe` code, D3D12/Win32 FFI or raw pointers (most of `larp-gpu` and `larp-hle`). |
| `rust-sanitizers-miri` | Validating `unsafe` changes, or chasing memory corruption or data races. |
| `windbg-*` | Crash dumps, TTD recordings, heap corruption or native exceptions. Use `windbg-diagnostic-method` with any of the others. |
| `verification-before-completion` | Before saying anything is fixed or passing, and before every commit, push or PR. |

## Git setup

| Remote     | Repository               | Use                                     |
|------------|--------------------------|-----------------------------------------|
| `origin`   | `g-campillo/larp` (fork) | Our work is pushed here (SSH).          |
| `upstream` | `larpcity/larp`          | Fetch only. Its push URL is `DISABLED`. |

| Branch                        | Purpose                                                                         |
|-------------------------------|---------------------------------------------------------------------------------|
| `main`                        | Exact mirror of `upstream/main`. Only ever fast-forwarded; never commit to it.  |
| `personal`                    | Our main line and the fork's default branch on GitHub. All our work lands here, and upstream updates are merged into it. |
| `feat/<topic>`, `fix/<topic>` | Short-lived branches for one piece of work, branched from `personal`.           |

`rerere.enabled` is on, so git reuses conflict resolutions it has already recorded.

This file is committed on `personal`. If upstream ever adds its own `CLAUDE.md`, the merge will conflict: keep ours and fold in anything useful from theirs.

## Doing a piece of work

```powershell
git switch personal
git switch -c feat/<topic>
# make the change, committing in focused steps
cargo test --workspace
git rebase personal
git switch personal
git merge --ff-only feat/<topic>
git push origin personal
git branch -d feat/<topic>
```

- `git rebase personal` catches the topic branch up if `personal` moved while it was in progress.
- A small one-commit change can go straight on `personal`.
- For review or CI on GitHub, push the topic branch to `origin` and open a PR inside the fork: `gh pr create --repo g-campillo/larp --base personal`. GitHub's web UI defaults a fork's PRs to `larpcity/larp:main`, so change the base before creating one there.
- Topic branches may be rebased and force-pushed (with `--force-with-lease`). `personal` and `main` never are.

## Pulling in upstream updates

```powershell
git fetch upstream
git switch main
git merge --ff-only upstream/main
git push origin main
git switch personal
git merge main
cargo test --workspace
git push origin personal
```

- We merge upstream into `personal` instead of rebasing: as our own work grows, each conflict is resolved once and `personal` never needs a force-push.
- Run `cargo test --workspace` (and `cargo build --release -p larp` when the build is affected) after every merge, before pushing. Upstream changes can break our code without a textual conflict.
- If `--ff-only` fails, `main` has picked up a stray commit. Move it to `personal` and ask before resetting `main` to `upstream/main`.
- If a topic branch is in progress, rebase it onto the updated `personal` afterwards.

## Running the game

- `.local\play.cmd` builds `target\release\larp.exe` and starts the game with it. `.local\` is machine-local and never pushed. The game's path and the runtime folder's are the `$game` and `$runtime` lines in `.local\play.ps1`.
- The runtime folder is outside the repository and holds everything else. `options.ini` has the frame rate and stream budget, and `bin\` the files the repository can't hold (`dlss`, `fsr`, `D3D12`, `streamline`; the first three come from a release's FULL zip). What the game writes goes there too: the shader cache in `cache\`, saves, settings and `crashes.log` in `data\7952987A\`, and one log per run in `logs\play-<date>-<time>.log`. It can't be inside the repository: `larp.exe` refuses a cache or data folder in its source tree, so game-derived data never lands in the repo.
- `LARP_*` variables set in the shell before `play.cmd` are passed through. A release package's own `series-x.cmd` / `series-s.cmd` clear them.

## Our rules

- Never commit to `main`.
- Keep commits small and self-contained. Put machine-local settings in untracked files (add them to `.git/info/exclude`) instead of editing tracked files.
- `AGENTS.md`'s no-binaries and no-copyrighted-assets rule covers everything pushed to `origin`.
