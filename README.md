# Agentic Starter Template

A minimal, production-ready base template for building agentic repositories with **GitHub Copilot CLI**, **Spring AI**, and **MCP servers**.

This template includes:
- ✅ Copilot instructions (AGENTS.md)
- ✅ MCP server configuration
- ✅ Skills setup
- ✅ Project structure
- ✅ Example agents
- ✅ GitHub workflow automation
- ✅ Documentation templates

Perfect for:
- Building AI agents
- Integrating MCP servers
- Extending Copilot CLI capabilities
- Creating agentic workflows

---

## Quick Start

### 1. Setup Copilot CLI

```bash
# Install Copilot CLI if not already installed
brew install copilot-cli
# or
npm install -g @github/copilot
```

### 2. Launch Copilot in this repo

```bash
copilot
```

First time? You'll be prompted to login:
```
/login
```

### 3. Initialize Agent Instructions

```
/init
```

This reads `AGENTS.md` and sets up the agent context for this repo.

### 4. Configure MCP Servers

```
/mcp
```

Browse and add MCP servers (e.g., GitHub, Google Drive, Jira, etc.)

### 5. Manage Skills

```
/skills
```

Install or manage skills for enhanced capabilities.

---

## Directory Structure

```
.
├── README.md                      # This file
├── AGENTS.md                      # Agent instructions and capabilities
├── AGENTS/
│   ├── code-generator.md          # Code generation agent
│   ├── documentation.md           # Documentation agent
│   └── code-reviewer.md           # Code review agent
├── SKILLS/
│   ├── git-workflow.md            # Git operations
│   ├── testing.md                 # Testing and QA
│   └── documentation.md           # Documentation generation
├── .github/
│   ├── copilot-instructions.md    # Copilot-specific instructions
│   ├── lsp.json                   # Language Server Protocol config
│   ├── workflows/
│   │   ├── agent-tests.yml        # Run agent tests
│   │   └── mcp-health.yml         # Check MCP server health
│   └── instructions/
│       ├── coding-standards.instructions.md
│       └── git-workflow.instructions.md
├── mcp-config.json                # MCP server configuration
├── src/                           # Your source code
├── docs/                          # Documentation
└── .gitignore
```

---

## Files Reference

### AGENTS.md
The main instruction file read by Copilot. Defines:
- Agent name and purpose
- Available tools and capabilities
- Context and constraints
- Workflow guidelines

### AGENTS/ Directory
Individual agent configuration files. Use these for specialized agents:
- `code-generator.md` — generates code from requirements
- `documentation.md` — generates and updates docs
- `code-reviewer.md` — performs code reviews

### SKILLS/ Directory
Reusable skill definitions that agents can use:
- `git-workflow.md` — Git operations (commit, branch, PR)
- `testing.md` — Running tests and QA
- `documentation.md` — Documentation generation

### mcp-config.json
Configuration for MCP servers. Example:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "YOUR_TOKEN"
      }
    },
    "google-drive": {
      "command": "java",
      "args": ["-jar", "/path/to/gdrive-mcp-server.jar"],
      "env": {
        "GDRIVE_TOKENS_PATH": "~/.config/google-drive-mcp/tokens.json"
      }
    }
  }
}
```

### .github/copilot-instructions.md
Repository-level instructions that Copilot CLI always loads. Useful for:
- Project-specific guidelines
- Code style and conventions
- Architecture decisions
- Team practices

### .github/lsp.json
Language Server configuration for enhanced code intelligence:

```json
{
  "lspServers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "fileExtensions": {
        ".ts": "typescript",
        ".tsx": "typescript"
      }
    }
  }
}
```

---

## Using Agents

### In Interactive Mode

```bash
copilot
```

Then:
```
/agent
```

Browse available agents and select one to use.

### From Command Line

```bash
copilot "Read the test results and create a summary"
```

Copilot will automatically select the appropriate agent based on context.

### Creating Your Own Agent

1. Create a new file in `AGENTS/`:
   ```bash
   touch AGENTS/my-custom-agent.md
   ```

2. Define the agent with `/agent` command or edit directly:
   ```markdown
   # My Custom Agent
   
   Purpose: [describe what this agent does]
   
   Capabilities:
   - Capability 1
   - Capability 2
   
   Constraints:
   - Constraint 1
   ```

3. Run `/agent` and select it.

---

## Using Skills

Skills are composable, reusable capabilities. Define them in `SKILLS/`:

### Example: Git Workflow Skill

```markdown
# Git Workflow Skill

## commit
Commit changes with a structured message:
- Format: [TYPE]: [description]
- Types: feat, fix, docs, test, refactor

## branch
Create a feature branch:
- Format: feature/[description]
- Always sync before creating

## pullrequest
Create a PR with:
- Clear title and description
- Link to issues
- Test summary
```

Use skills in prompts:
```
/skills
# Select "git-workflow"

# Then use it:
commit my changes with "feat: add new authentication"
```

---

## Setting Up MCP Servers

### Built-in MCP Servers

Copilot CLI includes a GitHub MCP server by default.

### Custom MCP Servers

Add your own MCP servers:

1. Edit `mcp-config.json`:
   ```json
   {
     "mcpServers": {
       "my-api": {
         "command": "node",
         "args": ["./my-mcp-server.js"],
         "env": {
           "API_KEY": "your-key"
         }
       }
     }
   }
   ```

2. In Copilot CLI:
   ```
   /mcp
   ```

3. Restart Copilot: `/restart`

---

## GitHub Workflow Automation

The repo includes example GitHub Actions workflows:

### agent-tests.yml
Runs automated agent tests:
```bash
# Trigger manually or on PR
gh workflow run agent-tests.yml
```

### mcp-health.yml
Monitors MCP server health:
```bash
gh workflow run mcp-health.yml
```

---

## Example Prompts

Once set up, try these prompts in Copilot CLI:

```
/plan
Write a function to parse CSV files with error handling

---

Generate comprehensive tests for the UserService class

---

Review the changes in src/ and suggest improvements

---

Create a README for the authentication module

---

Refactor the database connection logic following SOLID principles
```

---

## Next Steps

1. ✅ Read `AGENTS.md` to understand available agents
2. ✅ Review `SKILLS/` for available capabilities
3. ✅ Configure your MCP servers in `mcp-config.json`
4. ✅ Customize `.github/copilot-instructions.md` for your project
5. ✅ Create custom agents and skills for your use case
6. ✅ Set up GitHub Actions workflows

---

## Troubleshooting

### Agents not appearing

Run:
```
/init
/restart
```

### MCP server not connecting

Check configuration:
```
/mcp
```

Verify the server is running and accessible.

### Instructions not loading

Copilot looks for instructions in this order:
1. `.github/instructions/**/*.instructions.md` (repo root)
2. `AGENTS.md` (repo root)
3. `~/.copilot/copilot-instructions.md` (user home)

Ensure your files are in one of these locations.

---

## Resources

- **GitHub Copilot CLI Docs**: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
- **MCP Protocol Docs**: https://modelcontextprotocol.io
- **Spring AI Docs**: https://docs.spring.io/spring-ai/reference/

---

## Contributing

Contributions welcome! Areas to improve:
- Additional agent templates
- More skill examples
- MCP server integrations
- Documentation

---

## License

MIT

---

**Ready to get started?** Run `copilot` and type `/init` to begin!
