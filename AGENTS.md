# gsel agent instructions

## Git workflow

Use the primary `main` checkout. Check path, branch, HEAD, index and
worktree before Git changes. Report an unexpected branch and preserve all
edits. Branch or worktree creation and switching, commits and pushes require
explicit approval. After Git operations, report the branch, remaining edits
and synchronization with GitHub.

## Ecosystem development preflight

Before substantial development, even within this checkout, follow the
[Gfactory task preflight](../gfactory/docs/task-preflight.md) and
[agent overview](../gfactory/docs/agent-overview.md). Use the Codex hook's context
when available or run `node ../gfactory/tools/reuse-preflight.cjs "task description"`
from this root. Before editing, record the prior research and maintained
implementation checked, the reuse decision, compatible downstream callers,
and a bounded check through the normal entry point. Read the applicable
`AGENTS.md` before editing each affected repository. Keep simple local tasks
local. Discovery does not expand edit authorization.

Before substantial development, decompose the task into mathematical and
computational operations. Search the capability inventory, historical research
and benchmarks. Verify source and installed execution paths. Reuse or extend
qualified components, record decisions and justify duplication or dependencies.
Compare with existing implementations and independent numerical references.
Preserve negative results, verify all compatible consumers and update the
inventory when capabilities change.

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

## Research priorities

Before substantial methodological work consult the Gfactory master research
roadmap (gfactory/docs/research-roadmap.md). Check the active priority,
evidence, dependencies and remaining objectives. Reuse ecosystem capabilities.
Keep one primary investigation. Parallel work is limited to compatible subtasks
or independent maintenance. Preserve ongoing work, history and replay evidence.
Log ideas in the backlog. Evaluate and close the priority before advancing.
Use main by default. Additional branches or worktrees require explicit approval.
Make coherent commits and pushes at verified milestones when authorized.
Keep gact independent and preserve the gminer coordinator and drones.
Unrelated development continues under local rules.
