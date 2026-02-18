# Master Orchestrator

A meta-skill for Claude that acts as a routing and generation layer above all other skills and MCP servers.

## What it does

For every task, the orchestrator answers two questions:
1. **Does this need an external tool?** → Route to an MCP server
2. **Does this need a structured reasoning pattern?** → Route to a Skill (or generate one)

## Core Features

- **4-step decision engine**: Classify → MCP Resolution → Skill Resolution → Pipeline Orchestration
- **Skill self-generation**: Auto-creates new SKILL.md files for recurring patterns
- **Security hardening**: Checklist for safely adding MCP servers
- **Transport guidance**: Stdio vs SSE decision matrix
- **Redundancy check**: Native capabilities vs Skills vs MCP reference table

## Setup

1. Install [Claude Desktop](https://claude.ai/download)
2. Configure MCP servers in `claude_desktop_config.json`
3. Place `SKILL.md` in your skills directory
4. Tell Claude to read the skill file to internalize the routing logic

## Author

Adzry (architect) + Claude Opus 4.6 (drafter)