# Installing the OnyxMetric MCP server

OnyxMetric is a hosted remote MCP server. Do not clone, build or run anything.

1. Add a remote server named `onyxmetric` with URL `https://app.onyxmetric.com/api/mcp` and Streamable HTTP transport.
2. Leave authentication on OAuth and finish the sign-in in the browser.

```json
{
  "mcpServers": {
    "onyxmetric": {
      "url": "https://app.onyxmetric.com/api/mcp"
    }
  }
}
```
