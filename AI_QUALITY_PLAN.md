# AI Quality Plan

## 1. Chosen rules file

I chose `AGENTS.md` because it is supported by GitHub Copilot coding agent and OpenAI agent tooling, and it can live in the repository root as a project-specific instruction file.

## 2. Sources used

- GitHub blog announcement about `AGENTS.md` and Copilot Coding Agent support.
- OpenAI agents documentation describing project-level `AGENTS.md` instructions.
- Anthropic Claude Code documentation and best practices for project-specific AI guidance.
- General CI/branch protection patterns from GitHub Actions and pull request workflow guidance.

## 3. Biggest AI risks for this project

- AI making unrelated or overly broad changes in an otherwise small repository.
- AI breaking existing behavior by changing code without running tests.
- AI editing `main` directly instead of using a feature branch and PR process.
- Adding dependencies or refactoring architecture without explicit justification.

## 4. How rules prevent broken code in `main`

The rules require: no direct commits to `main`; feature branches for every change; tests, lint, type check, build, and format checks before completion; and a final summary of changed files. This creates a clear, controllable workflow for AI changes.

## 5. Commands that must pass before completion

- `npm test`
- `npm run lint`
- `npm run typecheck`
- `npm run build`
- `npm run format`

## 6. How to protect existing functionality

The project requires regression tests for bug fixes, full test suite execution, and no removal of tests unless obsolete. This ensures old working behavior is checked before accepting changes.

## 7. Rules that need technical support

- `main` protection requires branch protection rules and required status checks in the repository settings.
- Pull request review should be enforced so AI changes are reviewed before merging.
- CI workflow should run tests, linting, and type checks automatically on new branches and PRs.
