# CodeRabbit Central Configuration

This repository holds the org-wide [CodeRabbit](https://coderabbit.ai) defaults for the `3ware` GitHub organisation. CodeRabbit reads `.coderabbit.yaml` from a repository named exactly `coderabbit` and applies it to every 3ware repository that has no `.coderabbit.yaml` of its own. Repositories that add their own file with `inheritance: true` merge their settings over these defaults.

Changes here affect reviews across the whole organisation, so keep them deliberate and minimal.

## Tech stack

- CodeRabbit configuration in YAML - V2 schema only. CodeRabbit ignores a central file that declares `version: 3`.
- GitHub Actions, mostly calling reusable workflows from `3ware/workflows`.
- [Trunk](https://trunk.io) Code Quality (CLI 1.25.0) with plugins from `3ware/trunk-code-quality-plugins`.
- release-please (`simple` release type) for versioning and the changelog.
- Renovate, extending `local>3ware/renovate-config`.
- `gh actions-lock` for the actions lockfile.

## Guidelines

- Keep `reviews.path_filters` and `reviews.path_instructions` empty. Repositories set them in their own `.coderabbit.yaml`.
- Give every non-obvious setting a one-line comment saying why it is set.
- Don't enable CodeRabbit tools that overlap with Trunk (actionlint, checkov, markdownlint, shellcheck, trufflehog, yamllint, zizmor).
- Check every key against the [configuration reference](https://docs.coderabbit.ai/reference/configuration) before adding it. An invalid central file is ignored for every repository.
- Keep the Configuration table in `.github/README.md` in sync with `.coderabbit.yaml`.
- Follow `.editorconfig`: 2-space indentation, LF line endings and a final newline.
- Use British English spelling.

### Code Ownership

- CODEOWNERS assigns `@3ware/repo-maintainers` by default, with explicit exceptions for paths without a designated owner.
- Keep the paths without a designated code owner in CODEOWNERS and the PR Check `path-filters` list in sync - with the exception of `.github/workflows/pull-request-ci.yaml`.

### Linting and Formatting

- Run `trunk check` to validate preset changes. Use `trunk fmt` to apply configured formatting when needed. The trunk executable is at `.trunk/tools/trunk` if it is not on `PATH`.
- Keep repo-specific linter configs in `.trunk/configs/`, rather than the repository root.
- For linters shared by Trunk and CodeRabbit, keep CodeRabbit’s tool disabled where Trunk owns the corresponding check.

## Project structure

- `.coderabbit.yaml`: the central CodeRabbit configuration.
- `.github/README.md`: usage documentation for repositories consuming this configuration.
- `.github/renovate.json` and `.github/CODEOWNERS`: may need updating when the central configuration changes.
- Workflows, `.trunk/`, release-please files and `.vscode/` (except `mcp.json`) are standard across 3ware repositories. Leave them unchanged.

## Resources

- `trunk check` and `trunk fmt` lint and format changed files.
- Comment `@coderabbitai configuration` on a PR in another 3ware repository to see which configuration a review used.
- The `coderabbit-docs` MCP server (configured in `.vscode/mcp.json`) searches the CodeRabbit documentation. Use it to check configuration keys and behaviour.
