# Design: Signal nmg-plugins on each push to main so releases reach claude.ai

**Issue**: #50
**Date**: 2026-12-08
**Status**: Approved
**Author**: Claude Code

## Overview

A workflow on `push` to `main` (and manual dispatch) reads `.claude-plugin/plugin.json`'s version and posts `repos/Nunley-Media-Group/nmg-plugins/dispatches` with `event_type: nmg-router-main-updated`. nmg-plugins' `record-plugin-release.yml` records a changed version and pins the commit; that catalog change starts claude.ai's sync. It mirrors nmg-sdlc's `sync-marketplace-pointer.yml`.

## Error and State Paths

- No `NMG_PLUGINS_DISPATCH_TOKEN`: the step exits 0 with a notice that nmg-plugins will not record the release until the secret is set (nmg-plugins no longer polls).
- An unchanged version: nmg-plugins records nothing.

## Change History

| Issue | Date | Summary |
|-------|------|---------|
| #50 | 2026-12-08 | Initial design |
