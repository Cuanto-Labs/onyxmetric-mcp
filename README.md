<p align="center"><img src="assets/icon.png" width="96" alt="OnyxMetric"></p>

# OnyxMetric MCP server

Read and manage OnyxMetric web analytics: traffic, errors, funnels, goals, sites and segments.

This is a hosted remote server. There is nothing to install or run.

| | |
|---|---|
| Server URL | `https://app.onyxmetric.com/api/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, in your browser |
| Registry name | `com.onyxmetric/mcp` |

## Connect

**Claude Code**

```bash
claude mcp add --transport http onyxmetric https://app.onyxmetric.com/api/mcp
```

Then run `/mcp` and finish the sign-in in your browser.

**Cursor and other clients**

```json
{
  "mcpServers": {
    "onyxmetric": {
      "url": "https://app.onyxmetric.com/api/mcp"
    }
  }
}
```

**Claude and ChatGPT:** add a custom connector, paste the server URL, choose OAuth and sign in.

## Try it

- Where did my visitors come from in the last 30 days, and which five pages got the most views?
- Show my signup funnel for this month and tell me which step loses the most people.
- What new JavaScript errors appeared this week?

## Access

You need an OnyxMetric account. Access never goes beyond your own role, and you can disconnect at any time.

[Docs](https://onyxmetric.com/docs/mcp) · [Privacy](https://onyxmetric.com/privacy) · Support: support@onyxmetric.com

This repository holds the listing for the hosted server. The server's source is not public.

## Network and credentials

The plugin calls one address, `https://app.onyxmetric.com/api/mcp`. It ships no scripts or hooks and needs no API key or environment variable. Sign-in is OAuth in your browser.

## License

The files in this repository are under the [MIT License](LICENSE). The hosted OnyxMetric service, its name and its logo are not; use of the service is governed by the [OnyxMetric terms](https://onyxmetric.com/terms-and-conditions).

Published by Cuanto Labs LLC.
