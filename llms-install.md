# Installing Nemus for an AI agent

Nemus is a hosted remote MCP server. There's nothing to download or build, and no API key.

1. Add a remote MCP server named `nemus` with URL `https://api.nemus.fyi/mcp` (Streamable HTTP).

   For clients that use an `mcpServers` JSON config:

   ```json
   {
     "mcpServers": {
       "nemus": {
         "type": "streamableHttp",
         "url": "https://api.nemus.fyi/mcp"
       }
     }
   }
   ```

2. Connect. The client opens a browser window to sign in to Nemus with OAuth. A free account works: https://app.nemus.fyi.

3. Check it works by calling the `list_projects` tool.

Don't ask the user for an API key or token: sign-in happens in the browser.
