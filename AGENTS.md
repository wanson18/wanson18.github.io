# Agent instructions

## Development testing and CI cost control

- Before the first push and each update, run relevant tests, lint, type checks
  and builds in the agent's own workspace. Debug there and rerun affected
  checks before pushing. Use isolated fixtures for tests with side effects.
- Group related fixes into one push. Avoid redundant commits, pushes and CI
  reruns. Open pull requests as drafts and mark them ready once review and
  local checks are settled.
- If a check needs CI, explain what could not run and why. Keep all required
  checks, test coverage, branch protections and deployment safeguards intact.
  Verify required checks on the latest commit before merging.
- Keep cloud automation independent of office computers. Do not introduce
  an always-on workstation requirement for builds or production jobs.
- Report checks run, results and anything still unverified before completion.
