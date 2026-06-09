# OpenClaw Private Assistant Workspace Template

English | [日本語](./README.ja.md)

A clean, publishable starter template for building a private OpenClaw assistant workspace.

This repository is designed for people who want a structured personal assistant setup without exposing private memory, local runtime state, or environment-specific secrets.

## Overview

Use this template when you want a reusable assistant workspace structure that is safe to publish, easy to customize, and clearly separated from private memory and local runtime files.

## What this template includes

- `IDENTITY.md` — assistant identity and role
- `SOUL.md` — tone, behavior, and writing style
- `USER.md` — user profile and working preferences
- `AGENTS.md` — domain-specific role guidance
- `TOOLS.md` — local environment notes
- `HEARTBEAT.md` — optional periodic checks
- `.gitignore` — excludes private state and common secrets

## Why use this template

This layout helps you separate:

- public, reusable assistant configuration
- private memory and local runtime files
- identity/tone setup
- domain-specific guidance for ongoing work

It is suitable as a starting point for research, strategy, writing, founder support, or other private knowledge-work assistants.

## Quick start

1. Clone this repository.
2. Edit:
   - `IDENTITY.md`
   - `USER.md`
   - `SOUL.md`
   - `AGENTS.md`
   - `TOOLS.md`
3. Remove or rewrite `BOOTSTRAP.md` if it is no longer needed.
4. Keep private notes in `memory/` locally only.
5. Review git history before publishing your own fork.

## Public repo safety checklist

Before making your own workspace public, review and remove:

- personal names
- client, patient, or collaborator information
- internal project details
- patent or legal strategy notes
- API keys, tokens, private URLs, hostnames, and device names
- local runtime files and memory archives

## GitHub description suggestion

> A clean OpenClaw workspace template for private AI assistants.

## Suggested topics

`openclaw` `ai-assistant` `workspace-template` `personal-ai` `prompt-engineering` `knowledge-work`

## License

MIT
