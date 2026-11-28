# Coderabbit Central Configuration

Defines standard Coderabbit configuration for 3ware repositories

<!-- Update the repository slug and CI workflow file name in the badges below. -->

[![GitHub release](https://img.shields.io/github/release/3ware/coderabbit?include_prereleases=&sort=semver&color=green)](https://github.com/3ware/coderabbit/releases/) [![issues - workflows](https://img.shields.io/github/issues/3ware/coderabbit)](https://github.com/3ware/coderabbit/issues) [![CI](https://img.shields.io/github/actions/workflow/status/3ware/coderabbit/pr-check.yaml?label=CI&logo=githubactions&logoColor=white)](https://github.com/3ware/coderabbit/actions/workflows/pr-check.yaml)

## Configuration

[.coderabbit.yaml](../.coderabbit.yaml) sets the org-wide defaults. Notable settings:

| Setting                                                   | Value                                                                                | Reason                                                                                                                        |
| --------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| `language`                                                | `en-GB`                                                                              |                                                                                                                               |
| `reviews.profile`                                         | `chill`                                                                              | Only comment on significant issues                                                                                            |
| `knowledge_base.code_guidelines.enabled`                  | `false`                                                                              | Stop this repository's agent instructions applying to every repository                                                        |
| `knowledge_base.*.scope`                                  | `global`                                                                             | Share learnings, issues and PRs across the org                                                                                |
| `reviews.high_level_summary`                              | `false`                                                                              | Avoids editing the PR body, which skips workflows that ignore `edited` events. The summary appears in the walkthrough instead |
| Extras (poem, fortune, diagrams, labels, reviewers, etc.) | disabled                                                                             | Reduce noise                                                                                                                  |
| `reviews.auto_review.ignore_title_keywords`               | `wip`, `draft`, `chore(release):`, `ci(trunk):`                                      | Skip non-reviewable PRs                                                                                                       |
| `reviews.auto_review.ignore_usernames`                    | `3ware[bot]`, `github-actions[bot]`, `renovate[bot]`                                 | Skip bot PRs                                                                                                                  |
| `reviews.pre_merge_checks.title`                          | `off`                                                                                | PR titles are validated by the PR Check workflow                                                                              |
| `reviews.tools`                                           | actionlint, checkov, markdownlint, shellcheck, trufflehog, yamllint, zizmor disabled | Overlap with [Trunk](https://trunk.io)                                                                                        |
| `reviews.path_filters` / `path_instructions`              | empty                                                                                | Set these in the local repository                                                                                             |

## Requirements

- The CodeRabbit GitHub App is installed on the `3ware` organisation and has access to both this repository and the repository being reviewed.
- This repository must stay named `coderabbit`. CodeRabbit looks it up by name.
- Repositories that rely on the disabled tools above should run [Trunk](https://trunk.io) instead.

## Usage

Add a `.coderabbit.yaml` file to the root of your repository. As a minimum set `inheritance` to true and add `path_filters` and `path_instructions` to focus the reviews.

> [!IMPORTANT]
> Without a local `.coderabbit.yaml`, CodeRabbit doesn't read your repository's own `.github/copilot-instructions.md` or `.github/skills/<name>/SKILL.md`. A local config with `inheritance: true` keeps the central settings. Code guidelines are disabled centrally, so also set `knowledge_base.code_guidelines.enabled: true` to have CodeRabbit read your repository's own guideline files and skills. If you already use those agent instructions, consider omitting `path_instructions`.

```yaml
inheritance: true
knowledge_base:
  code_guidelines:
    enabled: true
reviews:
  path_filters:
    - iac/**
  path_instructions:
    - path: "**/*.tf"
      instructions: |
        Say what to check and what to flag. Concrete rules work better than general advice
```
