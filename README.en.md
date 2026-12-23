# GitHub Repository Snapshot

[한국어](README.md) | [English](README.en.md)

An automation project that uses GitHub Actions to back up the latest source of public repositories. It needs no separate server, and it keeps the last snapshot even if the original is deleted or made private.

## Features

- Finds the public repositories of a user or organization, or backs up specific repositories
- Creates a snapshot only when a repository's HEAD commit has changed
- Keeps up to 10 recent snapshots per repository
- Continues when one repository fails, and records the failures

## Tech stack

GitHub Actions, Bash, Git, GitHub CLI

## Status

- [x] Change detection, snapshot retention and failure records
- [x] A commit and push per repository, which limits the impact of a failure in large runs

## TODO

- [ ] Back up Git LFS objects and submodules
- [ ] Split out the scripts and add automated tests

The schedule is turned off in this repository. To use it, uncomment `schedule` in the workflow and fill in `repos.txt`.

## Directory Structure

```text
github-repo-snapshot/
├── .github/workflows/sync.yml
├── repos.txt
├── fork-repositories/
│   └── {owner}/
│       └── {repository}/
│           └── {YYYYMMDDTHHMMSSZ}-{full-commit-sha}/
│               └── 백업/
├── README.md
├── README.en.md
└── LICENSE
```

The `백업/` directory contains the files at the time of the snapshot, excluding the source repository's `.git` directory. Timestamps use UTC; the complete source commit SHA is used in folder names.

## Configuration

### 1. Repository List: `repos.txt`

```text
# All public repositories owned by sidnamo
sidnamo

# Format for a specific repository
# SidNamo/github-repo-snapshot
```

Use one entry per line. Empty lines and `#` comments are ignored. The manager repository itself (`SidNamo/github-repo-snapshot`) is excluded by the workflow. User entries retrieve public repositories owned by that user; organization entries retrieve the organization's public repositories.

### 2. Snapshot Retention: `.github/workflows/sync.yml`

```yaml
env:
  MAX_BACKUPS: "10"
```

After a new snapshot is created, older snapshot folders are deleted until at most `MAX_BACKUPS` remain for that repository. This limit applies to the current file tree; deleting folders does not immediately erase their data from Git history.

### 3. Schedule

```yaml
on:
  schedule:
    - cron: '17 * * * *'
  workflow_dispatch:
```

The schedule is commented out in this repository. Once enabled, it runs hourly at minute 17 (UTC). The same minute applies in Korea Standard Time. GitHub may delay or skip scheduled runs.

### 4. Permissions

The workflow commits and pushes backup files to this repository and therefore requires:

```yaml
permissions:
  contents: write
```

It uses the default `GITHUB_TOKEN`. Branch protection or repository policies may prevent automated pushes.

## Usage

- **Automatic:** Scheduled runs are enabled when `sync.yml` is on the default branch and GitHub Actions is enabled.
- **Manual:** Open [GitHub Actions](https://github.com/SidNamo/github-repo-snapshot/actions), choose **Hourly Repository Backup**, and select **Run workflow**.

### Backup Process

1. Read `repos.txt` and discover public repositories.
2. Retrieve the default branch's HEAD commit for each repository.
3. Skip if that SHA matches the newest snapshot.
4. Otherwise, clone the repository and copy its source files to a new timestamp/SHA directory.
5. Prune old snapshots, then commit and push once per repository.

A failure in one repository does not stop processing others. If the Git push for a repository fails, only that repository's new snapshot is missing. The workflow can be marked failed if any repository fails.

## Limitations and Notes

- Only the latest source files from the default branch are backed up. Full upstream Git history, other branches, Git LFS objects, submodule contents, release assets, and similar resources are not separately collected.
- Files deleted upstream are absent from **new** snapshots; older snapshots can remain until retention pruning removes them.
- If an upstream repository is deleted or made private, its existing snapshot folders are retained.
- GitHub repository-size, file-size, and Actions runtime limits apply.
- GitHub may disable scheduled workflows in inactive public repositories. Periodically check the Actions history.
- Copyright and licensing of copied source code remain with the respective original authors. The MIT license for this backup automation does not relicense third-party code.

## License

The backup automation project itself is licensed under the [MIT License](LICENSE). Backed-up source code remains subject to each original repository's license.

Copyright © 2026 sidnamo
