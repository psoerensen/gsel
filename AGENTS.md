# gsel agent instructions

## Git workflow

Use the primary `main` checkout. Check path, branch, HEAD, index and
worktree before Git changes. Report an unexpected branch and preserve all
edits. Branch or worktree creation and switching, commits and pushes require
explicit approval. After Git operations, report the branch, remaining edits
and synchronization with GitHub.

## Cross-repository development

For cross-repository development, read the local [Gfactory agent overview](../gfactory/docs/agent-overview.md)
and the applicable `AGENTS.md` in each affected owner repository before editing
that repository.

Read docs/README.md and the relevant scientific contract before implementation.
These foundations export no scientific APIs. Preserve that status until a
scientifically verified milestone is authorized. gpop owns population statistics,
expectations and estimators; gsel owns selection and programme design; gsim owns
biological simulation; estimation packages own fitting and genetic evaluation.
No umbrella dependency, vendored native backend, private header or course build
dependency. Use installed public interfaces when adding justified adapters.

Follow the [maintained development workflow](docs/development.md). Use focused
deterministic checks and the isolated source-tarball workflow when qualification
is authorized. Keep caches and unrelated changes, and keep generated output
out of commits. Edit roxygen sources and regenerate Rd with roxygen2. Broad
qualification and benchmarks require explicit authorization.

Follow the [website workflow](website/README.md). Keep generated output in
`website/_site` and use authoritative public Markdown and Rd. Rendering stays
display-only, with examples and downloads disabled. Retain the approved
automatic deployment on pushes to `main` and the manual workflow.

Tutorials are base-R reference calculations, not scientific package APIs.
Keep docs/tutorials code blocks aligned with inst/examples and retain explicit
assumptions. The authorized tutorial checks and manual figure reproduction in
website/README.md may execute these tiny examples; website rendering remains
display-only. Intentional SVG tutorial figures are documentation source assets,
not generated site output. Course repositories remain separate.
