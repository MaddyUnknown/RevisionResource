# Plugins

- **Plugin** — A package that a host installs and loads as a unit.
- **Marketplace** — A catalog that tells a host where to find installable packages.
- In Claude Code, a plugin can bundle skills, agents, hooks, and MCP servers. Use packaging when you need to distribute related components together.
- Before installing, check the publisher, included components, hooks, and permissions. Review changes when updating a package.

| Need | Mechanism |
|---|---|
| Reuse a procedure | [Skill](Skills.md) |
| Connect an external capability | [MCP server](MCP.md) |
| Trigger automation at a lifecycle event | [Hook](Claude_Code_CLI.md#hooks-and-code-navigation) |
| Distribute components together | Plugin |

Reference: [Claude Code plugins](https://code.claude.com/docs/en/plugins/overview)
