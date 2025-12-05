# Claude Code Quickstarts

A collection of ready-to-use templates, agents, and commands for Claude Code that help you start projects faster with built-in best practices.

## Contents

### CLAUDE.md Templates

Drop these into your project root to set Claude's behavior:

| Template | Use Case |
|----------|----------|
| **[Production Mode](CLAUDE%20TEMPLATES/CLAUDE.MD%20PRODUCTION/CLAUDE.md)** | Strict standards for maintainable, secure, production-ready code |
| **[Prototyping Mode](CLAUDE%20TEMPLATES/CLAUDE.MD%20PROTOTYPING/CLAUDE.md)** | Fast iteration with acceptable shortcuts for experiments and MVPs |

### Operational Modes

Append these to your CLAUDE.md or use standalone:

| Mode | Purpose |
|------|---------|
| **[Planning Mode](CLAUDE%20TEMPLATES/PLANNING_MODE.md)** | Structured requirements gathering before implementation |
| **[Teaching Mode](CLAUDE%20TEMPLATES/TEACHING_MODE.md)** | Explanations and learning-focused development |

### Custom Agents

Copy `.claude/agents/` to your project:

| Agent | Description |
|-------|-------------|
| **[Code Analyzer](/.claude/agents/code-analyzer.md)** | Security vulnerabilities, bad practices, and code quality analysis |

### Custom Commands

Copy `.claude/commands/` to your project:

| Command | Description |
|---------|-------------|
| **project-summary** | Generates a PROJECT_SUMMARY.md with structure and tech stack |
| **recent-changes** | Creates RECENT_CHANGES.md from git history |

## Usage

1. **Templates**: Copy the desired `CLAUDE.md` to your project root
2. **Agents**: Copy `.claude/agents/` folder to your project's `.claude/` directory
3. **Commands**: Copy `.claude/commands/` folder to your project's `.claude/` directory

## License

MIT

