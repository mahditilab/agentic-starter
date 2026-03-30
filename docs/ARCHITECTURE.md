# Architecture

This document describes the architecture of this agentic project.

## Overview

This is a modular, extensible architecture based on:
- **GitHub Copilot CLI** for agent orchestration
- **MCP Protocol** for tool integration
- **Spring AI** for LLM connectivity (when using Java)

## Components

### Agents
Specialized AI agents for specific tasks:
- Code Generator
- Documentation
- Code Reviewer

### Skills
Reusable capabilities:
- Git Workflow
- Testing
- Documentation

### MCP Servers
External tool integrations:
- GitHub (built-in)
- Google Drive (optional)
- Custom servers

## Data Flow

```
User Input
    ↓
Copilot CLI
    ↓
Agent Selection
    ↓
Agent Execution
    ↓
MCP Server Calls
    ↓
External APIs
    ↓
Result
```

## Extensibility

Add new agents:
1. Create `AGENTS/my-agent.md`
2. Define capabilities
3. Run `/agent` to select

Add new skills:
1. Create `SKILLS/my-skill.md`
2. Define operations
3. Run `/skills` to enable

Add MCP servers:
1. Update `mcp-config.json`
2. Run `/mcp`
3. Restart Copilot with `/restart`
