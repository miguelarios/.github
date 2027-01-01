# Contributing

These conventions apply to every repository owned by `miguelarios` that does not
define its own. They are written for both humans and coding agents. Agents should
read the routing table first and pick a template before creating anything.

## Issue and PR routing

Start here. Pick the row that matches the situation, use that template, and supply
the listed evidence. An issue missing its required evidence will be sent back.

| Situation | Use | Required evidence |
| --- | --- | --- |
| Something behaves incorrectly: crash, regression, wrong output | `bug.md` (`-T Bug`) | Expected vs actual, reproduction steps, logs or output, version/commit, OS and runtime, impact |
| A capability that does not exist yet | `feature.md` (`-T Feature`) | Problem statement naming who is blocked, proposed approach, alternatives including do-nothing, scope, done-when checklist |
| Chore, refactor, dependency bump, deploy, migration | `chore.md` (`-T Chore`) | Goal, acceptance criteria, risk and rollback |
| Docs missing, wrong, or contradicting the code | `docs.md` (`-T Docs`) | Exact file path or URL, expected content, actual content quoted |
| Code is wrong *and* docs are wrong | `bug.md` | File the bug; fix docs in the same PR |
| A question, a support request, or an idea with no concrete change behind it | Do not file an issue | Open a discussion or raise it in your working thread first |
| Security vulnerability | Private advisory, never a public issue | See `SECURITY.md` |
| Opening a PR | `PULL_REQUEST_TEMPLATE.md` | Visible `Closes #<issue>`, problem, what changed, verification output, risk and rollback, release impact |

## Conventions

**Titles** use Conventional Commit prefixes: `feat`, `fix`, `refactor`, `chore`,
`docs`, `build`. Describe the user-visible effect, not the implementation.

    fix: uploads over 50MB fail silently when the disk cache is full
    feat: add a --dry-run flag to the sync command

**Labels.** `bug`, `enhancement`, `documentation`, and `chore`. The first three
ship with every GitHub repo; `chore` has to be created per repo.

**Evidence beats assertion.** Every bug needs reproduction steps. Every PR needs
the command that proves it works, with its real output. If something could not be
verified, say which part and why. Do not claim a test passed without pasting it.

**Never commit secrets.** Redact tokens, API keys, and internal hostnames from
logs, screenshots, and config before pasting them anywhere.

## Roadmap and milestones

The roadmap for a repo is its GitHub milestones. Do not keep a `ROADMAP.md` or
a phase list in a design doc; point to the milestones instead.

- **One milestone per release**, titled `v<major>.<minor> <Theme>`, for example
  `v1.1 Search and navigation`. The description is one sentence saying what is
  true when it ships.
- **Every issue belongs to a milestone.** An issue with none is unscheduled on
  purpose; say why in the issue.
- **Extract before building.** When a plan, review or conversation produces
  work, file it as issues in milestones first, then build from the issues.
- **Decisions go in the issue.** When the owner settles an open question, edit
  the issue body so it stays the single source, and note the date.
- **Work in another repo** gets its own issue in that repo, linked both ways.
- **Close the milestone** when its release is tagged. Move unfinished issues to
  the next milestone rather than leaving them behind.

```bash
gh api repos/OWNER/REPO/milestones -f title="v1.1 Search and navigation" \
  -f description="Finding a message is fast."
gh issue create -T Feature --title "feat: ..." --label enhancement \
  --milestone "v1.1 Search and navigation"
```

### Before the first launch: phases

Getting a new product to its first release is too much for one milestone. Slice
it into phase milestones, each an end-to-end piece that works by itself:
`v0.1 Foundation`, `v0.2 <Theme>`, and so on up to `v1.0 <Launch theme>`. The
`v1.0` milestone holds launch work only (end-to-end tests, backups, checklists),
not ideas.

- **Ideas that arrive mid-build are parked, not folded in.** File them in the
  next version's milestone (`v1.1 After launch`) so the launch scope stays the
  one that was designed. If an idea needs a design first, say so in the issue.
- **After launch, go back to one milestone per release.** Keep adding issues to
  it, and ship when it is 100% done.

### Projects: one view over several milestones

An issue belongs to one milestone, so phase milestones give no single picture
of progress toward `v1.0`. When that picture is wanted, add a GitHub Project
over them. Milestones stay the roadmap; the Project is a view, not a second
source.

- **Use one** for the run-up to a first launch, or later for something as large
  as a rewrite. Three levels: issues, phase milestones, one Project.
- **Skip it** after launch. A release milestone is enough; do not create a
  Project for it.
- **It is optional and short-lived.** Name it `<Product> v1.0`, link it to the
  repo, add every issue in the phase milestones (leave out the parked ones),
  group the view by Milestone, and close it when the release ships.
- **Projects are not files.** Nothing in this repo creates one; they live in
  GitHub and are made through the site or `gh project`. That needs the
  `project` scope: `gh auth refresh -h github.com -s project`.

```bash
gh project create --owner OWNER --title "Product v1.0"
gh project link NUMBER --owner OWNER --repo OWNER/REPO
gh project item-add NUMBER --owner OWNER \
  --url https://github.com/OWNER/REPO/issues/12
```

Grouping a view by Milestone and the "item closed sets Status to Done" workflow
are set in the Project's own settings on the site.

## Continuous integration

Actions are free on public repos and limited on private ones, so the two differ
in when checks run, not in what they check.

| | Private repos | Public repos |
| --- | --- | --- |
| **Draft PRs** | Nothing runs; run the checks locally before each push | Checks run |
| **Ready PRs** | Full checks, then again on each push | Full checks on every push |
| **After a merge** | Nothing; merge only a branch that is up to date with `main` and green | Full checks again |
| **Container images** | On PRs that touch what the image is built from, and on release | Same, or on every PR |

Every workflow, in every repo:

- **Pins actions to a full commit**, with the version in a comment:
  `uses: actions/checkout@<40-character sha> # v7.0.1`. A tag can be moved to
  other code; a commit cannot. One grouped Dependabot or Renovate PR a month
  moves the pins.
- **Starts from `permissions: contents: read`** and adds more only on the job
  that needs it.
- **Sets `timeout-minutes` on every job**, about twice its normal time or more.
- **Cancels a PR's older run** when a newer push arrives. It never cancels a
  release. A workflow that another one calls several times in one run needs the
  group on the job, with the matrix value in it, or the calls cancel each other.
- **Caches downloads**, for example `cache: npm` on `actions/setup-node`.
- **Keeps the full check near 10 minutes.** Skip docs-only changes only where no
  test reads the docs.

Merge small and often. PRs that each pass alone can still break once combined,
so finish and merge one before starting several more.

## Releases

This applies to every repo that publishes versions: a container image, a
package, or both. **Merging a PR that raises the version is the release.**
Nobody pushes a tag by hand, so a cloud session can prepare a whole release and
the owner ships it by merging.

Every release workflow:

- **Runs on a push to `main`** and releases when the version in the version file
  (`package.json`, `pyproject.toml`) has no tag yet. In a private repo, filter it
  with `paths:` to the version file, so other merges use no Actions minutes.
- **Needs a changelog entry.** `CHANGELOG.md` has a `## <version>` section, with
  the date after it if wanted. The workflow fails before publishing anything if
  the section is missing.
- **Publishes first and tags last**: package, then image, then the `v<version>`
  tag and a GitHub release whose notes are the changelog section. A tag then
  always means the version shipped. Build from the merged commit, since the tag
  does not exist yet.
- **Can be run again** with `workflow_dispatch`. A rerun skips what is already
  published and finishes the rest.
- **Uses GitHub's own access**: `GITHUB_TOKEN` for tags, releases and `ghcr.io`,
  and trusted publishing for npm and PyPI. No stored publishing tokens.
- **Tags every image with its exact version**, without the `v`. Public repos also
  move `latest`, but never to a prerelease or an older version. Deployments pin
  the exact version, never `latest`.

Differences that are fine:

- **Several products in one repo:** each has its own version, changelog and tag,
  `<package>/v<version>`, for example `email-mcp/v2.4.0`. A shared library is
  published before the packages that use it.
- **One product with several images:** one version and one tag cover all of them.
- **An app whose every PR raises the version:** releasing on merge would build an
  image almost every time. Build on a schedule or by hand instead, and say so in
  that repo's `CLAUDE.md`.

When moving an existing repo to this, check that its current version is already
tagged. If it is not, the first run releases it.

## Filing from the command line

Templates resolve through the GitHub API, so these work in any repo owned by this
account even when the repo contains no template files of its own.

```bash
# List what is available in the current repo, including inherited defaults
gh api graphql -f query='{ repository(owner:"miguelarios", name:"REPO") {
  issueTemplates { name filename }
  pullRequestTemplates { filename }
} }'

# File an issue against a template
gh issue create -T Bug --title "fix: ..." --label bug

# Open a PR against the default template
gh pr create -T PULL_REQUEST_TEMPLATE.md --title "fix: ..." --fill-verbose

# Opt into an alternate PR template
gh pr create -T deploy.md --title "chore: bump the search service to 2.14.0"
```

Note that `gh` reads markdown templates only. YAML issue forms are invisible to
the API, which is why the templates here are `.md`.
Template filenames are case-sensitive and differ per repo: a repo with its own
`pull_request_template.md` shadows the inherited `PULL_REQUEST_TEMPLATE.md`.
Always confirm with the GraphQL query above before passing `-T`.

