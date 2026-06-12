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

## 8. Evidence of checks

- Terminal screenshot evidence has been added under `screenshots/` for `npm test`, `npm run lint`, `npm run typecheck`, `npm run build`, and `npm run format`.
- GitHub Actions CI evidence has been added as `screenshots/Screenshot 2026-06-12 093429.png`.

## 9. Self-assessment

The most useful rule was the requirement to run tests, linting, type checking, build checks, and formatting before considering the task complete. It gave the work a clear finish line and reduced the chance that AI-generated changes would be accepted without verification. The rule about keeping changes small and focused was also very helpful in a minimal repository like this one. It helped prevent unnecessary edits and kept the project easier to review. One risk that still remains is that AI can follow instructions but still misunderstand the intent of a task. Another remaining risk is that a workflow file can exist without proving that the CI job has actually run successfully in GitHub Actions. In the next version, I would improve the project by adding a short pull request template that reminds the author to attach testing evidence and explain the purpose of each change. I would also add a `.gitignore` file so folders like `node_modules` and `.venv` are not accidentally included in version control. Overall, the rules already create a strong baseline, but the project would benefit from even better repository-level protections and clearer submission guidance.

## 10. Example of rule-based AI review

One AI-assisted change in this project was the update to the CI workflow so it would run on the active branch and produce visible GitHub Actions evidence. That change was checked against the rules in `AGENTS.md` before it was accepted. The change stayed within a very small scope, did not alter runtime code, and did not add any dependencies. After the update, the workflow was pushed to GitHub and verified through a successful CI run. This is an example of using the project rules to review an AI-generated change instead of trusting the change automatically.
