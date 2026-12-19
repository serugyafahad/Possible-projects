# Future Project Workflow

## Priority and activation

This repository is a holding area for ideas. Venus Msingi is the active priority. Do not begin coding, create release builds or make external commitments for a deferred project without an explicit instruction from the user.

## When a project is selected

1. Review its concept folder and any existing repository or project files.
2. Recover prior decisions and inspect current code before proposing replacements.
3. Confirm the intended users, core problem, supported platforms and non-goals.
4. Write a product specification and measurable acceptance criteria.
5. Evaluate architecture and dependencies against the user's actual devices and constraints.
6. Record consequential choices as architecture decision records (ADRs).
7. Create a phased roadmap with a small demonstrable first milestone.
8. Add automated tests and a validation plan before claiming functionality is verified.
9. Implement incrementally, preserving existing behaviour unless a change is explicitly approved.
10. Update project documentation, changelog and repository status with each meaningful milestone.

## GitHub-first collaboration

- Work directly in the relevant GitHub repository where access permits; do not default to ZIP hand-offs or manual PowerShell instructions.
- Inspect the current branch, files, commits and project state before editing.
- Prefer a focused branch and reviewable changes when the repository workflow supports it.
- Do not overwrite or remove user work without inspecting it first.
- Report exact files changed, commit or pull-request references, tests actually run, results and outstanding limitations.
- Never claim a build, test, deployment or release succeeded unless it was executed and verified.

## Documentation discipline

Keep the project brief accurate. Distinguish proposed, implemented, tested, verified and released. Record unresolved questions rather than silently inventing answers. Do not copy a generic architecture into every project: each project must justify its own technical choices.