# Connect an agent to Slyfar

Slyfar runs a Streamable HTTP MCP server on your computer. Use a client running on that same computer. Keep the server on the loopback address.

## 1. Prepare a workspace

1. [Install Slyfar](https://slyfar.com/download/), enter your licence key and start the background service.
2. Follow the [Google setup guide](https://slyfar.com/guide/#google). Add a site, select its Search Console property and let the initial snapshot finish. Link Google Analytics 4 if you want organic sessions and landing pages too.
3. Open **Settings › Agents and MCP**. Check that **MCP listening** appears and note the address. Use **Test connection** in MCP Command Centre to check the local endpoint. The examples use `http://127.0.0.1:43287/mcp`. Substitute the address from Settings if it differs.
4. Under **Token label and access**, give the token a label, leave **Read only** selected and choose **Create Token**. Save the token straight away. It is shown once.

A read token covers the whole workspace. Asking the agent about a single site narrows the task, but the token can still read the other sites. Create separate tokens for each trusted client.

## 2. Choose a client

Copy one of the examples below into your **private user configuration**. Replace `<slyfar-bearer-token>` there with the token. Keep the `Bearer` prefix and the space after it. Leave existing server entries in place. Keep the file readable by your own account and the token out of chat, shared folders, shell history and commits.

### Claude Code

Merge the `slyfar` entry under `mcpServers` in `~/.claude.json`. The `type` field tells Claude Code to use HTTP. Restart Claude Code and open `/mcp` to check the connection.

```json
{
  "mcpServers": {
    "slyfar": {
      "type": "http",
      "url": "http://127.0.0.1:43287/mcp",
      "headers": {
        "Authorization": "Bearer <slyfar-bearer-token>"
      }
    }
  }
}
```

[JSON template](config/claude-code.json) · [Claude Code MCP documentation](https://code.claude.com/docs/en/mcp)

### Codex

Add this table to `~/.codex/config.toml`. If the table already exists, update it in place.

```toml
[mcp_servers.slyfar]
url = "http://127.0.0.1:43287/mcp"
http_headers = { Authorization = "Bearer <slyfar-bearer-token>" }
tool_timeout_sec = 300
```

[TOML template](config/codex.toml) · [Codex MCP documentation](https://developers.openai.com/codex/mcp/)

### Cursor

Merge the `slyfar` entry under `mcpServers` in `~/.cursor/mcp.json`. Use your user settings to keep the token outside the project.

```json
{
  "mcpServers": {
    "slyfar": {
      "url": "http://127.0.0.1:43287/mcp",
      "headers": {
        "Authorization": "Bearer <slyfar-bearer-token>"
      }
    }
  }
}
```

[JSON template](config/cursor.json) · [Slyfar’s Cursor guide](https://slyfar.com/agents/#cursor)

## 3. Verify the connection

Restart the agent after changing its configuration. In **First read**, select its profile and copy the check into your agent. You can also ask it directly.

> Use Slyfar’s `sites_find` to look for example.com. Tell me whether Search Console and Analytics are linked. Don’t run a snapshot or make changes.

Use your own domain. Look for **Read verified** and the successful call under **First read**. The connection test checks the local server. Only a successful agent read with the selected profile verifies that profile. Once the site matches, ask for [one weekly priority](EXAMPLES.md#choose-one-investigation) or [trace a decline](EXAMPLES.md#investigate-a-decline). A read-only profile can propose a Work Order in chat. You can keep the profile read-only throughout the review and open the investigation yourself in the desktop app.

| Symptom | Next check |
| --- | --- |
| Server unreachable | Check **MCP listening**, the port and the `/mcp` path. A remote runtime has a different loopback address. |
| Access refused | Check the token, the space after `Bearer` and the grant. If you lost a token, revoke it, create another and update the private configuration. |
| Tool missing | Restart the client to refresh tool discovery and compare the installed app version with [the tool reference](TOOLS.md). |
| Site missing or figures unavailable | Confirm the workspace and property selection in the app. Check the dates and collection status before treating a missing figure as zero. |

For more help, see the [connection guide](https://slyfar.com/search-console-mcp/#connect). When reporting a problem, remove tokens, account details, client names and site data.

## Try a decision

Once `sites_find` returns your site, try [one priority](EXAMPLES.md#where-should-i-spend-my-next-hour). Check the through date and ask why Slyfar recommends investigating or waiting. Copy the `opportunity_watch` arguments to repeat the same page check later. Both reads work with a read-only agent profile.
