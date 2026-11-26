# Installing Zoxron MCP (instructions for AI agents)

Zoxron MCP is a **hosted remote MCP server**. There is nothing to clone, build or run locally.

- Endpoint: `https://zoxron.com/mcp`
- Transport: Streamable HTTP
- Auth: OAuth 2.1 (dynamic client registration, PKCE), or a personal Bearer token

Discovery works without signing in: `initialize` and `tools/list` answer anonymously, so you can
show the user the available tools first. Every tool call needs the user's free account.

## Step 1: the user creates a free account

Ask the user to sign up at https://zoxron.com/connect (email and password) and confirm the email.
Do not create the account for them.

## Step 2: add the server to the client

### Cline (and any client that launches stdio servers)

Add this to the MCP settings file (`cline_mcp_settings.json`). `mcp-remote` bridges to the hosted
endpoint and opens the browser once for the OAuth sign-in:

```json
{
  "mcpServers": {
    "zoxron": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://zoxron.com/mcp"],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

### Clients with native remote MCP support

Use the URL `https://zoxron.com/mcp` with type Streamable HTTP and OAuth.

Claude Code:

```bash
claude mcp add --transport http zoxron https://zoxron.com/mcp
```

### Token instead of OAuth

The user can mint a personal token (valid 30 days) at https://zoxron.com/connect and pass it as
`Authorization: Bearer <token>`.

## Step 3: verify

Call the `banner` tool. It returns the Zoxron wordmark and confirms the authenticated connection works. Then `workflow` shows the step order for what the user wants to do.

## Safety notes for the agent

- Tools that change a server run as a preview first (`dry_run`). Show the preview to the user and
  run for real only after the user confirms.
- The user's server, data and SSH keys stay with the user. Never ask the user to paste passwords
  into the chat; the tools tell you how credentials are handled.
