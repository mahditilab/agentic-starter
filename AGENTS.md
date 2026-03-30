# Agentic Repository Instructions

This repository is configured for **GitHub Copilot CLI** agents. Copilot will use these instructions to understand the project context and available capabilities.

---

## Project Overview

- **Purpose**: Base template for building agentic workflows with Copilot CLI and MCP servers
- **Language**: Multi-language (Python, JavaScript/TypeScript, Java, Go)
- **Primary Tools**: GitHub Copilot CLI, Spring AI, MCP Protocol
- **Architecture**: Modular, extensible agent architecture

---

## Available Agents

### 1. Code Generator Agent
**Purpose**: Generate code from requirements and specifications

**Capabilities**:
- Parse requirements and translate to code
- Generate boilerplate and scaffolding
- Create tests alongside code
- Support multiple languages

**When to use**:
```
/agent
# Select: Code Generator

Generate a REST API endpoint for user authentication with JWT tokens
```

### 2. Documentation Agent
**Purpose**: Generate and maintain comprehensive documentation

**Capabilities**:
- Generate README files
- Create API documentation
- Write architecture guides
- Maintain changelog

**When to use**:
```
Document the payment processing flow with examples
```

### 3. Code Reviewer Agent
**Purpose**: Analyze code and provide detailed feedback

**Capabilities**:
- Review code for bugs
- Check adherence to coding standards
- Suggest performance improvements
- Verify security best practices

**When to use**:
```
/review
# Reviews staged changes in the repo
```

---

## Available Skills

### Git Workflow Skill
**Capabilities**:
- `git commit` - Commit with structured messages
- `git branch` - Create feature branches
- `git pr` - Create pull requests
- `git merge` - Merge branches with checks

**Usage**:
```
commit "feat: add user authentication"
```

### Testing Skill
**Capabilities**:
- `run-tests` - Execute test suite
- `write-tests` - Generate test cases
- `coverage` - Check test coverage

**Usage**:
```
/skills
# Select: testing

Write tests for the UserService class
```

### Documentation Skill
**Capabilities**:
- `generate-docs` - Create documentation
- `update-docs` - Update existing docs
- `api-docs` - Generate API reference

---

## MCP Servers

This repo is configured to use:

- **GitHub MCP** (built-in) — Access repositories, issues, PRs
- **Google Drive MCP** (optional) — Read/write Google Docs, Sheets, Slides
- **Custom MCP Servers** — Configure in `mcp-config.json`

Configure with:
```
/mcp
```

---

## Project Structure & Context

```
.
├── AGENTS.md                    # This file
├── AGENTS/                      # Agent definitions
├── SKILLS/                      # Skill definitions
├── .github/
│   ├── copilot-instructions.md  # Repo-specific instructions
│   └── workflows/               # GitHub Actions
├── mcp-config.json              # MCP server config
├── src/                         # Source code
└── docs/                        # Documentation
```

---

## Coding Standards

- **Style**: Follow language-specific conventions (PEP 8 for Python, Google Style for Java/Go)
- **Testing**: Minimum 80% code coverage
- **Documentation**: Every public API must be documented
- **Commits**: Use conventional commits (feat:, fix:, docs:, test:, refactor:)
- **Security**: Regular dependency updates, no secrets in code

---

## Workflow Guidelines

### Before Starting Work

```
/plan
# Describe what you want to build
```

Copilot will create an implementation plan with steps and dependencies.

### During Development

Use agents and skills:
```
/agent          # Select a specific agent
/skills         # Manage available skills
/review         # Run code review
/diff           # See your changes
```

### Before Committing

```
/review
# Get feedback on changes

# Then commit:
git commit -m "feat: add new feature"
```

### Creating PRs

```
/pr
# Create or manage pull requests
```

---

## Constraints & Limitations

- ❌ Do not commit secrets or credentials
- ❌ Do not modify `AGENTS.md` without discussion
- ❌ Do not disable MCP servers without reason
- ✅ Always run tests before committing
- ✅ Always document public APIs
- ✅ Always follow conventional commits

---

## How to Add Custom Agents

1. Create a file in `AGENTS/`:
   ```bash
   touch AGENTS/my-agent.md
   ```

2. Define the agent:
   ```markdown
   # My Custom Agent
   
   **Purpose**: [what it does]
   
   **Capabilities**:
   - Capability 1
   - Capability 2
   
   **When to use**:
   ```
   my-task-description
   ```
   ```

3. Make it available:
   ```
   /agent
   ```

---

## How to Add Custom Skills

1. Create a file in `SKILLS/`:
   ```bash
   touch SKILLS/my-skill.md
   ```

2. Define operations:
   ```markdown
   # My Skill
   
   ## operation-1
   Description and usage
   
   ## operation-2
   Description and usage
   ```

3. Enable it:
   ```
   /skills
   ```

---

## Useful Commands

| Command | Purpose |
|---------|---------|
| `/init` | Initialize Copilot instructions |
| `/agent` | Browse and select agents |
| `/skills` | Manage skills |
| `/mcp` | Configure MCP servers |
| `/plan` | Create an implementation plan |
| `/review` | Run code review |
| `/diff` | View changes |
| `/pr` | Manage pull requests |
| `/restart` | Restart Copilot CLI |
| `/help` | Show help |

---

## Example Workflows

### Building a New Feature

```
/plan
Build a new authentication system with OAuth2

[Copilot creates a plan]

# Then use the Code Generator:
/agent → Code Generator

Generate the OAuth2 login endpoint

# When done, review:
/review

# And commit:
git commit -m "feat: add OAuth2 authentication"
```

### Documenting Code

```
/agent → Documentation Agent

Write a comprehensive README for the authentication module
```

### Reviewing Code

```
/review

# Or manually:
/agent → Code Reviewer

Review src/auth.ts for security issues and performance
```

---

## Getting Help

1. Run `/help` in Copilot CLI
2. Check [GitHub Copilot CLI Docs](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)
3. Review `AGENTS/` and `SKILLS/` directories
4. Check `.github/copilot-instructions.md` for project-specific info

---

**You're ready to use Copilot agents!** Start with:
```
copilot
/init
/plan
```
