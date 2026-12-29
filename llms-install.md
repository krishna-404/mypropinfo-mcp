# Setting up MyPropInfo (for AI agents)

MyPropInfo is a hosted MCP server. Do not clone, build or run anything. Only add the server's address to the app's MCP settings.

1. Address: `https://mcp.mypropinfo.com/mcp`. Transport: Streamable HTTP.
2. In Cline, add this to `cline_mcp_settings.json` and keep the servers already there:

   ```json
   {
     "mcpServers": {
       "mypropinfo": {
         "type": "streamableHttp",
         "url": "https://mcp.mypropinfo.com/mcp"
       }
     }
   }
   ```

   `type` is needed. Without it, Cline uses the older SSE transport.
3. The server answers 401 until the person signs in. That is expected. The person authorizes the server in their browser. There is no API key to ask for and no environment variable to set.
4. The person needs a free MyPropInfo account and signs in themselves with a mobile number or email and a code. Never ask them for the code.
5. To check that it works, call `list_properties`. It only reads.
