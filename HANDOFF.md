# Handoff: where devcontainer-kit stands

Status and migration guidance for devcontainer-kit. This document may be copied
into any project to help its AI assistant compare an existing devcontainer with
the kit. Follow that project's instructions and confirm its requirements with
the owner; do not assume a particular stack or project configuration.

## For the human: start a migration

Copy this file into the project you want to migrate. On the host, replace
`<project>` with that project's folder:

```bash
cp -i ~/develop/devcontainer-kit/HANDOFF.md "<project>/devcontainer-kit-migration-handoff.md"
```

In that project's AI session, ask it to read the copied file and follow
**Migrating an existing project** below. It will obtain the kit and propose a
plan; answer its questions and approve changes before it proceeds. After a
devcontainer change, rebuild when asked. The copied handoff is temporary unless
the project needs to keep it.

## Update: 2026-12-11

- **Shared AI config.** The kit's `shared/` folder (rules in `AGENTS.md`, plus
  `skills/`, `commands/`, `agents/`) is the versioned source of truth.
  `script/install-shared` copies it to `~/.ai-shared/` on the host, which every
  devcontainer mounts read-only at `~/.ai-shared`; `link-shared-ai-config.sh`
  links it into Claude Code (`CLAUDE.md`, `AGENTS.md`, `skills`, `commands`,
  `agents`) and Codex (`~/.codex/AGENTS.md`, `~/.agents/skills`). The old host path
  `~/.claude-devcontainers/shared` is kept as a symlink. Per-project Claude state
  stays in `~/.claude-devcontainers/<project>/`.
- **Checked:** Docker follows the symlinked bind source; the mount is read-only; the
  shared `CLAUDE.md` imports `AGENTS.md`, and that import only resolves when
  `AGENTS.md` is linked beside `CLAUDE.md`. In on_board_with_matt a rule from the
  shared file was quoted after that link existed, and
  `prompts/migrate-to-ai-shared.md` ran there successfully. **Not checked in a real
  container:** discovery of skills, commands and agents, and the Codex links.
- **`script/update-devcontainer`** brings a generated project up to date and is safe
  to repeat. Verbatim template copies are kit-owned and rewritten by `--apply` after
  showing the diff (a local edit to one is lost); `devcontainer.json`, `Dockerfile`,
  `dependabot.yml` and others are project-owned and only compared. `kit.json`
  (generation options), `versions.json` and a starter `check-dependencies.sh` are
  created when missing and never rewritten. A project from before `kit.json` passes
  its original options once. `script/test-generation` covers its repeatability.
- **deliverd** (`~/develop/clients/GreatEnough/deliverd`, branch `devkit`) was
  migrated: rebuilt, dependency check and tests passed, committed, not pushed. It
  uses an `image` (`golang:latest`) with no Dockerfile, which the scheduled
  workflow's base-image step did not handle; the kit now reads the `"image"` line
  first. The weekly workflow has not yet run on GitHub for this project, and the
  Trivy action was not exercised for an image-only project.
- **GitHub CLI.** `--github-cli auto|yes|no` (default `auto`) adds the standard
  `github-cli` Feature and a `gh --version` check when a git remote is on
  github.com; the choice is recorded in `kit.json`. With `gh`, the generated
  devcontainer also bind-mounts `~/.gh-devcontainers/<project>` (created `700` by
  `create-host-claude-folders.sh`) at `~/.config/gh`, so one `gh auth login` per
  project survives rebuilds; see README for the PAT permissions. **Checked on
  squirrel-tracks** (`~/develop/clients/GreatEnough/squirrel_tracks`, migrated from a
  Docker volume): the `gh` sign-in and the restored Claude chats both survived a
  rebuild, `check-dependencies.sh` passed, and the weekly scheduled checks ran on
  GitHub and passed. The kit project name there is `squirrel-tracks` (hyphen), not
  the folder name. A restored `skills/synced` folder (from claude.ai) makes
  `link-shared-ai-config.sh` print "Keeping existing .../skills"; that is harmless
  while `~/.ai-shared/skills` is empty. About 17 of the 27 local projects with a devcontainer have a
  GitHub remote and 16 of them have no `gh` yet; none has been changed, since each
  needs its `devcontainer.json` edited and a rebuild.
- **Open:** push the kit and deliverd (ask first; the push starts deliverd's weekly
  workflow); put the owner's real rules in `shared/AGENTS.md` (three placeholders
  now); add the first real skill (the local-first sync skill); migrate the other
  projects with `update-devcontainer`, one at a time.

## Update: 2026-11-24

- The owner chose to leave this kit without its own devcontainer for now, so it
  keeps simple access to host folders. Revisit only if host dependencies become
  insufficient.
- `script/test-generation` checks every non-empty stack combination and the
  Rails browser-tests option with the default database, SQLite.
- A `rails,web --browser-tests` Dockerfile built; Rails, SQLite, Chromium and
  ChromeDriver ran, and a non-root user could write to `/usr/local/bundle`.
- A generated `go,rails,web --browser-tests --docker-in-docker` project opened
  in VS Code and rebuilt. The dependency check and post-create commands passed;
  Claude bind mounts, shared-rule link, bundle permissions, and Docker-in-Docker
  were checked. This combined test does not replace testing each stack alone.
- The standalone `go` stack also rebuilt in VS Code and passed its dependency
  and shared-rule checks. Its scratch project is at
  `~/develop/devcontainer-kit-vscode-go-validation/`.
- The standalone `ruby` stack rebuilt in VS Code and passed its dependency,
  shared-rule, and non-root bundle-directory permission checks. Its scratch
  project is at `~/develop/devcontainer-kit-vscode-ruby-validation/`.
- The standalone `rails` stack rebuilt in VS Code with default SQLite and
  passed its dependency, shared-rule, and non-root bundle-directory permission
  checks. Its scratch project is at
  `~/develop/devcontainer-kit-vscode-rails-validation/`.
- The standalone `web` stack rebuilt in VS Code and passed its dependency and
  shared-rule checks. Its scratch project is at
  `~/develop/devcontainer-kit-vscode-web-validation/`.
- The opt-in `web --lighthouse` stack rebuilt and passed its dependency checks
  and a Lighthouse audit of a trusted local page using an explicit
  `--headless --no-sandbox` flag. Docker's default seccomp profile is retained.
  The opt-in also generates a quarterly sandbox review reminder. Two live
  workflow runs in the public test repository created one review issue and
  then detected it without creating a duplicate. The test issue was closed and
  the temporary reminder workflow removed.
- Generation preserved unrelated scratch-project files and existing `AGENTS.md`
  content, and refused to overwrite generated files without `--force`.
- Docker Desktop could not mount the scratch workspace under `/tmp`; a scratch
  project under `~/develop/` worked. The VS Code validation project remains at
  `~/develop/devcontainer-kit-vscode-validation/` with its container running.
- A live workflow run in `mattscilipoti/devcontainer-kit-workflow-test-`
  passed the current-version job, but the scan job could not start because
  Trivy action `v0.28.0` depended on a deleted setup-action tag. Updated the
  template to the latest Trivy action, `v0.36.0`, and added `pipefail` so
  outdated-version failures are not hidden by `tee`. A second run completed
  both Trivy scans, but GitHub rejected their combined SARIF upload because
  the reports had the same category. The template now uploads each separately
  and limits SARIF severity; a third run passed both scans and uploads.
  Two further runs with an intentionally outdated Node pin created and then
  commented on the same version-drift issue; the original pin was restored.
  The owner closed the test issue. A subsequent run passed with all direct
  workflow action references pinned to full commit SHAs in response to a
  security alert, which the owner confirmed was resolved. The public test
  repository has an active weekly workflow. Ask before pushing or changing
  repository settings.

## Starting here

- In the kit repository, read [AGENTS.md](AGENTS.md), [README.md](README.md),
  and [PROMPT.md](PROMPT.md). The kit has no devcontainer of its own.
- In a project receiving this handoff, read that project's instructions first,
  then follow the migration section below. Access the kit using the instructions
  there if it is not already available.

## Goal

A system an AI (possibly not yet inside a devcontainer, with access only to
`~/develop` and `~/.claude*`) can follow to create a devcontainer for a new
project: ask what the project is, scaffold it with the **latest releases**,
set up **Claude auth and history that survive rebuilds**, verify it, and
schedule out-of-date and security checks. Favor automation over manual steps.

## What the owner decided

- Personal use only: no publishing templates to a registry.
- Prefer industry-standard parts (official images, Dev Container Features,
  Dependabot) over homegrown ones, because maintainers keep them current.
- Stacks are **composable** (for example `go,ruby` or `rails,web`) and the AI
  asks what the project is first. Do not assume Ruby or Rails. First stacks:
  Go, Ruby, Ruby on Rails, HTML/CSS/JS (`web`).
- Node defaults to **LTS**; Rails defaults to **SQLite** (Postgres is a question).
- Dependencies go in the devcontainer, not the workspace. After a dependency
  change the AI informs the user, waits for the rebuild, then runs
  `check-dependencies.sh`.
- Scheduled checks: Dependabot plus a weekly workflow (version drift issue and a
  Trivy scan). No AI usage on a schedule.
- Projects are on GitHub.

## Claude auth and history (the problem this solves)

A devcontainer's own filesystem is deleted on every rebuild. A Docker named volume
survives rebuilds but was lost anyway: its name used `${devcontainerId}` (changes
with the folder path), and prunes delete unused volumes. Solution, already in the
templates: bind-mount a **host folder outside the repo**,
`~/.claude-devcontainers/<project>/` at `~/.claude` (it holds `.credentials.json`),
with `CLAUDE_CONFIG_DIR` set, and a read-only shared folder
`~/.ai-shared/` linked in for personal `CLAUDE.md` rules.
`initializeCommand` creates the folders on the host first (a bind mount fails when
the source is missing). `prompts/move-claude-config-to-host-bind-mount.md`
converts older projects.

## What exists

`README.md` (humans), `PROMPT.md` (the AI's steps), `stacks/*.json`,
`templates/`, `shared/` (personal AI rules and skills), `script/new-devcontainer`,
`script/update-devcontainer`, `script/install-shared`, `script/latest-versions`,
`script/test-generation`, `prompts/`.

## Validation status

See the update above for stack, generator, and GitHub workflow validation.
These checks do not replace testing the receiving project's own requirements.
The Postgres option has not been validated in a rebuilt devcontainer.

## Open decisions

1. ~~Debian or Ubuntu base.~~ **Settled 2026-11-24:** Debian everywhere. Ruby uses
   the official `ruby:<version>-slim-<codename>` image (the `rubylang/ruby` images
   are Ubuntu-only, and Ubuntu's `chromium` is a snap stub that fails in
   containers); other stacks use `debian:stable-slim`. The codename comes from
   `script/latest-versions`. Ubuntu is not supported unless the owner asks.
2. ~~Dogfooding.~~ Leave the kit without its own devcontainer for now.
3. ~~Add a test.~~ Added `script/test-generation`.

## Next steps

1. For a receiving project, compare its existing configuration with the kit as
   described below, and get the owner's approval before making migration changes.
2. Commit and push changes only with the owner's approval.

## Migrating an existing project (do not run the generator over it)

### Access the kit from the project devcontainer

If the project container cannot see the host's kit folder, clone the pushed kit
into a temporary directory **inside the container**. This gives the session the
scripts, stacks, and templates without mounting the host workspace or Claude
credentials. GitHub access and `git`, `python3`, and network access are needed.
Only pushed commits are available; confirm the clone's commit with the owner if
the host kit may have unpushed changes.

```bash
set -e
kit_root="$(mktemp -d /tmp/devcontainer-kit-migration.XXXXXX)"
git clone https://github.com/mattscilipoti/devcontainer-kit.git "$kit_root/kit"
git -C "$kit_root/kit" remote set-url --push origin no-push://read-only-reference
git -C "$kit_root/kit" rev-parse HEAD
printf 'Kit and reference scratch directory: %s\n' "$kit_root"
```

The invalid push URL prevents an accidental `git push` from this clone; it is a
reminder, not a security boundary. HTTPS may still require existing GitHub
authentication for a private repository; do not put credentials in the URL.

Keep the printed path for the session; shell variables may not persist between
tool calls. Read `AGENTS.md` and `README.md` in the clone, and use this copied
handoff's migration instructions if they are newer than the clone. Use the
clone's `script/new-devcontainer` and its `stacks/` and `templates/` for the
comparison below. Generate the reference into a new directory under the printed
scratch path, **not** into the existing project.

If HTTPS authentication or network access fails, stop and ask the owner to copy
the tracked kit files into a new scratch folder in the project workspace from
the host. For example, on the host (replace `<project>` with the actual host
path, and do not run this if the destination already exists):

```bash
set -euo pipefail
mkdir "<project>/.kit-migration-reference"
git -C ~/develop/devcontainer-kit archive HEAD |
  tar -x -C "<project>/.kit-migration-reference"
git -C ~/develop/devcontainer-kit rev-parse HEAD
```

This copies the host kit's committed files without its `.git` directory or
untracked files. The session can use `.kit-migration-reference` as the kit
directory and a separate scratch directory for the generated reference; neither
belongs in the project's commits. Remove the scratch folders when finished.
Do not copy or mount SSH keys, tokens, or host Claude credentials. If the session
cannot access `/tmp`, agree on a scratch location it can access. A host bind
mount would require a devcontainer change and rebuild, so prefer the temporary
clone or an owner-provided copy.

### Compare and migrate

1. Inspect the project's instructions and existing devcontainer, dependencies,
   tests, CI, and scheduled checks. Ask the owner to confirm the project's stack,
   database, runtime version constraints, browser tests, and Docker needs.
   Preserve existing work and do not assume Rails, Node, or a particular database.
2. Run `"<kit-dir>/script/update-devcontainer" --project-dir "<project>"` with the
   confirmed `--stacks` and `--name` for a report of what is out of date. It writes
   nothing without `--apply`, which rewrites only kit-owned files.
   Then, to read the whole reference, generate it in a new scratch directory, never
   over the project.
   Before showing or running a command, replace every placeholder with the
   confirmed project's actual values. Include only the optional flags that apply;
   see the cloned kit's `README.md` for supported options and defaults:

   ```bash
   "<kit-dir>/script/new-devcontainer" \
     --project-dir "<scratch-reference-dir>" \
     --stacks "<confirmed-stacks>" --name "<project-name>"
   ```

3. Compare the reference with the project. Identify project-specific tools,
   mounts, ports, startup commands, tests, and CI settings to preserve. Discuss
   runtime upgrades, compatibility constraints, and proposed replacements with
   the owner before changing anything.
4. After approval, make the agreed changes without overwriting unrelated project
   files. Preserve existing project-specific checks and CI, and merge applicable
   kit changes rather than replacing configuration blindly.
5. **Before the rebuild: find the old Claude state.** A project that already runs
   Claude Code has sign-in, chat history and memory in `~/.claude` (with
   `CLAUDE_CONFIG_DIR` set, `.claude.json` is in there too). The kit moves that to
   the host folder `~/.claude-devcontainers/<name>/`, which starts empty, so the old
   state has to be copied in after the rebuild. Skip this step only if the owner
   says there are no sessions worth keeping. Read `devcontainer.json` to see which
   case applies, and print any host commands for the owner to run **on the host**
   (you cannot reach it from the container):
   - **Named volume** at `~/.claude` (often named with `${devcontainerId}`). The
     rebuild removes the container but not the volume, and nothing writes to it
     after the rebuild, so there is no need to copy it first and no risk of a
     half-written `.claude.json`. Only record which volume it is, read-only:
     `docker volume ls | grep -i claude`. With several, pick the one whose
     `projects/` holds a directory named after this project's path, such as
     `-workspaces-<folder>`:
     `docker run --rm -v <vol>:/v:ro alpine ls /v/projects`.
     Write the volume name down, and tell the owner **not** to run
     `docker volume rm` or `docker volume prune` until step 7 passes: after the
     rebuild the old volume is unused, which is what a prune removes.
   - **Nothing mounted** (state lives only in the running container). A rebuild
     deletes it, so this is the last chance. With Claude idle, copy it out first:
     `docker cp <container>:/home/vscode/.claude/. ~/claude-backup-<name>/`, and
     check that `projects/` and `.claude.json` are there. Step 7 restores from this
     folder instead of a volume.
   - If the new config changes `workspaceFolder` or the folder name, Claude keys
     history by the workspace path (`-workspaces-<folder>`); note the old and new
     names for step 7.
6. After a dependency or devcontainer change, tell the owner to rebuild and
   **wait**. Tell them **not to open Claude in the rebuilt container yet**, because
   signing in would put new files in the empty folder. Once rebuilt, run the
   project's `check-dependencies.sh` inside the container, then the agreed project
   tests. Fix failures in configuration and repeat the rebuild-and-check cycle. Ask
   before pushing or changing GitHub settings.
7. **After the rebuild: restore the Claude state.** On the host, with no Claude
   session open in this project, copy the old state into the new folder. It stops
   if the folder is not empty:

   ```bash
   set -euo pipefail
   dest=~/.claude-devcontainers/<name>
   mkdir -p -m 700 "$dest"
   [ -z "$(ls -A "$dest")" ] || { echo "$dest is not empty; stop and ask"; exit 1; }
   # Volume case: a read-only copy, so the old volume stays as a fallback.
   docker run --rm -v <vol>:/v:ro -v "$dest":/out alpine cp -a /v/. /out/
   # Container-only case instead: cp -a ~/claude-backup-<name>/. "$dest"/
   ```

   If the workspace-path name changed (step 5), rename that directory under
   `"$dest/projects/"` to the new name. Then, in the container, `claude` should
   still be signed in, `ls ~/.claude/projects` should list the project, and
   `/resume` should show the old chats. If not, do not rebuild again: check that
   the mount target is `~/.claude`, that `CLAUDE_CONFIG_DIR` matches it, that the
   host folder is not empty, and the workspace-path directory name. The old
   volume (or backup folder) is still intact, so empty `"$dest"` and copy again.
   When the owner confirms the chats are back, they may remove the old volume
   (`docker volume rm <vol>`) or backup folder; you do not.
   The same kit-owned folders also hold the project's `gh` sign-in
   (`~/.gh-devcontainers/<name>/`); it has no earlier state to move, so run
   `gh auth login --with-token` once, rebuild, and confirm it persists.
