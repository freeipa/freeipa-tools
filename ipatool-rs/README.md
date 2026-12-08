# ipatool

A Rust port of the FreeIPA development workflow tool.  It automates the
repetitive parts of reviewing and landing patches: fetching patches, applying
them, pushing upstream, updating issue trackers (Pagure, Forgejo, Jira),
managing pull requests (GitHub and Forgejo), and generating release notes.

## Building

Make sure you've installed non-Rust dependencies:
```sh
dnf install sqlite-devel
```

```sh
cargo build --release
# binary at target/release/ipatool
```

## Building RPMs

The `contrib/packages/` directory contains a full RPM packaging setup for
Fedora.  ipatool is not published to crates.io; all Rust dependencies are
vendored into a tarball for offline builds.

```sh
cd contrib/packages

# Create source and vendor tarballs (vendor needs network)
make sources

# Validate metadata and generate ipatool.spec from the template
make spec

# Build an SRPM (no ~/rpmbuild needed)
make srpm

# Rebuild in a clean mock chroot
make mock

# Submit to COPR
make copr-build COPR=@mygroup/ipatool
```

Override `GIT_REF` to build from a specific commit or tag:

```sh
make sources GIT_REF=v0.1.0
```

The spec template (`ipatool.spec.in`) and `rust2rpm.toml` must be kept in
sync.  `rust2rpm.toml` is validated automatically before every spec/SRPM
build.  See `make help` for all available targets.

## Configuration

On first run, generate a commented sample configuration:

```
ipatool sample-config > ~/.ipa/toolconf.yaml
```

The default config path is `~/.ipa/toolconf.yaml`.  Override it with
`--config <path>`.

### Full configuration reference

```yaml
# ── Git repository ────────────────────────────────────────────────────────────

# Absolute path to the local checkout used for applying patches and pushing.
clean-repo-path: ~/dev/freeipa-clean

# Name of the upstream git remote (default: origin).
remote: origin

# Directory where downloaded patch files are stored temporarily.
patchdir: ~/patches/to-apply

# ── URL templates ─────────────────────────────────────────────────────────────

# Base URL for Pagure/Forgejo issues.  The issue number is appended.
ticket-url: https://codeberg.org/freeipa/freeipa/issues/

# Base URL for upstream commit links included in comments.
commit-url: https://codeberg.org/freeipa/freeipa/commit/

# Base URL for Bugzilla bugs (appended with bug ID).
bugzilla-bug-url: https://bugzilla.redhat.com/show_bug.cgi?id=

# Base URL for Jira tickets (appended with key).  The server URL is derived
# automatically from the path prefix before "/browse/".
jira-ticket-url: https://issues.redhat.com/browse/RHEL-

# ── Pagure (legacy issue tracker) ───────────────────────────────────────────
# Use either Pagure or Forgejo — not both.

# pagure-repository: freeipa
# Create at https://pagure.io/<repo>/settings#apikeys
# Required permissions: assign/change status/comment/create/subscribe/update
# issues; create issues; update custom fields; update milestone.
# pagure-token: "0123456789abcdef0123456789abcdef01234567"

# ── Forgejo (primary issue tracker) ──────────────────────────────────────

forgejo-url: https://forgejo.example.com
forgejo-repo: owner/repository
# Create at https://codeberg.org/user/settings/applications
# Required permissions: issue read/write, repository read/write
forgejo-token: "0123456789abcdef0123456789abcdef01234567"

# ── Issue tracker operations ──────────────────────────────────────────────────
# Values: yes | no | ask  (ask = prompt interactively each time)

update-issue: ask   # post a push-summary comment on the issue
close-issue:  ask   # close the issue after a successful push

# ── Jira (secondary tracker) ──────────────────────────────────────────────────
# Jira ticket keys are read from the 'rhbz' custom field of Pagure/Forgejo
# issues and matched against jira-ticket-url above.

# Atlassian Cloud API tokens use Basic auth with your account email:
# jira-user: user@example.com
# jira-token: "your-api-token"
# Jira Data Center PATs use Bearer auth; omit jira-user:
# jira-token: "your-personal-access-token"
# update-jira: ask   # post commit-info comment on the Jira issue
# close-jira:  no    # transition Jira issue (yes/no/ask)
# jira-close-transition: Fixed   # transition name to use when closing

# ── Bugzilla (clone source/target) ────────────────────────────────────────────
# Only needed to clone bugs with `ipatool clone`; the REST API lives at
# <bugzilla-url>/restapi/v1 and needs a key from userprefs.cgi?tab=apikey.
# bugzilla-url: https://bugzilla.redhat.com
# bugzilla-api-key: "YOUR_BUGZILLA_API_KEY_HERE"
# Defaults for bugs created by `ipatool clone --to bugzilla`:
# bugzilla-product: Red Hat Enterprise Linux
# bugzilla-component:

# Issue type used for `ipatool clone --to jira` (default: Bug)
# jira-issuetype: Bug

# ── GitHub pull requests ──────────────────────────────────────────────────────
# Required token scopes: repo, admin:org, user:email, read:user

gh-token: "0123456789abcdef0123456789abcdef01234567"
gh-repo: "freeipa/freeipa"
# Remote name in your local git checkout that points to your personal fork.
# Used when creating backport pull requests.
gh-fork-remote: "mygh"

# ── git am command ────────────────────────────────────────────────────────────
# Argv list used by the 'am' subcommand to apply patches on a remote machine.

am-command: ["ssh", "ipa-devel-vm.local", "cd ~/freeipa/ ; git am -3"]

# ── Username mapping ──────────────────────────────────────────────────────────
# Maps Pagure/Forgejo logins to the "Name <email>" format used in
# "Reviewed-By:" git trailers.

trac-username-map:
    abbra: Alexander Bokovoy <abokovoy@redhat.com>

# ── Local cache database ──────────────────────────────────────────────────────
# SQLite database used for offline mode (default shown).

db-path: ~/.ipa/ipatool-cache.db

# ── Issue tracker migration (e.g. pagure → Codeberg) ─────────────────────────
# When ticket-url has been updated to the new tracker but existing commits still
# contain the old URL prefix, set legacy-ticket-url.  Issue numbers found via
# this prefix are treated exactly like those found via ticket-url.

# legacy-ticket-url: "https://pagure.io/freeipa/issue/"

# If the migration did not preserve issue numbers, map old numbers to new ones.
# Unmapped numbers pass through unchanged.

# issue-number-map:
#   9000: 1234   # pagure #9000 → Codeberg #1234
#   8999: 1233

# When true, legacy-ticket-url references in commit messages are replaced with
# ticket-url before git-am writes them into history on push/backport.
# Defaults to false (old pagure URLs are preserved in the commit log).

# rewrite-ticket-urls: false

# ── Comment-based custom fields (Forgejo and GitHub) ─────────────────────────
# Neither Forgejo/Codeberg nor GitHub have issue custom fields.  ipatool
# derives the 'reviewer' and 'rhbz' values from the issue body and comments
# instead.  Set a prefix to avoid false matches in normal prose.

# forgejo-comment-field-prefix: "ipatool:"
# github-comment-field-prefix: "ipatool:"

# ── Named profiles ────────────────────────────────────────────────────────────
# A profile overrides selected top-level fields and sets the PR source and
# issue tracker.  Activate with --profile <name>.
#
# pr-source     : github | forgejo | pagure  (default: github; pagure not yet implemented)
# issue-tracker : pagure | forgejo | github  (default: pagure)
#
# Any connection field (gh-*, pagure-*, forgejo-*, ticket-url, commit-url,
# db-path) can be overridden per-profile; unset fields inherit the top-level
# value.

profiles:
  # explicit default — same as omitting --profile
  default:
    pr-source: github
    issue-tracker: pagure

  # (1) GitHub PRs + Codeberg issues
  gh-cb-issues:
    pr-source: github
    issue-tracker: forgejo
    forgejo-url: https://codeberg.org
    forgejo-repo: myuser/freeipa
    forgejo-token: "YOUR_CODEBERG_TOKEN_HERE"
    ticket-url: https://codeberg.org/myuser/freeipa/issues/

  # (2) Codeberg PRs + Codeberg issues
  codeberg:
    pr-source: forgejo
    issue-tracker: forgejo
    forgejo-url: https://codeberg.org
    forgejo-repo: myuser/freeipa
    forgejo-token: "YOUR_CODEBERG_TOKEN_HERE"
    ticket-url: https://codeberg.org/myuser/freeipa/issues/

  # (3) Codeberg PRs + Pagure issues
  cb-pagure:
    pr-source: forgejo
    issue-tracker: pagure
    forgejo-url: https://codeberg.org
    forgejo-repo: myuser/freeipa
    forgejo-token: "YOUR_CODEBERG_TOKEN_HERE"

  # (4) GitHub PRs + GitHub issues
  gh-issues:
    pr-source: github
    issue-tracker: github

  # (5) Codeberg PRs + Codeberg issues, with pagure legacy URL support
  #     (commits written against pagure are still recognised)
  codeberg-migrated:
    pr-source: forgejo
    issue-tracker: forgejo
    forgejo-url: https://codeberg.org
    forgejo-repo: freeipa/freeipa
    forgejo-token: "YOUR_CODEBERG_TOKEN_HERE"
    ticket-url: https://codeberg.org/freeipa/freeipa/issues/
    legacy-ticket-url: "https://pagure.io/freeipa/issue/"
```

### Named profiles

The `profiles:` section lets you switch the PR source and issue tracker without
maintaining separate config files.

```
ipatool --profile codeberg tui         # Codeberg PRs, Codeberg issues
ipatool --profile cb-pagure pr-list    # Codeberg PRs, Pagure issues
ipatool --profile gh-issues pr-list    # GitHub PRs, GitHub issues (no Pagure)
```

**Supported combinations**

| Profile example | PR source | Issue tracker | Notes |
|-----------------|-----------|---------------|-------|
| `default` (no flag) | GitHub | Pagure | Original workflow |
| `gh-cb-issues` | GitHub | Codeberg | PRs stay on GitHub, bugs on Codeberg |
| `codeberg` | Codeberg | Codeberg | Full Codeberg / Forgejo workflow |
| `cb-pagure` | Codeberg | Pagure | Codeberg PRs, Pagure issue tracker |
| `gh-issues` | GitHub | GitHub Issues | No Pagure/Forgejo needed |
| `codeberg-migrated` | Codeberg | Codeberg | Codeberg workflow; old pagure commit URLs still recognised |

**Profile fields**

| Field | Values | Description |
|-------|--------|-------------|
| `pr-source` | `github`, `forgejo`, `pagure` | Where pull requests are fetched from (`pagure` is accepted but not yet implemented) |
| `issue-tracker` | `pagure`, `forgejo`, `github` | Which tracker holds linked tickets |
| `gh-token`, `gh-repo`, `gh-fork-remote` | strings | Override GitHub settings |
| `pagure-repository`, `pagure-token` | strings | Override Pagure settings |
| `forgejo-url`, `forgejo-repo`, `forgejo-token` | strings | Override Forgejo/Codeberg settings |
| `ticket-url`, `commit-url`, `db-path` | strings | Override URL templates and cache path |
| `legacy-ticket-url` | string | Old ticket URL prefix to recognise in existing commits (migration) |
| `forgejo-comment-field-prefix` | string | Prefix for custom-field lines in Forgejo issue comments |
| `github-comment-field-prefix` | string | Prefix for custom-field lines in GitHub issue bodies/comments |

Profile field values replace their top-level counterparts when the profile is
active; omitted fields fall through to the top-level values.

When `--profile` is omitted, `pr-source` defaults to `github` and
`issue-tracker` defaults to `pagure`.

**Per-profile cache isolation**

The local SQLite cache is namespaced by profile name.  Running
`cache-update` or the TUI under `--profile codeberg` populates a completely
separate cache from the default (no `--profile`) session, even if both
profiles happen to use the same forge.  This means:

- `ipatool cache-update` — populates the default profile's cache.
- `ipatool --profile codeberg cache-update` — populates the `codeberg`
  profile's cache; does not affect the default cache.
- `ipatool --offline tui` will not see PRs cached under `--profile codeberg`,
  and vice versa.

On the first run after upgrading from a version that did not support
per-profile caching the old cache tables are dropped and recreated
automatically.  Run `cache-update` again to repopulate.

**Notes on Forgejo/Codeberg PR support**

When `pr-source: forgejo` is active:
- PRs are listed, browsed, ACKed, and rejected using the Forgejo API.
- Labels are managed by name; missing labels are created automatically.
- Inline review comments fall back to regular issue comments (Forgejo's review API differs from GitHub's).
- Patch download for `pr-push` uses the Forgejo web endpoint `{base-url}/{owner}/{repo}/commit/{sha}.patch`.

When `issue-tracker: github` is active:
- Issue operations (comment, close) use the GitHub Issues API.
- GitHub Issues have no `reviewer` or `rhbz` custom fields; ipatool reads them from issue bodies and comments (see [Comment-based custom fields](#comment-based-custom-fields)).

## Global flags

These flags apply to every subcommand.

| Flag | Default | Description |
|------|---------|-------------|
| `--config <path>` | `~/.ipa/toolconf.yaml` | Configuration file |
| `--profile <name>` | — | Named profile from the `profiles:` config section |
| `-v` / `-vv` / `-vvv` | off | Increase verbosity |
| `-n`, `--dry-run` | off | Skip actual git push (still applies patches locally) |
| `--no-reviewer` | off | Omit the `Reviewed-By:` trailer |
| `--no-fetch` | off | Skip `git fetch` before applying patches |
| `--no-pagure` | off | Disable all Pagure API calls |
| `--no-forgejo` | off | Disable all Forgejo API calls |
| `--no-jira` | off | Disable all Jira API calls |
| `--no-bugzilla` | off | Disable all Bugzilla API calls |
| `--color <mode>` | `auto` | Terminal color: `auto`, `always`, `never` |
| `--offline` | off | Use local cache; queue mutations for later sync |

---

## Subcommands

### `sample-config`

Print a fully commented sample configuration file to stdout.

```
ipatool sample-config
ipatool sample-config > ~/.ipa/toolconf.yaml
```

---

### `push`

Apply one or more patch files (or directories of patch files) to the local
clean repository and push them upstream.  For each branch the reviewer trailer
is added, the patch is applied with `git am`, and pushed via `git push`.

Ticket numbers are extracted from commit messages by scanning for both
`ticket-url` and `legacy-ticket-url` patterns.  When `issue-number-map` is
configured, extracted numbers are translated before any tracker API call is
made.  When `rewrite-ticket-urls` is `true`, legacy URLs in commit messages
are replaced with the current `ticket-url` before `git am` writes them into
the target branch.

After a successful push, ipatool can optionally:
- post a comment on the linked Pagure/Forgejo/GitHub issue,
- close that issue (skipped when backport branches are also being pushed),
- post a comment on the linked Jira issue,
- transition that Jira issue.

Interactive prompts are controlled by `update-issue`, `close-issue`,
`update-jira`, and `close-jira` in the config.  Each accepts `yes` (always do
it), `no` (never), or `ask` (prompt interactively each time).

```
ipatool push -b master -r abbra ~/patches/0001-fix-something.patch
ipatool push -b master -b ipa-4-12 -r abbra ~/patches/
ipatool push --dry-run -b master -r abbra ~/patches/0001-fix.patch
```

**Flags**

| Flag | Description |
|------|-------------|
| `-b`, `--branch <branch>` | Target branch (repeatable; inferred from ticket milestone if omitted) |
| `-r`, `--reviewer <name>` | Reviewer login or full name (repeatable) |

Reviewer names are resolved against `git shortlog` of the upstream branch.
Partial matches work (e.g. `abbra` → `Alexander Bokovoy <abokovoy@redhat.com>`).
The `trac-username-map` config key provides explicit overrides.

---

### `start-review`

**Note:** This command is not yet implemented and will exit with an error.
Use the `am` subcommand to apply patches to a development VM, and set the
reviewer manually via the issue tracker.

Set yourself as the reviewer on one or more Pagure/Forgejo tickets and
optionally apply the patches to a development VM.

```
ipatool start-review -t 8309 ~/patches/0001-fix.patch
ipatool start-review --am -t 8309 -t 8310 ~/patches/
ipatool start-review --force -t 8309   # re-assign even if already set
```

**Flags**

| Flag | Description |
|------|-------------|
| `-t`, `--ticket <num>` | Issue number (repeatable) |
| `-f`, `--force` | Re-assign reviewer even if the field is already set |
| `--am` | Also apply patches via `am-command` (like running `ipatool am`) |

---

### `am`

Apply patches to the remote development tree using the `am-command` from the
config.  Typically this SSH's into a dev VM and runs `git am -3`.

```
ipatool am ~/patches/0001-fix.patch
ipatool am ~/patches/
```

**Arguments:** one or more patch files or directories.

---

### `pr-list`

List pull requests (from GitHub or Forgejo, depending on the active profile)
with optional state and label filters.  After
listing, also scans the last 100 recently-updated PRs for common mistakes
(merged without `pushed` label, pushed without `ack` label).

Results are also written to the local SQLite cache so the TUI and offline mode
have fresh data without a separate `cache-update` run.

```
ipatool pr-list                       # open PRs
ipatool pr-list -s closed             # closed PRs
ipatool pr-list -s all -l ack         # all PRs labelled 'ack'
ipatool pr-list -s all -l -rejected   # all PRs NOT labelled 'rejected'
```

Output columns (tab-separated): `number  title  labels  URL  CI-statuses`

**Flags**

| Flag | Description |
|------|-------------|
| `-s`, `--state <state>` | Filter by state: `open`, `closed`, `all`. Prefix with `-` to exclude. Repeatable. |
| `-l`, `--label <label>` | Filter by label name. Prefix with `-` to exclude. Repeatable. |

---

### `pr-ack`

Add the `ack` label to a PR and optionally post a comment.  Fails if the PR
is already closed or has the `rejected` label.

```
ipatool pr-ack 8309
ipatool pr-ack 8309 -c "LGTM, thanks"
ipatool --offline pr-ack 8309 -c "LGTM"   # queued for later sync
```

**Arguments:** `<pr_id>` (required)

**Flags**

| Flag | Description |
|------|-------------|
| `-c`, `--comment <text>` | Comment text (optional) |

In offline mode (`--offline`) the action is queued in the local database and
applied when connectivity is restored via `queue-submit` or the TUI `s` key.

---

### `pr-reject`

Add the `rejected` label, remove `ack` if present, post a mandatory comment,
and close the PR.

```
ipatool pr-reject 8309 -c "Needs rebase on top of master"
ipatool --offline pr-reject 8309 -c "Needs rebase"   # queued
```

**Arguments:** `<pr_id>` (required)

**Flags**

| Flag | Description |
|------|-------------|
| `-c`, `--comment <text>` | Rejection reason (required) |

---

### `pr-push`

Full push pipeline for a PR (GitHub or Forgejo):

1. Validates the PR (not closed, ACKed, not rejected, not already pushed,
   mergeable, CI passed with no pending jobs).
2. Downloads commits as patch files into `patchdir`.
3. Runs the `push` pipeline (apply + push to `base` branch of the PR).
4. Adds the `pushed` label, posts a push-summary comment, and closes the PR.
5. Optionally creates backport PRs (auto-ACKed, CI-pending).

```
ipatool pr-push 8309 -r abbra
ipatool pr-push 8309 -r abbra -B ipa-4-12
ipatool pr-push 8309 -r abbra --autobackport   # use labels like 'ipa-4-12'
ipatool pr-push 8309 -r abbra --fixed https://pagure.io/freeipa/issue/9000 --fixed https://example.com/issues/42
```

**Arguments:** `<pr_id>` (required)

**Flags**

| Flag | Description |
|------|-------------|
| `-r`, `--reviewer <name>` | Reviewer name (repeatable) |
| `--fixed <url>` | Add a `Fixed: <url>` trailer to every PR commit (repeatable) |
| `-B`, `--backport <branch>` | Backport target branch (repeatable) |
| `--autobackport` | Auto-detect backport branches from PR labels matching `ipa-N-N` |

The optional issue URLs are added to each commit applied to the PR's base branch,
before any `Reviewed-By:` trailers, including when `--no-reviewer` is set. URLs
matching the configured current or legacy ticket prefix are also processed like
ticket references already in the patches: they can select reviewers and trigger
the configured issue updates or closure. The TUI push dialog accepts the same
URLs as a comma-separated list. Generated backport PRs use the original PR
patches and do not receive these trailers.

---

### `backport`

Backport the patches from an already-ACKed PR to one or more older branches.
Downloads the PR commits as patches, applies them to each branch, pushes to
the personal fork remote, and opens a new auto-ACKed PR against the target
branch.

```
ipatool backport 8309 -b ipa-4-12
ipatool backport 8309 -b ipa-4-12 -b ipa-4-11
```

**Arguments:** `<pr_id>` (required)

**Flags**

| Flag | Description |
|------|-------------|
| `-b`, `--branch <branch>` | Target branch (required, repeatable) |

If patch application fails for a branch, a warning is printed and the tool
continues with the remaining branches.

---

### `clone`

Create an issue in one tracker as a copy of an issue in another — the usual
flow is a Bugzilla bug → a Jira ticket, but every configured tracker can be a
source or a target (Pagure, Forgejo/Codeberg, GitHub Issues, Bugzilla, Jira).
The new issue gets the source title, a `Cloned from: <source URL>` header, the
source description, and optionally the last N source comments.

```
ipatool clone bugzilla:123456 --to jira              # RHBZ → Jira (project from jira-ticket-url)
ipatool clone jira:RHEL-99 --to bugzilla -c 3 -y     # Jira → Bugzilla, copy 3 comments
ipatool clone https://issues.redhat.com/browse/RHEL-99 --to gh -n   # URL source, dry run
ipatool clone jira:25091 --to bugzilla               # Jira number in configured project (RHEL-25091)
ipatool clone 42 --to jira                           # bare number = configured issue-tracker
```

**Arguments:** `<issue>` (required) — one of

| Form | Example | Meaning |
|------|---------|---------|
| `<tracker>:<id>` | `bugzilla:123456`, `bz:1`, `rhbz:1`, `jira:RHEL-99`, `gh:42`, `github:42`, `codeberg:42`, `forgejo:42`, `pagure:42` | explicit tracker |
| URL | `https://bugzilla.redhat.com/show_bug.cgi?id=123456` | classified against the configured `ticket-url` / `bugzilla-bug-url` / `jira-ticket-url` templates |
| bare number | `123456` | the tracker selected by `issue-tracker` (or `--profile`) |

For `jira:<number>`, the number is an issue number in the project configured
by `jira-ticket-url`, not Jira's internal numeric ID. Use `jira:<PROJECT>-<number>`
to select another project.

**Flags**

| Flag | Description |
|------|-------------|
| `-t`, `--to <tracker>` | Target: `jira`, `bugzilla`/`bz`, `pagure`, `forgejo`/`codeberg`, `github`/`gh` (required) |
| `-c`, `--comments <N>` | Append the last N comments of the source to the new body (default 0) |
| `-T`, `--title <text>` | Override the title of the created issue |
| `-y`, `--yes` | Create without asking |

The target must be configured: Jira needs `jira-token` plus a `jira-ticket-url`
of the form `…/browse/<PROJECT>-` (the project key is derived from it; the
issue type comes from `jira-issuetype`, default `Bug`). Atlassian Cloud API
tokens also need `jira-user` set to the account email; Jira Data Center PATs
use Bearer auth and do not need `jira-user`. Bugzilla needs `bugzilla-url`,
`bugzilla-api-key` and `bugzilla-product`; the other trackers need their usual
tokens. `--no-bugzilla` / `--no-jira` / etc. disable a backend for the run.
`--dry-run` prints the rendered body without creating anything. A source and
target from the same tracker are rejected.


---

### `tui`

Interactive terminal UI for browsing, reviewing, and acting on pull requests
(GitHub or Forgejo).  The TUI remains open between operations — after a push
or backport it returns you to the PR list showing the updated state.

```
ipatool tui                  # open PRs (default)
ipatool tui --state closed
ipatool tui --state all
ipatool --offline tui        # use cached data (no network)
```

**Flags**

| Flag | Default | Description |
|------|---------|-------------|
| `--state` | `open` | Which PRs to load: `open`, `closed`, `all` |

#### Startup behaviour

- **Online, no cache:** a loading spinner is shown while PRs are fetched from
  the forge.
- **Online, cache available:** cached PRs are displayed immediately so the TUI
  is interactive at once.  A background thread fetches fresh data and swaps the
  list in silently when it arrives.  On network error the cached view stays and
  the user can press `r` to retry.
- **Offline:** PRs and full detail data (CI status, comments, changed files) are
  served entirely from the local SQLite cache populated by `cache-update` or
  previous online sessions.

#### Layout

```
  a:ACK  x:Reject  c:Review  b:Browser  r:Refresh  q:Quit  Tab:Focus  j/↓:Down  k/↑:Up  d/u:Scroll  i:Inspect  C:Clone  Enter:Actions
┌── 47 PRs ────────────────────┐┌── Details ──────────────────────────────────┐
│ #8309 ○ Fix LDAP timeout  …  ││ PR #8309: Fix LDAP connection timeout        │
│ #8308 ○ Add KDC support   …  ││                                              │
│ #8307 ✓ Refactor tests [ack] ││ URL:    https://github.com/…/pull/8309       │
│ #8306 ✗ Old fix [rejected]   ││ State:  open  |  Author: @contributor        │
│ …                            ││ Labels: needs-rebase                         │
│                              ││ Base:   master                               │
│                              ││                                              │
│                              ││ CI Status:                                   │
│                              ││   ✓ ci/freeipa  [i:inspect]                  │
│                              ││   ✗ ci/lint     [i:inspect]                  │
│                              ││                                              │
│                              ││ Changed files (3 files, +42 / -7):           │
│                              ││   M  ipaserver/plugins/ldap2.py  (+38 / -5)  │
│                              ││                                              │
│                              ││ Description:                                 │
│                              ││   Fix the LDAP connection timeout by …       │
│                              ││                                              │
│                              ││ Comments (2):                                │
│                              ││ @reviewer [2024-03-01]:                      │
│                              ││   LGTM, one nit below                        │
│                              ││ ────────────────────────────────────────     │
│                              ││ @author [2024-03-02]:                        │
│                              ││   Thanks, fixed in the next revision         │
└──────────────────────────────┘└─────────────────────────────────────────────┘
```

The active pane's title is highlighted in **cyan**; the inactive pane's title
is plain.  Press `Tab` to toggle focus between the two panes.

When the detail pane has focus, the help bar shows `[Detail]` in cyan and
`j`/`↓`/`k`/`↑` scroll the detail pane instead of moving the PR selection:

```
  [Detail]  a:ACK  x:Reject  …  Tab:Focus  j/↓:Scroll  k/↑:Scroll  d/u:Scroll
```

In offline mode the help bar shows instead:
```
[OFFLINE | 3 queued | s:Sync]  a:ACK  x:Reject  …
```
The offline tag is shown in yellow.

The left pane colour-codes PRs: green = acked, red = rejected/closed,
default = pending.  The right pane refreshes in the background as you move
between PRs.  The right pane shows the full PR description and all issue
comments, both rendered as Markdown (blockquotes, code blocks, bold/italic,
links, lists).  Comments are separated by a horizontal rule; the author/date
header is flush-left and the body is indented by two spaces.  Use `d`/`u` or
`Tab` then `j`/`k` to scroll the detail pane without changing the selected PR.

Completed CI jobs that have a stored result URL show a dim `[i:inspect]` hint
next to their status line.  Press `i` from either pane to open the
[CI job results viewer](#ci-job-results-viewer-i).

#### Default keyboard shortcuts

All keys listed below are the defaults.  Every key can be remapped in
`~/.ipa/toolconf-keys.yaml` (see [TUI customisation](#tui-customisation)).

**Main PR list**

| Key | Action |
|-----|--------|
| `Tab` | Toggle keyboard focus between the PR list (left) and detail pane (right) |
| `j` / `↓` | Move PR selection down (left focus) or scroll detail pane down (right focus) |
| `k` / `↑` | Move PR selection up (left focus) or scroll detail pane up (right focus) |
| `d` | Scroll detail pane down 5 lines (works from either focus) |
| `u` | Scroll detail pane up 5 lines (works from either focus) |
| `Enter` | Open action menu for selected PR |
| `a` | ACK selected PR |
| `x` | Reject selected PR |
| `c` | Open diff review for selected PR |
| `b` | Open PR in browser |
| `i` | Open CI job results viewer (only available for PRs with completed CI jobs) |
| `C` | Clone an issue from another tracker into a configured tracker (see [Clone dialog](#clone-dialog-c)) |
| `r` | Refresh PR list from the forge |
| `s` | Sync queued offline actions to the forge |
| `q` | Quit |

#### Action menu (`Enter`)

Opened with `Enter` on a PR.  Available actions depend on PR state.

| Button / key | Available when | Action |
|--------------|---------------|--------|
| Review `v` | always | Show diff and comments |
| Labels `l` | always | Add / remove labels |
| ACK `a` | not acked, not rejected, not closed | ACK the PR |
| Reject `x` | not rejected, not closed | Reject and close the PR |
| Push `p` | acked, not pushed, not rejected, not closed | Push pipeline (quits TUI, runs in terminal, returns) |
| Backport `B` | acked, not rejected | Backport to branches (quits TUI, runs in terminal, returns) |
| Browser `b` | always | Open in browser |
| Close `Esc` | always | Dismiss menu |

#### Review view (`c` or `v`)

Shows the unified diff of all changed files with inline review comments.
Old and new line numbers are shown in the gutter.

| Key | Action |
|-----|--------|
| `j` / `↓` | Scroll down |
| `k` / `↑` | Scroll up |
| `c` / `Enter` | Open comment form at selected line |
| `q` / `Esc` | Close review view |

#### Comment form

Split view: diff (scrolled to the selected line) on top, form on the bottom.
Pre-fills file path and line number from the selected diff line.

| Field | Description |
|-------|-------------|
| File path | Path of the file to comment on |
| Line number | Line in the new (right) file |
| Comment | Multi-line comment body (Tab inserts newline) |

| Button / key | Action |
|-------------|--------|
| Post | Post comment (queued if offline) |
| Cancel / `Esc` | Discard and return to review view |

#### Label editor (`l`)

Split view: label checkboxes (left) and PR summary (right).
Space toggles a label; Tab moves to the next checkbox.
Apply / Cancel / `q` / `Esc` close the editor.  In offline mode, changes are queued.

#### Push form (`p`)

Collects reviewer(s), optional backport branches, and the autobackport flag,
then quits the TUI, runs `pr-push` in the terminal (with full output), and
returns you to the TUI afterwards.

#### Backport form (`B`)

Collects target branches (comma-separated), then quits the TUI, runs the
backport pipeline in the terminal, and returns.

#### Clone dialog (`C`)

Same operation as the [`clone` subcommand](#clone): creates a copy of an issue
from another tracker.  Issue references found in the selected PR's body
(`Resolves: https://bugzilla…id=123456`, Jira links, …) are extracted and the
first one pre-fills the source field.  The target selector lists only the
trackers the current configuration can create issues in, defaulting to Jira,
then Bugzilla.

| Button | Action |
|--------|--------|
| Preview | Fetch the source and show the exact title/body that would be created; nothing is created |
| Create | Fetch and create the issue, then report the new id |
| Cancel / `Esc` | Dismiss |

Both fetch and create run in the background with a loading dialog.  Cloning
always needs network access to the source tracker; it is not queued in offline
mode.

#### CI job results viewer (`i`)

Press `i` from any PR list focus to drill into the CI artifacts for the
selected PR.  The key is only active when at least one CI job has a stored
result URL (i.e. its status is not `pending`).

If the PR has more than one such job a **job selector** dialog appears first.
Select a job and press Enter to open its artifact browser.

The viewer opens as a two-pane fullscreen layer:

```
 ↓/↑:Navigate  PgUp/PgDn:Page  Home/End:Jump  Tab:Switch Pane  Enter:Open  Backspace:Parent  b:Bug  q/Esc:Close
┌── Artifacts ───────────────────────────────────┐┌── Content (ci/freeipa) ────────────────────────┐
│  Test results report                            ││ ✗ 3 Failed  ✓ 142 Passed  – 1 Skipped         │
│ ─── Tests ─────────────────────────────────────││ ──────────────────────────────────────────     │
│ ✗ test_ldap::test_connection_timeout            ││ Failed                                         │
│ ✓ test_ldap::test_search                        ││   ✗ test_ldap::test_connection_timeout  1.23s  │
│ – test_ldap::test_skip                          ││   ✗ test_api::test_permission             0.9s  │
│ …                                               ││   ✗ test_dns::test_forward               0.5s  │
│ ─── Files ──────────────────────────────────────││ ──────────────────────────────────────────     │
│ ▶ runner/                                       ││ Passed  (142)                                  │
│   runner.log.gz                                 ││   ✓ test_ldap::test_search               0.1s  │
│   report.html                                   ││   …                                            │
└─────────────────────────────────────────────────┘└────────────────────────────────────────────────┘
```

**Left pane — artifact list:**

- `report.html` (if present) is pinned at the top under the label
  **Test results report**.
- If `report.html` is a pytest HTML report, its individual test cases are
  inserted below a `─── Tests ───` separator; each entry is prefixed with
  `✓`, `✗`, or `–` matching its result.  Selecting a test entry shows that
  test's log in the right pane.
- All other files and directories follow under a `─── Files ───` separator.
  Directories are prefixed with `▶`.

**Right pane — content:**

- `report.html`: parsed and rendered as a summary — total counts by result
  (Failed / Passed / Skipped / Error), then individual test rows with ID and
  duration.  Failed tests are highlighted in red, passed in green, skipped in
  yellow.
- `.gz` files: decompressed transparently and shown as plain text.
- Other files: raw text as-is.
- Directories: placeholder text; press Enter to navigate in.

Artifact content and directory listings are cached in memory for the session
so navigating back to a previously viewed file is instant.

**Keyboard shortcuts in the CI viewer:**

| Key | Action |
|-----|--------|
| `Tab` | Toggle keyboard focus between artifact list (left) and content (right); active pane title turns cyan |
| `↓` / `↑` | Move artifact selection (left focus) or scroll content (right focus) |
| `PgDn` / `PgUp` | Jump 10 items / lines |
| `End` / `Home` | Jump to last / first item (left) or bottom / top of content (right) |
| `Enter` | Navigate into directory (left focus, directory selected) |
| `Backspace` | Navigate to parent directory |
| `b` | Open "File Bug" dialog using the current right-pane content as the bug body (requires Pagure configured) |
| `q` / `Esc` | Close the viewer and return to the PR list |

**Filing a bug (`b`):**

Pressing `b` opens a small dialog pre-filled with a title derived from the
job name and the currently selected artifact entry.  On confirmation the
plain text of the right pane is submitted as the bug body via the Pagure API.
The dialog dismisses immediately; success or failure is reported in a
follow-up info/error dialog.

Requires `pagure-token` and `pagure-repository` (or `forgejo-token`,
`forgejo-url`, and `forgejo-repo`) to be set in the configuration, and the
token needs **Create issues** permission.

---

### `cache-update`

Fetch pull requests and store them — together with their CI statuses, all
issue comments, PR commits, and changed-file lists — in the local SQLite
cache.  Subsequent calls are incremental: only PRs whose `updated_at`
timestamp has changed since the last fetch have their details re-fetched.

The cache is namespaced by the active profile, so running `cache-update`
under different `--profile` values populates independent caches.

```
ipatool cache-update                          # cache open PRs (default profile)
ipatool cache-update --state all              # cache all PRs (open + closed)
ipatool --profile codeberg cache-update       # cache Codeberg PRs separately
```

**Flags**

| Flag | Default | Description |
|------|---------|-------------|
| `--state` | `open` | Which PRs to cache: `open`, `closed`, `all` |

Typical output:

```
Fetching open pull requests…
Cached 52 pull request(s).
Fetching details for PR #8309 (1/52)…
Details: 3 updated, 49 unchanged (skipped).
```

---

### `queue-list`

List all pending offline actions stored in the local SQLite database without
executing them.  Useful for reviewing what will be sent when connectivity is
restored.

```
ipatool queue-list
```

Example output:
```
2 queued action(s):
  [1] (github) ACK PR #8309
  [2] (github) Reject PR #8310
```

The provider shown in parentheses (`github` or `forgejo`) reflects the
forge that was active when the action was queued, ensuring `queue-submit`
dispatches to the correct API.

---

### `queue-submit`

Replay all queued offline actions against the live forge API (GitHub or
Forgejo, depending on which was active when each action was queued), in the order
they were recorded.  Successfully applied actions are removed from the queue.
The first failure halts the queue so ordering is preserved.

```
ipatool queue-submit
```

Actions that can be queued and submitted:

| Action | Source |
|--------|--------|
| ACK PR | `--offline pr-ack` or TUI offline ACK dialog |
| Reject PR | `--offline pr-reject` or TUI offline reject dialog |
| Update labels | TUI label editor (offline) |
| Post review comment | TUI comment form (offline review view) |

---

### `release-notes`

Generate release notes from the git log and issue tracker.  Parses commits in
a given revision range, extracts ticket references and `RN:` (release note)
lines from commit messages, fetches ticket metadata from the configured issue
tracker, and produces a formatted release-notes document on stdout.

Tickets are categorised automatically:

| Category | Source |
|----------|--------|
| Enhancement | Issue has the `rfe` label/tag, or title contains `[RFE]` |
| Known issue | Issue has the `knownissue` label/tag or custom field |
| Bug fix | Everything else |

Changelog text is read from the `changelog` custom field (Pagure) or a
`changelog:` line in the issue body (GitHub/Forgejo).

```
ipatool release-notes 4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0"

ipatool release-notes --links --wiki 4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0" \
    -m "FreeIPA 4.12.1" -m "FreeIPA 4.12.2"

ipatool release-notes --no-milestones --repo ~/dev/freeipa \
    4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0"
```

**Positional arguments** (all required)

| Argument | Description |
|----------|-------------|
| `version` | Version being released (e.g. `4.12.0`) |
| `release_date` | Release date (e.g. `2024-10-15`) |
| `prev_version` | Previous version for changelog comparison (e.g. `4.11.2`) |
| `major_version` | Major version series (e.g. `4.12`) |
| `revision_range` | Git revision range (e.g. `release-4-11-2..ipa-4-12`) |
| `milestone` | Primary milestone name (e.g. `FreeIPA 4.12.0`) |

**Flags**

| Flag | Description |
|------|-------------|
| `-m`, `--milestone <name>` | Additional milestone(s) to include (repeatable).  Tickets from additional milestones are included only if they also appear in the git log. |
| `--links` | Include hyperlinks to tickets and commits in the output |
| `--wiki` | Output MediaWiki format instead of Markdown (default) |
| `--rst` | Output reStructuredText format instead of Markdown |
| `--repo <path>` | Path to the git repository (overrides `clean-repo-path` from config) |
| `--no-milestones` | Skip milestone queries against the issue tracker; only use tickets found in commit messages |

**Output format**

By default the output is Markdown with sections: Highlights, Enhancements,
Known Issues, Bug Fixes, Upgrading, Feedback, Resolved Tickets, and Detailed
Changelog (grouped by author).  With `--wiki`, the same content is emitted in
MediaWiki markup.  With `--rst`, the output follows the Sphinx conventions
used by the [freeipa.github.io](https://github.com/freeipa/freeipa.github.io)
release notes: internal links are relative `:doc:` references and section
anchors are prefixed with `release-<version>-` (e.g.
`release-4-12-4-known_issues`) so they stay unique across releases.

When `--links` is given, ticket numbers become clickable links using
`ticket-url` from the config, commit hashes link via `commit-url`, and
Bugzilla/RHBZ references are linked via `bugzilla-bug-url`.

**Configuration keys used**

| Key | Purpose |
|-----|---------|
| `clean-repo-path` | Default git repository path (overridden by `--repo`) |
| `ticket-url` | Base URL for ticket links in output |
| `legacy-ticket-url` | Old ticket URL prefix; commits referencing this are also recognised |
| `commit-url` | Base URL for commit links in output |
| `bugzilla-bug-url` | Base URL for Bugzilla bug links in output |

The issue tracker configured via `--profile` (or the default) is used to fetch
milestone tickets.  All three backends are supported: Pagure (`list_issues`
with milestone filter), GitHub (`list_issues_by_milestone`), and Forgejo
(`list_issues_by_milestone`).

**Commit message conventions**

The git log parser recognises the following patterns in commit messages:

| Pattern | Meaning |
|---------|---------|
| `RN: <text>` | Release note line; included in the Highlights section |
| `Reviewed-By: Name <email>` | Reviewer attribution; appears in the Detailed Changelog |
| `<ticket-url><number>` | Ticket reference; links the commit to an issue (matched anywhere in the message, commonly after `Fixes:` or `Relates:`) |
| `<legacy-ticket-url><number>` | Same as above; recognised when `legacy-ticket-url` is set (see [Issue tracker migration](#issue-tracker-migration-pagure--codeberg)) |

---

## Offline mode

Run `ipatool --offline <subcommand>` to work without network access.

### Workflow

```bash
# While online: populate the cache
ipatool cache-update

# Go offline
ipatool --offline tui
```

In offline mode the TUI:
- loads the PR list and full detail pane (CI status, all comments, changed
  files) from the local SQLite database,
- queues mutations (ACK, reject, label changes, review comments) in the
  database instead of executing them immediately,
- shows `[OFFLINE | N queued | s:Sync]` in yellow in the help bar.

Details for PRs viewed in an online session are cached automatically, so
revisiting them offline shows the full information.

### Syncing queued actions

In the TUI, press `s` to replay the queue against the forge.  From the command
line, use `queue-submit` (or inspect the queue first with `queue-list`).

Actions are replayed in order; the first failure halts the queue so ordering
is preserved.  Successfully replayed actions are deleted from the queue.

### What is cached

| Data | Cached when |
|------|------------|
| PR list (all fields) | `cache-update`, online TUI load, or `pr-list` |
| CI statuses, all comments, changed files, commits | `cache-update` or when a PR is selected in the online TUI |
| Mutations (ACK, reject, labels, comments) | Immediately, when performed in offline mode |

All cache entries are scoped to the active profile.  Data cached under
`--profile codeberg` is invisible to the default profile and vice versa.
Each profile must be populated independently with `cache-update`.

---

## TUI customisation

The TUI appearance and keybindings are each controlled by a YAML file that is
written with annotated defaults on first run.  Edit either file and restart the
TUI for changes to take effect.

### Appearance — `~/.ipa/toolconf-style.yaml`

(Derived from the main config path by replacing the extension with `-style.yaml`.)

```yaml
# Colors: default, dark-black, dark-red, dark-green, dark-yellow, dark-blue,
#   dark-magenta, dark-cyan, dark-white, light-black, light-red, light-green,
#   light-yellow, light-blue, light-magenta, light-cyan, light-white
#
# Borders: none, simple, outset

shadow: false
borders: simple

# Selection highlight color (focused and unfocused panels)
highlight: dark-blue
highlight-inactive: dark-blue

# Terminal palette colors ("default" inherits the terminal's own colors)
background: default
view: default
primary: default
title-primary: default
```

Any missing field falls back to the compiled-in default.  Parse errors warn to
stderr and the TUI starts with defaults rather than crashing.

### Keybindings — `~/.ipa/toolconf-keys.yaml`

(Derived from the main config path by replacing the extension with `-keys.yaml`.)

Each field is a single character.  All keys listed in the table below are
independent, so the same character can be reused across different views without
conflict (the views are on separate layers).

```yaml
# Main two-pane view
quit:        q
ack:         a
reject:      x
browser:     b
refresh:     r
review:      c
sync:        s
inspect:     i
down:        j
up:          k
scroll-down: d
scroll-up:   u
clone:       C

# Code review diff view
review-comment: c
review-down:    j
review-up:      k
review-close:   q

# Action dialog
action-review:   v
action-labels:   l
action-push:     p
action-backport: B
```

Any missing field falls back to the compiled-in default shown above.

---

## Tracker integration

### Pagure / Forgejo / GitHub Issues

Used as the primary issue tracker.  After a push, ipatool reads `ticket-url`
and `legacy-ticket-url` links from commit messages to identify associated
issues, then optionally:

- posts a comment with the push summary (controlled by `update-issue`),
- closes the issue (controlled by `close-issue`).

Only one tracker (Pagure, Forgejo, or GitHub) is active at a time, selected
by the `issue-tracker` profile field.  Disable individual backends with
`--no-pagure`, `--no-forgejo`, or by omitting credentials.

### Jira

Used as a secondary tracker.  Jira ticket keys are read from the `rhbz` custom
field of each Pagure issue, or from issue bodies/comments for Forgejo and
GitHub (see [Comment-based custom fields](#comment-based-custom-fields)).
After a push, ipatool optionally:

- posts a commit-info comment (`update-jira`),
- transitions the issue (`close-jira`, using the `jira-close-transition` name).

The Jira REST API server is derived automatically from the scheme+host of
`jira-ticket-url`.  Disable Jira with `--no-jira`.

### Issue tracker migration (pagure → Codeberg)

When the project's primary tracker changes (e.g. from pagure.io to
codeberg.org), existing commits continue to reference the old URL.  Three
config keys handle the transition without requiring a rebase of every branch:

#### `legacy-ticket-url`

Set this to the **old** issue URL prefix.  ipatool scans commit messages for
both `ticket-url` and `legacy-ticket-url` when extracting issue numbers from
patches.  Numbers found via either URL are used identically to look up, comment
on, and close the corresponding issues in the **new** tracker.

```yaml
ticket-url: "https://codeberg.org/freeipa/freeipa/issues/"
legacy-ticket-url: "https://pagure.io/freeipa/issue/"
```

With this configuration, a commit that contains:

```
Fixes: https://pagure.io/freeipa/issue/9000
```

is treated as if it referenced issue `#9000` in the Codeberg tracker and the
Codeberg issue is commented on / closed after a push.

#### `issue-number-map`

If the migration did **not** preserve issue numbers (pagure issue `#9000` became
Codeberg issue `#1234`), provide an explicit mapping.  Unmapped numbers pass
through unchanged.

```yaml
issue-number-map:
  9000: 1234
  8999: 1233
```

The map is applied after all ticket numbers have been extracted (from both
`ticket-url` and `legacy-ticket-url`), so pagure numbers found via
`legacy-ticket-url` are translated to their Codeberg counterparts before any
API call is made.

#### `rewrite-ticket-urls`

When set to `true`, any `legacy-ticket-url` occurrence in patch commit messages
is replaced with `ticket-url` **before** `git am` writes the commit into the
target branch.  This produces a clean commit history on the server side — the
pushed commits contain only the new Codeberg URL.

```yaml
rewrite-ticket-urls: true
```

The rewrite is applied only to the patch header (commit message lines).  The
diff body is never modified.  The setting has no effect when `legacy-ticket-url`
is empty or equal to `ticket-url`.

Default is `false` (the original pagure URL is preserved verbatim in the commit
log).

#### Minimal migration config

```yaml
# New primary tracker
ticket-url: "https://codeberg.org/freeipa/freeipa/issues/"
commit-url: "https://codeberg.org/freeipa/freeipa/commit/"
forgejo-url: "https://codeberg.org"
forgejo-repo: "freeipa/freeipa"
forgejo-token: "YOUR_CODEBERG_TOKEN_HERE"

# Legacy pagure tracker (read-only; used only to recognise old commit URLs)
legacy-ticket-url: "https://pagure.io/freeipa/issue/"

# Rewrite pagure URLs to Codeberg URLs in pushed commits (optional)
rewrite-ticket-urls: true

profiles:
  codeberg:
    pr-source: forgejo
    issue-tracker: forgejo
```

Activate the Codeberg workflow with:

```
ipatool --profile codeberg pr-push 8309 -r abbra
```

### Comment-based custom fields

Pagure issues supported **custom fields** — in particular `rhbz` (downstream
Bugzilla/Jira links) and `reviewer` (the assigned reviewer login).  Neither
Forgejo/Codeberg nor GitHub Issues have an equivalent.  ipatool recovers this
information by scanning issue bodies and comments for specially formatted lines.

#### Comment format

Each metadata line placed anywhere in the issue body or any comment must follow
the pattern:

```
<prefix><fieldname>: <value>
```

**With a prefix (e.g. `"ipatool:"`):**

```
ipatool:rhbz: https://bugzilla.redhat.com/show_bug.cgi?id=12345
ipatool:rhbz: https://issues.redhat.com/browse/RHEL-99
ipatool:reviewer: abbra
```

Multiple `rhbz:` lines are merged so that both the Bugzilla and Jira URLs are
visible to the downstream-update logic (which already extracts several URLs from
a single `rhbz` value).

**With an empty prefix (the default):**

```
rhbz: https://bugzilla.redhat.com/show_bug.cgi?id=12345
reviewer: abbra
```

#### Configuration

Each forge has its own prefix setting:

```yaml
# Forgejo/Codeberg: prefix for custom-field lines in issue comments.
# Leave empty (or omit) to match bare "rhbz: …" / "reviewer: …" lines.
forgejo-comment-field-prefix: "ipatool:"

# GitHub Issues: same semantics as above.
github-comment-field-prefix: "ipatool:"
```

Both prefixes can also be overridden per profile:

```yaml
profiles:
  codeberg:
    pr-source: forgejo
    issue-tracker: forgejo
    forgejo-comment-field-prefix: "ipatool:"
  gh-issues:
    pr-source: github
    issue-tracker: github
    github-comment-field-prefix: "ipatool:"
```

---

## Milestone-to-branch mapping

When no `--branch` is specified, `push` infers target branches from the
milestone of the linked issue:

| Milestone pattern | Branches |
|-------------------|----------|
| `FreeIPA 3.3.*` | `master`, `ipa-4-1`, `ipa-4-0`, `ipa-3-3` |
| `FreeIPA 4.4*` | `master`, `ipa-4-5`, `ipa-4-4` |
| `FreeIPA 4.5*` | `master`, `ipa-4-5` |
| `FreeIPA 4.6*` | `master` |
| `FreeIPA 4.7*` | `master` |

---

## Typical workflow

```bash
# 1. Reviewer picks up a PR
ipatool start-review -t 8309 ~/patches/0001-fix.patch

# 2. Review the diff in the TUI
ipatool tui

# 3. When happy, ACK via the TUI or CLI
ipatool pr-ack 8309 -c "LGTM"

# 4. Push to upstream
ipatool pr-push 8309 -r abbra

# 5. Backport to older branches if needed
ipatool backport 8309 -b ipa-4-12
```

All of steps 2–5 can also be done entirely inside the TUI (`ipatool tui`).

### Release notes workflow

```bash
# Generate Markdown release notes for FreeIPA 4.12.0
ipatool release-notes 4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0" > release-notes-4.12.0.md

# Include tickets from additional milestones (e.g. cherry-picks)
ipatool release-notes 4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0" \
    -m "FreeIPA 4.12 backports" > release-notes-4.12.0.md

# Generate MediaWiki format with hyperlinks for the project wiki
ipatool release-notes --links --wiki 4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0"

# Skip tracker queries entirely (useful when no API token is available)
ipatool release-notes --no-milestones --repo ~/dev/freeipa \
    4.12.0 2024-10-15 4.11.2 4.12 \
    release-4-11-2..ipa-4-12 "FreeIPA 4.12.0"
```

### Offline review workflow

```bash
# 1. While online, populate the cache (repeat per profile if needed)
ipatool cache-update
ipatool --profile codeberg cache-update   # if using a Codeberg profile

# 2. Work offline — review, ACK, and comment without network
ipatool --offline tui
ipatool --offline --profile codeberg tui  # Codeberg profile, separate cache

# 3. When back online, inspect what was queued
ipatool queue-list

# 4. Replay actions against the correct forge
ipatool queue-submit
# or press 's' inside the TUI
```
