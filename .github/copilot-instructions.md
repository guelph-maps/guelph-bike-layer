# Guelph Bike Layer

- Keep work scoped to this repository. Do not modify external projects unless separately requested.
- Follow [CLAUDE.md](../CLAUDE.md) for behavioral guidelines.
- Read [project context](../docs/context.md) before planning or changing code. Verify relevant notes against the current implementation.
- Keep context notes concise and update them when commands, architecture, or durable decisions change. Do not record secrets or transient session logs.
- When starting work on a GitHub issue, check its assignees. If nobody is assigned, assign the authenticated GitHub user (`gh issue edit <number> --repo <owner/repository> --add-assignee @me`) and verify it succeeded. Leave existing assignees unchanged, and do not assign the Copilot coding agent.
- Use the installed Spec Kit skills for specification-driven work; run `/speckit-clarify` and resolve its questions before `/speckit-plan`. Do not invent specifications for existing behavior merely to initialize the toolkit.