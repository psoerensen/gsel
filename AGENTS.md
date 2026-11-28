# gsel agent instructions

## Git workflow

Use the primary checkout on `main` unless the user explicitly asks otherwise.
Do not create or switch branches or worktrees, including temporary ones,
without explicit user approval. If the checkout is unexpectedly on another
branch, report its actual name and preserve all edits before resolving it
with the user.

Before changing Git state, check the checkout path, branch and uncommitted
edits. Preserve existing edits. Commit and push only when the user explicitly
requests those actions.

After Git operations, report the actual branch name, whether uncommitted
changes remain, and whether the branch is synchronized with GitHub. Do not
use vague wording such as "your current branch" without naming it. Distinguish
local commits from changes that have been pushed.

Read docs/README.md and the relevant scientific contract before implementation.
These foundations export no scientific APIs. Preserve that status until a
scientifically verified milestone is authorized. gpop owns population statistics,
expectations and estimators; gsel owns selection and programme design; gsim owns
biological simulation; estimation packages own fitting and genetic evaluation.
No umbrella dependency, vendored native backend, private header or course build
dependency. Use installed public interfaces when adding justified adapters.

Run tools/build/qualify.R from the package root for source build, isolated install
and R CMD check. Keep caches and unrelated changes. Never commit build, check,
installation, log, website output or benchmark artifacts. Edit roxygen sources
and regenerate help with roxygen2; do not hand-edit generated Rd. Tests should
be small, deterministic and tied to executable behavior. Broad qualification
and benchmarks require explicit authorization.

Follow [website/README.md](https://github.com/psoerensen/gsel/blob/main/website/README.md). Use the RStudio project and
`pkgdown::build_site(examples = FALSE, install = FALSE)` from the package root.
Output stays in ignored website/_site; docs/man remain authoritative. Website
builds must not execute scientific examples, benchmarks or biological downloads.
Website-only article include chunks may read local public Markdown. No private
repository is required. Commit and push require explicit instructions. The user has authorized automatic
website deployment on pushes to main; retain the manual workflow option.

Tutorials are base-R reference calculations, not scientific package APIs.
Keep docs/tutorials code blocks aligned with inst/examples and retain explicit
assumptions. The authorized tutorial checks and manual figure reproduction in
website/README.md may execute these tiny examples; website rendering remains
display-only. Intentional SVG tutorial figures are documentation source assets,
not generated site output. Course repositories remain separate.
