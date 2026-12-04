# Model Context Protocol (MCP)

## Interview definition

**MCP** is a protocol for connecting AI applications to external capabilities and context. A **host** is the AI application, a **client** within the host maintains a connection, and a **server** exposes capabilities over that connection.

| Server primitive | Meaning | Example |
|---|---|---|
| Tool | Callable operation | Look up an issue or create a draft |
| Resource | Addressable data | Read a project document |
| Prompt | Reusable prompt template | Start a structured code review |

## Practical distinctions

- **Tool calling** is the application executing an operation selected by the model and feeding its result back. An application can expose built-in tools or discover tools from an MCP server.
- **Tool schema** describes the arguments a tool accepts. **Structured output** is a response constrained to a defined shape, such as JSON with required fields. Schema validation checks shape and declared constraints. The application still checks business rules and authorisation. For example, a valid issue ID can refer to an issue the caller cannot edit.
- **Transport** is how messages travel. Local servers commonly use standard input/output (`stdio`), while remote servers can use Streamable HTTP.
- Inspect each server's read and write capabilities. A tool's result feeds the model's context and can contain untrusted content.

## MCP server examples

| Server | When to use it |
|---|---|
| [Context7](https://github.com/upstash/context7) | Fetch library documentation and code examples. Ask for docs matching the version in your project. |
| [GitHub MCP Server](https://github.com/github/github-mcp-server) | Read an issue or inspect a pull request and its checks. Write actions depend on the connection's permissions. |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Navigate a browser and inspect the UI, such as reproducing a form validation issue in a local app. |

Related: [Permissions](Permission_Safety.md) · [Plugins](Plugins.md) · [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)
