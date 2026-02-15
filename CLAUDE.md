# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Claude Code plugin (v0.1.0) for bumping plugin versions. Provides a single `/bump` command that updates version strings across `plugin.json`, `README.md`, and `CLAUDE.md`, generates a changelog from commits, tags, and pushes.

## Plugin Structure

```
bumper/
├── .claude-plugin/plugin.json    # Plugin manifest
├── commands/
│   └── bump.md                   # /bump command
├── CLAUDE.md
└── README.md
```

## Version Patterns

The `/bump` command searches for and updates these patterns in the target plugin:

- **plugin.json**: `"version": "X.Y.Z"` — JSON string value
- **README.md**: `version-X.Y.Z-` — shields.io badge URL segment
- **CLAUDE.md**: `(vX.Y.Z)` — parenthesized version in overview text
