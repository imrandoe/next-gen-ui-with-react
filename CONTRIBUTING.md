# Contributing to Next Gen UI with React

This repository documents my frontend development learning journey (HTML, CSS, Tailwind CSS, JavaScript, and React), including course lessons, exercises, notes, and supplementary materials.

Although this is primarily a personal learning repository, constructive feedback, suggestions, and contributions are welcome.

## Workflow

1. Sync `master`: `git checkout master && git pull`.
2. Create a lowercase, hyphenated branch from `master` using `<type>/<short-name>`:
   - `learn/<short-name>` — course lessons, exercises, and practical implementations
   - `fix/<short-name>` — bug fixes
   - `refactor/<short-name>` — code restructuring
   - `notes/<short-name>` — course notes and learning materials
   - `docs/<short-name>` — project documentation
   - `chore/<short-name>` — maintenance
3. Commit in small, atomic steps using Conventional Commits (`feat:`, `fix:`, `refactor:`, `style:`, `docs:`, `test:`, `chore:`).
4. Push the branch, open a pull request into `master`, and verify everything works.
5. Merge via **Squash and merge**, then delete the branch when no longer needed.

## Commit Rules

- Follow Conventional Commits with small, atomic commits focused on one logical change.
- Use lowercase, imperative mood, optional scopes when helpful, and no trailing period.
- Keep course notes and learning materials in separate commits from code changes.
- Avoid vague messages like `update`, `changes`, or `fix stuff`.

Examples:

- `feat: build navbar with tailwind css`
- `fix: resolve mobile layout overflow`
- `refactor: extract reusable button component`
- `style: format source code`
- `docs(notes): explain css specificity`
- `test: add unit tests for button component`
- `chore: update project dependencies`

## Pull Request & Merge Rules

- Keep PRs small, focused on a single concern, and synced with the latest `master`.
- Describe **what** changed and **why**, and include screenshots or short recordings for UI changes.
- Verify that available lint, test, type-check, and build scripts pass before merging.
- All changes to `master` must go through a PR; only the maintainer merges (external approval is not required) using **Squash and merge**.
- Never push directly to, force-push, or delete `master`.

## Code Rules

- Follow the project structure and HTML, CSS, Tailwind CSS, JavaScript, and React best practices.
- Write simple, readable, reusable, and maintainable code with meaningful names; avoid unnecessary dependencies, complexity, and duplication.
- Use semantic HTML and maintain responsive design and accessibility where applicable.
- Remove unused code, imports, variables, and debugging statements; commit lockfiles alongside dependency changes.
- Follow [`.editorconfig`](./.editorconfig) and [`.gitattributes`](./.gitattributes) (**2 spaces**, **UTF-8**, **LF**) and avoid unrelated formatting diffs.

## Reporting Issues

Include a clear title, steps to reproduce (with expected vs. actual behavior for bugs), relevant environment details (OS, browser, Node.js version), and screenshots if applicable.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE). Please respect copyright and licensing when adding any supplementary materials or references.
