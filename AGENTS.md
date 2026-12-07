# Kelper plugin — Agent Guide

> **Maintenance note:** `CLAUDE.md` is a one-line `@AGENTS.md` import of this file. Edit `AGENTS.md`; never edit `CLAUDE.md`.

The public Claude plugin for Kelper, and its marketplace. The app and its connector live in a separate private repository; this one holds only what Claude installs. It follows the kbc skill `plugin-manage`: one public plugin repository per app.

**This repository is public, and all rights reserved** (see `LICENSE`): people may install and use the plugin, and nothing more. Nothing personal goes in it: no one's names, pets, places, or household details in examples, and no credentials. Examples use made-up names.

## Every change

1. **Bump `version`** in `plugin/.claude-plugin/plugin.json`: patch for wording, minor for a new skill or behavior, major when a skill is removed or renamed. Without a bump the sync never fires.
2. **Validate:** `claude plugin validate .` and `claude plugin validate plugin`.
3. **Land it on `main`.** Say in the handoff which version shipped.

Rules every caller needs (what a tool saves, what it never does) belong in the connector's instructions in the app's repository, which deploy on their own. This skill carries how a task goes and how it sounds.

Write American English. Commit messages end with the attribution line the session gives.
