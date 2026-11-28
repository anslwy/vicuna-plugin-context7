# Context7 MCP Plugin for Vicuna

Gives your Vicuna Work sessions up-to-date, version-specific documentation and code examples for libraries and frameworks via the hosted [Context7](https://context7.com) MCP server (`https://mcp.context7.com/mcp`).

## Install

1. Open **Settings → Plugins → Explore** in Vicuna (v0.1.0+).
2. Click **Install** on **Context7**.
3. Click **Allow…** on the Context7 card to approve connecting to `https://mcp.context7.com/mcp`.
4. Enable `context7-docs` in the composer **MCP** menu (or click **Set default** to enable it for new Work sessions).

No local binaries, Node.js, or API key setup is required.

## Tools Provided

- `resolve-library-id`: resolves a package or library name to a Context7 library ID.
- `query-docs`: retrieves current documentation and code examples for a resolved library ID.
