# Connect an AI assistant

Connect Communal to an AI assistant such as Claude, and you can ask it in plain language to look things up and make changes for you: "Who signed up for Tuesday's session?", "Mark Sam present", "Send Maria her membership card". The assistant signs in as you, so it can only do what your Communal role allows. See [What AI assistants can do](./mcp-tools.md) for the full list.

Communal connects to assistants through a remote [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server. Claude (web, desktop and mobile) is the easiest place to start; developer tools such as Claude Code, Cursor and VS Code work too.

## Before you start

- **A Communal account** at an organization that uses Communal. You sign in with your normal Communal email and password, or with Google.
- **External AI connections turned on** for that organization. An administrator can check this in Communal under **Settings → People → Allow external AI connections**.
- **The right role.** The assistant can only do what you can do. A member sees their own records; a manager sees what their role covers.

## Server details

| | |
|---|---|
| **URL** | `https://mcp.getcommunal.com/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth: you sign in to Communal in a browser; no API key required |

The URL is the same for every organization. You choose the organization when you sign in. If you connected earlier with your organization's own address (`https://<your-subdomain>.getcommunal.com/mcp`), that connection keeps working.

## Connect Claude

1. In Claude, open **Settings → Connectors** and choose **Add custom connector**.
2. Enter the name `Communal` and the URL `https://mcp.getcommunal.com/mcp`, then select **Connect**.
3. Sign in with your Communal email and password, or choose **Continue with Google**.
4. If your email belongs to more than one organization, pick the one to connect.
5. Check the organization's name on the approval page, then approve.

Start with a question that only reads, such as "Which programs do we have in Communal?"

Each connection reaches one organization. To switch, disconnect Communal in Claude's connector settings and connect again.

## Other apps

There is no key or secret to configure, so these config files are safe to commit.

### Claude Code

```bash
claude mcp add --transport http communal https://mcp.getcommunal.com/mcp
```

Run `/mcp` and choose the server to start the sign-in. Add `--scope project` to share it with your team through a committed `.mcp.json` — each person authenticates as themselves. The equivalent JSON:

```json
{
  "mcpServers": {
    "communal": {
      "type": "http",
      "url": "https://mcp.getcommunal.com/mcp"
    }
  }
}
```

### Cursor

Create `~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` for one:

```json
{
  "mcpServers": {
    "communal": {
      "url": "https://mcp.getcommunal.com/mcp"
    }
  }
}
```

Cursor shows the server as needing authentication until you complete the sign-in from its MCP settings.

### VS Code

Create `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "communal": {
      "type": "http",
      "url": "https://mcp.getcommunal.com/mcp"
    }
  }
}
```

### Other clients

Any client supporting remote MCP servers over streamable HTTP with OAuth works. Register the URL and, if the client asks for a transport, choose HTTP — there is no command to run and nothing to install. Clients that cannot perform an OAuth browser flow cannot connect.

## Authentication

The server uses OAuth. The first time your client connects, it opens Communal in a browser, you sign in, and you approve access for that client. The client stores the resulting token and refreshes it as needed; you re-authenticate only when access expires or is revoked.

What this means in practice:

- **You act as yourself.** The assistant reaches exactly what your Communal user can reach, and no more. Permissions follow your role.
- **No secrets in config.** Nothing above contains a credential, so `.mcp.json`, `.cursor/mcp.json`, and `.vscode/mcp.json` can all be committed without leaking anything.
- **Each teammate signs in separately.** A shared config gives everyone the server, not each other's access.

API keys are not used for MCP. They remain the way to authenticate direct HTTP calls to the REST API — see [Authentication](./authentication.md).

## What the assistant can do

[What AI assistants can do](./mcp-tools.md) lists every action in plain language, and the [MCP tool reference](./mcp-tool-reference.md) gives developers each tool's parameters and REST operation. Once connected, your client also lists the tools — `/mcp` in Claude Code, or the MCP panel in Cursor and VS Code.

Assume the assistant can **change data**, not just read it — creating and archiving records, or sending membership cards, for example. Review tool calls before approving them, or use a client mode that prompts for each one. What an assistant can do is bounded by your own Communal role, so if you want a narrower blast radius, sign in as a user with narrower access.

## Things to ask for

- "Which memberships expire before the end of January, and which won't renew on their own?"
- "Who is signed up for Beginner Pottery on Thursday?"
- "Copy Fall Swim Lessons for winter, starting January 11. Show me the preview first."
- "Mark everyone present at Tuesday's practice except Leo and Priya."

Many changes come back as a preview first. Nothing is saved until you tell the assistant to apply it.

## Turn it off

- **Your own connection:** disconnect Communal in your assistant's connector settings.
- **Someone else's connection:** a user manager can revoke it in Communal under **Settings → People**.
- **Everyone's connections:** an administrator can turn off **Allow external AI connections** in the same place. Existing connections stop working straight away.

## Your data

When you ask a question, Communal sends the records needed to answer it to the assistant you connected, and that company's terms cover what happens to them there. Communal logs which action ran, who ran it and whether it worked, but not the values that were sent. See our [privacy policy](https://getcommunal.com/privacy).

## Get help

Email [help@getcommunal.com](mailto:help@getcommunal.com).

## Troubleshooting

| Symptom | Cause |
|---------|-------|
| The client reports the server needs authentication | The OAuth flow has not been completed, or the token expired. Re-run the sign-in from your client's MCP settings (`/mcp` in Claude Code). |
| The client cannot reach the server | Check the URL is exactly `https://mcp.getcommunal.com/mcp`. |
| Your organization is not listed after you sign in | External AI connections are turned off there, or you use a different email for it. Ask your Communal administrator. |
| An action is refused | Your Communal role does not permit it. Roles are managed in Communal, not in the MCP client. |
| The server connects but exposes no tools | The client registered it as a stdio/command server. Re-add it as a remote HTTP server. |
