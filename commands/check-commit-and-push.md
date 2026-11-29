---
description: Review current changes, commit with a Conventional Commit message, push, and open a PR with gh (branches off main/master, follows repo PR templates)
---

Review the current uncommitted changes, commit them with a clear Conventional Commit message, and push.

1. Check what changed: run `git status`, `git diff`, and `git diff --cached`. Read the relevant diffs to understand what changed and why. If there is nothing to commit, report that and stop.
2. Protect the default branch: if the current branch is `main`, `master`, or the repository's default branch, create and switch to a new descriptive branch first (e.g. `feat/<topic>`, `fix/<topic>`). Never commit directly to the default branch.
3. Commit: stage only the relevant changes — exclude secrets, generated artifacts, and unrelated edits. Write a Conventional Commits message: `type(scope): concise summary` (`feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `build`, `ci`). Use imperative mood, keep the title ≤ 72 characters, and add a short body for non-trivial changes explaining what and why. Match the repository's existing commit style when it differs.
4. Push: push the branch to `origin` with upstream tracking (`git push -u origin HEAD` for a new branch).
5. Open a pull request with the `gh` CLI (`gh auth status` must pass; otherwise report the error and stop):
   - First look for the repository's PR convention: check `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/*.md`, `docs/pull_request_template.md`, or a root `pull_request_template.md`, and check `CONTRIBUTING.md` for PR title or process rules. If a template or convention exists, follow its structure and fill in every section.
   - Otherwise write a title in the same Conventional Commits style as the commit (imperative, ≤ 72 characters) and a body with a short summary, key changes, and a test plan.
   - Use `gh pr create --base <repo-default-branch> --title "<title>" --body-file <tempfile>` so multi-line markdown is preserved. If a PR already exists for the branch, report its URL instead of creating a duplicate.

Report the branch name, commit title/hash, and the PR URL.
