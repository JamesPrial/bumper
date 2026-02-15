---
description: Bump plugin version, update all files, generate changelog, tag, and push
argument-hint: "[major|minor|patch|X.Y.Z] (default: patch)"
allowed-tools:
  - Bash(git:*)
  - Read
  - Edit
  - Write
---

## Context

- Current plugin.json: !`cat .claude-plugin/plugin.json 2>/dev/null || echo "ERROR: .claude-plugin/plugin.json not found"`
- Git status: !`git status --porcelain 2>/dev/null || echo "ERROR: not a git repo"`
- Current branch: !`git branch --show-current 2>/dev/null`
- Latest tags: !`git tag --sort=-v:refname | head -5 2>/dev/null || echo "No tags"`
- Commits since last tag: !`git log $(git describe --tags --abbrev=0 2>/dev/null)..HEAD --oneline 2>/dev/null || git log --oneline 2>/dev/null || echo "No commits"`

## Your Task

Bump the plugin version and release it. Follow these steps exactly.

### 1. Parse Argument

The bump argument is: `$ARGUMENTS`

- If empty or `patch`: increment patch (1.2.3 → 1.2.4)
- If `minor`: increment minor, reset patch (1.2.3 → 1.3.0)
- If `major`: increment major, reset minor and patch (1.2.3 → 2.0.0)
- If it matches `X.Y.Z` pattern (digits separated by dots): use as exact version

### 2. Pre-flight Checks

- If `.claude-plugin/plugin.json` is missing or has no `version` field, STOP and tell the user.
- If there are uncommitted changes (from git status above), warn the user but continue.
- If this is not a git repository, STOP and tell the user.

### 3. Calculate New Version

Read the current version from the `plugin.json` context above. Apply the bump type to calculate the new version.

### 4. Update Files

Update these files using the Edit tool. For each file, read it first, then apply the edit.

**`.claude-plugin/plugin.json`**: Update the `"version"` field to the new version.

**`README.md`** (if it exists): Look for a shields.io version badge pattern like `version-X.Y.Z-` and update the version number. If no badge is found, skip this file silently.

**`CLAUDE.md`** (if it exists): Look for a version reference in parentheses like `(vX.Y.Z)` and update it. If no version pattern is found, skip this file silently.

### 5. Generate Changelog

Use the "Commits since last tag" context above to generate a changelog entry.

**If `CHANGELOG.md` exists**: Read it, then insert a new version section after the `## [Unreleased]` line. Categorize the commits into Keep a Changelog sections based on commit message semantics:
- **Added** - new features (commits starting with `feat:`, `add:`, or describing new functionality)
- **Changed** - changes to existing functionality (commits starting with `refactor:`, `update:`, `change:`)
- **Fixed** - bug fixes (commits starting with `fix:`)
- **Removed** - removed features (commits starting with `remove:`, `delete:`)
- **Other** - anything that doesn't fit above categories (use the section name that best fits)

Only include sections that have entries. Each commit becomes a bullet point. Strip conventional commit prefixes from the bullet text.

Format:
```
## [vX.Y.Z] - YYYY-MM-DD

### Added
- Description of addition

### Fixed
- Description of fix
```

**If `CHANGELOG.md` doesn't exist**: Create it with this header:

```
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [vX.Y.Z] - YYYY-MM-DD

### Added
- (entries here)
```

Use today's date in YYYY-MM-DD format.

### 6. Git Operations

Run these commands sequentially:

1. Stage only the files that were modified: `git add .claude-plugin/plugin.json README.md CLAUDE.md CHANGELOG.md` (only include files that exist and were actually changed)
2. Commit: `git commit -m "chore: release vX.Y.Z"`
3. Tag: `git tag vX.Y.Z`
4. Push: `git push && git push --tags`

### 7. Report

Tell the user what happened:
- Version: OLD → NEW
- Files updated (list only files that were actually modified)
- Tag created: vX.Y.Z
- Push status

Execute all of this using tool calls. Do not ask for confirmation - proceed through all steps automatically.
