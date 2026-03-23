# Contributing to Ergosphere

Thanks for contributing — seriously, you’re awesome.

This repository stores organization-level defaults used across Ergosphere projects.

## Before you open an issue or PR

1. Search existing issues and discussions first.
2. Keep reports reproducible and specific.
3. Use the provided issue templates.

## Contribution principles

- Prefer root-cause fixes over superficial patches.
- Avoid duplicate implementations.
- Keep changes scoped and reviewable.
- Update docs when behavior changes.

## Development expectations (across ecosystem repos)

- Add or update tests when applicable.
- Preserve type safety (no implicit/unsafe shortcuts).
- Surface failures with clear error context.
- Avoid silent fallbacks that hide production problems.

## Commit and PR quality

- Use clear commit messages.
- In PRs, describe **what changed**, **why**, and **how you validated**.
- Link issues with `Fixes #<id>` when relevant.

See the default PR checklist in [`PULL_REQUEST_TEMPLATE.md`](./PULL_REQUEST_TEMPLATE.md).

## Repository-specific guides

Some repositories include additional local contribution docs. If present, follow the repository-level guide in addition to this org-level baseline.