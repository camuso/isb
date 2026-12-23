# isb : Intelligent Subsystem Backport

Automated RHEL kernel subsystem backport tool.

`isb` cherry-picks upstream Linux kernel commits for a given
subsystem into a RHEL or CentOS Stream kernel tree. It discovers relevant
scope paths (source directories, headers, documentation, device-tree
bindings), finds the divergence point between upstream and RHEL, filters
out already-applied commits, and applies the remaining ones with
RHEL-compliant commit messages suitable for merge requests.

## Installation

```sh
git clone https://gitlab.cee.redhat.com/tcamuso/isb.git $HOME/isb
```

Add the cloned isb directory to a directory on your `$PATH` and add that
to ~/.bashrc.
```sh
export PATH="$PATH:$HOME/isb"
```

Install the man pages:
```sh
sudo cp ~/isb/isb.1 /usr/local/share/man/man1/
sudo cp ~/isb/isb-api-replacements.5 /usr/local/share/man/man5/
```

Invoke the man pages.

```sh
man isb
man 5 isb-api-replacements
```

## Usage

Run from inside a RHEL kernel git repository. On first invocation, an
interactive menu prompts for session parameters:
```sh
cd ~/kernels/centos-10
isb --dry-run
```
Subsequent runs reuse the saved session:
```sh
isb
```
Pick a single upstream commit:
```sh
isb pick a8aebe93a4938c0ca1941eeaae821738f869be3d
```
Reset to an earlier backport commit and resume from there:
```sh
isb reset abc123def456
```
Override a session value for one run:
```sh
isb --upstream-version v7.2
```
Get help on any command or option:
```sh
isb help                   # full summary
isb help pick              # details on the pick command
isb help conflict-policy   # details on conflict resolution options
isb help ailog             # details on AI conflict explanation
```
See `man isb` or `isb -h` for the full man page.

## Features
- **Automatic scope discovery** : given a subsystem path (e.g.
  `drivers/char/ipmi`), finds related source, headers, documentation,
  and device-tree binding paths.

- **Divergence detection** : determines which upstream commits are already
  present in the RHEL tree and skips them.

- **Conflict resolution** : four policies:
  - `ai` (Claude AI Rule) : Claude Code via EnMaaS resolves conflicts
    automatically, then presents a review menu (accept / redo in
    editor / skip) — **default** when `claude` and an EnMaaS API key
    are available
  - `patchpal` : launch the [patchpal](https://github.com/camuso/patchpal)
    GUI for interactive three-way merge (fallback default when a display
    is available but Claude/EnMaaS is not)
  - `edit` : open conflicted files in your editor
  - `abort` : stop on any in-scope conflict

- **Build testing** : after conflicts (or every commit / never — configurable),
  prepares the host-arch `.config` + `modules_prepare` when needed, then
  `make M=<subsystem>` in the toolbox. Failures are fail-closed so an
  unprepared tree cannot silently “pass.” Kconfig changes use a fuller
  mkmod-style validation.

- **Tree-wide commit handling** : out-of-scope files touched by tree-wide
  commits are automatically excluded.

- **Non-functional residual skip** : if conflict resolution leaves only
  comment/whitespace edits while upstream had real code changes, the
  commit is skipped (already present or unmergeable), not kept as a
  comment-only backport.

- **Fixes: seek** : after KEEP/OMIT classification, isb searches upstream
  for commits that `Fixes:` a KEEP hash (same idea as review tools).
  Out-of-scope dependents are still listed in `Omitted-fixes` / the MR
  (so review tools do not report Missing Fix) as
  `Omitted-fix: <12-char>: summary` plus a ≤80-col explanation:
  “Listed because its Fixes: trailer cites KEEP commit …; recorded
  here so review tools do not flag a Missing Fix. Not backported --
  does not touch \<subsystem\>.” In-scope dependents that Phase 2
  missed are added to KEEP.

- **Inapplicable omit** : before resolving conflicts, isb compares
  upstream functional +/- lines to RHEL ours/HEAD (and any clean staged
  merge). If nothing can land (no matching preimage, or additions
  already present), it omits to `Omitted-fixes` without calling AI/edit.
  The same check runs again after apply/resolve and after build for
  residual comment-only diffs. Unrelated AI/build-fix edits outside
  upstream-touched files do not keep the commit. AI build-fix keeps
  applying minimum fixes (including undoing the current commit's
  incompatible bits *and* repairing leftovers from earlier KEEP
  commits); once the tree builds with no upstream functional change
  left, isb omits with a clean `AI fix: …` explanation and amends any
  residual prior-commit repairs into HEAD so they are not lost on
  reset.

- **Skip recommendation** : the pre-resolve missing-prereq gate and
  post-conflict AI analysis both recommend SKIP when many prerequisites
  are missing or hunks are kept-as-RHEL / dropped. The heuristic always
  wins over a mistaken AI ACCEPT. Menus highlight **SKIP RECOMMENDED**
  and offer `s` to omit into `Omitted-fixes`.

- **Conflicts: only for real conflicts** : the `Conflicts:` stanza is
  written only when the cherry-pick actually conflicted with upstream.
  Clean applies (including Kconfig commits that run mkmod validation,
  or commits that only create a follow-up `redhat/configs` snippet)
  do not get a Conflicts stanza.

- **Resolved-by / Assisted-by** : when there *was* a conflict,
  non-interactive isb AI ends `Conflicts:` with
  `  Resolved-by: isb/enmaas` or `  Resolved-by: isb/enmaas/<model>`
  when an agent ran. Interactive patchpal uses `Assisted-by: patchpal`
  (not Resolved-by). Manual in-scope editor resolutions omit both.

- **New Kconfig detection** : Phase 3 parses each commit's Kconfig diff
  for newly added `config FOO` options. If `redhat/configs` has no
  matching `CONFIG_FOO` snippet, the keep entry is annotated and
  cherry-pick prompts to create
  `redhat/configs/common/generic/CONFIG_FOO` (using the Kconfig
  default, or an explicit y/n/m choice). After the upstream backport
  commit, snippets are committed as their own `redhat/configs:` patch
  (`Upstream status: RHEL-only`), describing only the new or disabled
  config option(s). Any commit that
  touches Kconfig (or creates a snippet) forces an mkmod-style
  validation: regenerate dist-configs, install the host-arch `.config`,
  run `prepare`/`modules_prepare`, then `make M=<subsystem>`.

- **Extensible API replacement rules** : upstream-to-RHEL API mappings
  (e.g. `kzalloc_obj` -> `kzalloc(sizeof(...), GFP_KERNEL)`,
  `devm_kzalloc_obj(dev, *p)` -> `devm_kzalloc(dev, sizeof(*p), GFP_KERNEL)`)
  filter commits that only introduce APIs missing from RHEL, and
  auto-fix build failures (rewriting every in-scope file that still
  calls the symbol). Rules live in `api-replacements.json` shipped with
  `isb`; users can add their own in `~/.config/isb/api-replacements.json`.

- **Session persistence** : per-backport parameters are saved to
  `.backport/session.json` and reused across runs with an interactive
  single-keypress menu.

- **User Config** : stable preferences live in
  `~/.config/isb/config.json` — conflict/build policy, editor, ailog,
  AI provider, API key path/env (never the raw secret), model
  preference lists, Signed-off-by, and Assisted-by. View with
  `isb status`, edit with `isb config` (or `C` from Parameters /
  session, or when prompted by `isb new`). For **Assisted-by** /
  **Signed-off-by** (`a` / `s` in Config): Enter keeps the current
  value; type `-` (or `none` / `clear`) to clear the field. Config
  menu `v` toggles **View resolutions** (on/off). Menu `r` cycles
  **Resolution view** (`ask` / `patchpal` / `before_after` /
  `hunks`). When View resolutions is on, every in-scope conflict
  resolution auto-opens a review in that style (or asks each time
  when set to `ask`), then Conflict Review (Accept / Redo / Skip):
  - **patchpal** — left=RHEL resolved, right=upstream (real sources,
    like patchpal)
  - **before_after** — left=pre-resolve (markers/HEAD), right=resolved
  - **hunks** — unified diffs of the actual changes (plain
    side-by-side; never a vimdiff of two `.diff` files)
  When View resolutions is **off**, isb summarily accepts the
  resolve and continues (same idea as a successful patchpal save),
  unless **SKIP RECOMMENDED** or residual conflict markers remain;
  reports/diffs are still written for later inspection. Conflict
  Review keys (when shown): Accept / Edit / Redo / Skip;
  `v` / `p` / `b` / `d` / `h` / `u` / `m` / `r`. Conflicted files
  are snapshotted for Redo. Backport progress is `isb progress`.

- **Resumable** : interrupted runs save progress and resume with
  `isb continue` (or plain `isb`). On resume — and after `isb reset` /
  interactive reset — you are offered a chance to review/edit
  `keep_commits.txt` before cherry-picking continues.

- **Automatic commit-graph** : on first run, isb writes a git commit-graph
  for both the RHEL and upstream repos if one doesn't exist, dramatically
  speeding up ancestry walks (cherry-pick, merge-base, log) on large repos.

- **Single-commit mode** : `isb pick HASH` cherry-picks one upstream commit
  with full conflict resolution and commit message formatting. Detects
  already-backported commits by searching the RHEL log for the upstream
  hash before cherry-picking.

- **Commit-file mode** : `isb file PATH` uses a KEEP list from a file
  (`hash [subject]` per line, same as `keep_commits.txt`), skips
  Phase 2/3 and both menus, and starts cherry-pick immediately from
  the saved session. Does not rewrite `PATH` when it is already
  `keep_commits.txt`.

- **Confirm KEEP list** : `isb confirm [PATH]` (or Parameters menu `v`)
  opens the KEEP/OMIT review after the list exists. Default path is
  session `keep_commits.txt`; missing default prompts for a path;
  a missing explicit path exits with a message.

- **Regen** : `isb regen` (or Parameters menu `p`) rewrites series
  messages via format-patch → `reset --hard` base → `git am`, then
  recreates `patches/`, `Omitted-fixes`, and `mr-description.txt`.
  Both entry points resolve the series base and refresh `Conflicts:`
  path classifications (e.g. `kept RHEL ...` wording) against each
  RHEL commit tree. `redhat/configs` commits keep
  `Upstream status: RHEL-only`.

- **Skip → omit_commits.txt** : user skips prompt for a reason; automatic
  isb/AI omits (inapplicable, already applied, etc.) record their reason.
  Both rewrite `omit_commits.txt` (and trim `keep_commits.txt`) immediately.

- **AI conflict explanation & build-fix** : `--ailog` (on by default) calls
  Claude Code via EnMaaS for two purposes:
  1. After every conflict resolution, generates a concise explanation of
     *why* the conflict occurred and *what* the resolution changed,
     appended to the commit message Conflicts stanza and the conflict
     report file.
  2. When a build fails and pattern-based auto-fix cannot resolve it,
     runs Claude Code to read the compiler errors, examine the
     failing source, apply minimal fixes, and rebuild : retrying up to
     3 times before falling back to the manual menu.
  Disable with `--no-ailog`.

- **Hunk-first missing prerequisites** : before resolving in-scope
  conflicts, isb parses `<<<<<<<` / `=======` / `>>>>>>>` hunks and
  blames the upstream parent for the **theirs** lines in each hunk
  (not whole-file post-resolve blame). Commits are ranked by how many
  conflict lines they own. Caps: 50 blame lines per hunk,
  30 distinct commits checked against RHEL history. Excess candidates
  are reported as unchecked — never shown as fake “missing” entries.
  If missing commits are found, isb notifies with options (continue
  resolve anyway / skip / menu / quit) instead of hard-exiting. When a
  single missing commit owns most of a file’s conflict lines, the UI
  marks it **likely blocked**. Per-hunk rankings are fed to Claude AI
  Rule resolve and `--ailog` explanation prompts.

- **Reviewer-style conflict notes** : the Conflicts stanza in commit
  messages produces descriptions reviewers expect:
  - Dropped architecture hunks named explicitly
    (e.g. `dropped loongarch, riscv hunks`)
  - API renames detected from the diff
    (e.g. `rdmsrl->rdmsrq; in kvm_init()`)
  - Missing prerequisites grouped by series when they share keywords
  - Known upstream-only APIs flagged via `api-replacements.json`
  - Function names and change characterization
    (e.g. `kept RHEL return value capture`)
  - Ends with `  Resolved-by: isb/enmaas[/<model>]` for non-interactive
    isb AI; interactive patchpal gets `Assisted-by: patchpal` instead

- **Commit review with omit toggle** : the interactive commit review
  page (`v` hotkey) shows previously omitted commits with a ✘ mark.
  Toggle any entry by number to restore it to the keep list.

- **Commit exclusion** : `--skip HASH ...` excludes specific commits
  by hash prefix. User-skipped commits (from `--skip`, patchpal, or
  the review menu) are persisted across resets, so resetting to zero
  and replaying will still skip them. Restore via the commit review page.

- **Graceful patchpal exit** : closing patchpal without saving presents
  Retry / Skip / Quit instead of killing the session. Skipped commits
  appear in the commit review page for later restoration.

- **Dry-run mode** : `--dry-run` classifies and lists upstream commits
  without applying anything.

- **Built-in help** : `isb help` shows a summary of all commands and
  options; `isb help <topic>` gives detailed help for any command or
  option (e.g. `isb help conflict-policy`).

## Requirements
- Python 3.12+

- Git

- A RHEL or CentOS Stream kernel repository

- An upstream Linux kernel repository

- [toolbox](https://containertoolbx.org/) (required for build testing
  if not building natively, e.g. host OS differs from RHEL target).
  See **Toolbox path rules** below.

- [patchpal](https://github.com/camuso/patchpal) (optional, for GUI
  conflict resolution; requires X11/Wayland display)

- [Claude Code](https://code.claude.com/) CLI (`claude`) + an EnMaaS
  API key (optional, for AI conflict explanation via `--ailog`, Claude
  AI Rule conflict resolution via `--conflict-policy ai`, and AI
  build-fix)

### Toolbox path rules

Toolbox bind-mounts `$HOME` into the container. Host paths outside
`$HOME` are reached via `/run/host<abspath>` (the host root mount).
isb resolves the RHEL repo with `realpath` and syncs `PWD` to that
path before every `toolbox run`, because toolbox follows `PWD`, not
the process cwd.

| Repo location (after realpath) | How isb runs builds |
| --- | --- |
| Under `$HOME` (including entry via a symlink such as `/work` → `~/work`) | `toolbox run` with cwd/`PWD` set to the realpath under `$HOME` |
| Outside `$HOME` (e.g. `/data/...`) | `toolbox run` + `cd /run/host<realpath>` inside the container |

Custom toolboxes without a `/run/host` mount, or paths the container
cannot see, are not supported — bind-mount the tree explicitly or keep
the repo under `$HOME`. Path/mount failures are treated as infrastructure
errors (AI build-fix is skipped).

## Setting up EnMaaS + Claude Code

AI-assisted features require the Claude Code CLI (`claude`) and an
EnMaaS API key (P&GE Model-as-a-Service). Without them, isb falls back
to heuristic conflict notes / editor / patchpal.

### Where to store the EnMaaS key

There is **no single mandatory location**. isb accepts any of the
following (first match wins):

1. **Environment variable** — `ENMAAS_API_KEY`, or
   `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_API_KEY` (also honored by Claude
   Code). Config may rename the preferred env via `ai_api_key_env`.
2. **Configured key file** — path in `~/.config/isb/config.json` as
   `ai_api_key_file` (set via Config → `k`). Example:
   `~/.config/api-keys/enmaas` with mode `0600` (directory `0700`).

The secret is **never** written into `config.json`. Storing a personal
key under `~/.config` with `chmod 600` is the expected baseline; you may
also keep the canonical copy in Bitwarden (or another vault) and export
or write the file when needed.

**Easiest path:** in the isb Parameters menu press `C` → `k` → paste the
key. isb prompts for the key file path (example
`~/.config/api-keys/enmaas`), writes the file with mode `0600`, and
records only that path in `config.json`.

Manual setup:

1. Install the Claude Code CLI (e.g. Anthropic’s installer or
   `claude-code` package). isb finds `claude` on `$PATH`, or in
   `~/.local/bin` / `~/bin`, or via `$CLAUDE_CLI`.
2. Create an EnMaaS API key from the EnMaaS / P&GE tooling portal
   (see the EnMaaS page on The Source).
3. Either paste via Config (`C` → `k`), or write a key file:
   ```sh
   mkdir -p -m 700 ~/.config/api-keys
   read -sp "EnMaaS API key: " key && \
     printf '%s\n' "$key" > ~/.config/api-keys/enmaas
   chmod 600 ~/.config/api-keys/enmaas
   ```

### Exporting environment variables

isb can read the key from the file above **or** from the environment.
Claude Code also expects Anthropic-compatible vars and the EnMaaS
gateway URL. For the **current shell**:
```sh
export ENMAAS_API_KEY="$(cat ~/.config/api-keys/enmaas)"
export ANTHROPIC_AUTH_TOKEN="$ENMAAS_API_KEY"
export ANTHROPIC_API_KEY="$ENMAAS_API_KEY"
export ANTHROPIC_BASE_URL="https://api.enmaas.devshift.net"
```

To persist across logins, append the same lines to `~/.bashrc` (or a
file you `source` from it). Prefer the key **file** plus these exports
only when you want Claude Code / other CLIs to see the token without
reading the file themselves. Do not commit the key or put it in a
shared dotfiles repo.

| Variable | Role |
|----------|------|
| `ENMAAS_API_KEY` | Preferred by isb |
| `ANTHROPIC_AUTH_TOKEN` | Claude Code auth token |
| `ANTHROPIC_API_KEY` | Alternate Anthropic-compatible key name |
| `ANTHROPIC_BASE_URL` | EnMaaS gateway (`https://api.enmaas.devshift.net`) |

Model preference lists (analysis vs fix) are edited in Config (`m` / `f`).
isb picks the first listed model present in EnMaaS `/v1/models` when
reachable, otherwise the first configured preference (Opus for analysis,
Sonnet for fix by default).

## License
Copyright (c) Tony Camuso <tcamuso@redhat.com>
