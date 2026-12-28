# Development Artifact Cleanup 0.3.2

## Changes

- Block execution and reject evidence when the selected snapshot lacks a timezone or postdates the audit. Previously, a receipt could report success for a snapshot dated after approval.
- Check the workspace and DerivedData against the same ownership boundary during live inspection and offline evidence review. Reject the filesystem root and paths into Git metadata.
- Report incomplete XML property lists and unresolved cache links as blocked audits. Read NUL-delimited Git worktree entries without trimming checkout names.

## Compatibility

The command names and authorization model remain unchanged. Preserve inconsistent historical evidence for review. Pinned installations and automations require a separate update.

## Validation

Tests use disposable Git repositories and Xcode fixtures. They cover normal audits, rejected approvals, native staging and recovery, and read-only evidence review. The installation test compares the packaged resources for Claude Code, GitHub Copilot, Cursor and Codex.
