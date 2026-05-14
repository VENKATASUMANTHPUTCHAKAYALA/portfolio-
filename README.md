# AI-Driven Development Setup

This repository documents the installation, configuration, and integration of AI-assisted development tools, with a focus on **Cursor**, **Claude Code**, and **Codex**.

## Tech stack and tools

| Area | Choice |
|:--- |:--- |
|**IDE** | Cursor |
| **AI extensions** | Claude Code, Codex |
| **Version control** | Git / GitHub  |

## Implementation steps

1. **Initialize Cursor** — Install Cursor and sync environment settings (themes, keybindings, workspace preferences) so the editor matches your workflow.
2. **Configure AI extensions** — Set up Claude Code and Codex for autocomplete, explanations, and refactoring support.
3. **Authenticate** — Sign in with OAuth (or the provider’s flow) so the extensions can access models and your account safely.

## Troubleshooting & Solutions

-**Issue:**Claude Code failed to install on first attempt.
-**Solution:**Restarted Cursor and refereshed the extensions;installation succeeded.
-**Issue:**NO manual "Sign In" button visible.
-**Solution:**Verified that Cursor handled OAuth automatically as the AI chat was already functional.