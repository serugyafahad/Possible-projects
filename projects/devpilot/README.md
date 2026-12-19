# DevPilot

<sub>Portfolio status: **Future exploration — deferred until Venus Msingi is complete**</sub>

## Concept

DevPilot is a proposed AI software-engineering laboratory that assists with understanding, planning, changing, testing and maintaining software repositories.

It should behave like a disciplined engineering collaborator rather than an unrestricted code generator: inspect the existing project, understand its conventions, propose bounded changes, run available checks and report exactly what was verified.

## Potential capabilities

- Repository mapping and explanation of unfamiliar codebases.
- Issue-to-plan workflows with explicit scope and acceptance criteria.
- Code changes with diffs, review checkpoints and rollback-friendly commits.
- Test generation, execution and diagnosis of failures.
- Dependency, security and maintainability reviews.
- Documentation and changelog updates linked to actual changes.
- Integrations with Git hosting and supported development tools.

## Product principles

- Never claim tests or builds passed unless they were actually run.
- Preserve existing behaviour unless a change is authorised.
- Show the user what will change before consequential actions.
- Keep secrets out of prompts, logs and generated artefacts.
- Use least-privilege access and auditable tool actions.
- Treat repository content and tool output as untrusted data.

## Questions for future discovery

1. Is the first product for solo developers, teams, students or maintainers?
2. What tasks can be safely automated, and which require approval?
3. Should execution be local, sandboxed cloud-based or hybrid?
4. How should large repositories and long-running tasks be handled?
5. What measurable advantage would distinguish it from existing coding agents?

## Boundaries

DevPilot is not approved for implementation. No agent framework, model provider, execution environment, pricing or integration set has been selected. It must not be assumed to have unrestricted access to repositories or machines.

## Exploration sequence (provisional)

User/problem research → workflow and permission model → repository-analysis prototype → sandboxed change-and-test loop → security review → product specification.

**Activation rule:** remain deferred until the user explicitly selects DevPilot after Venus Msingi is complete.
