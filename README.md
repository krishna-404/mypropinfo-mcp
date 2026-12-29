<img src="assets/logo.png" alt="MyPropInfo logo" width="96" height="96">

# MyPropInfo for AI apps

Keep your properties on a map and send each one to the right people, from your own AI app. Choose what each person sees and for how long, and ask who opened what.

This is the setup guide for the MyPropInfo MCP server. The server is hosted by us, so there is nothing to install or run. This repository holds the connection steps, the settings files and the logo. It does not hold the app's code.

| | |
|---|---|
| Address | `https://mcp.mypropinfo.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 in your browser. No API key. |
| Official MCP Registry | [`com.mypropinfo/mypropinfo`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.mypropinfo/mypropinfo) |
| Account | A free [MyPropInfo](https://mypropinfo.com) account |

## Try asking

- "Add my flat from this brochure and pin it at the project."
- "Forward the Baner 3BHK to Ravi for 15 days, details and photos only."
- "Who opened the properties I sent this week, and who is waiting for a reply?"

## Connect

Every app needs the same address. You sign in with your mobile number or email and a code, then choose what the app may do.

### Claude

Go to Settings, Connectors, Add custom connector. Paste `https://mcp.mypropinfo.com/mcp` and connect.

### Claude Code

```sh
claude mcp add --transport http mypropinfo https://mcp.mypropinfo.com/mcp
```

Then type `/mcp` inside Claude Code and follow the sign-in in your browser.

### ChatGPT

Open [chatgpt.com/plugins](https://chatgpt.com/plugins), press the plus, choose "Add custom MCP server", paste the address and choose OAuth.

### Cursor

Add this to `~/.cursor/mcp.json` for every project, or to `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "mypropinfo": { "url": "https://mcp.mypropinfo.com/mcp" }
  }
}
```

### VS Code

Run the command "MCP: Add Server", choose HTTP and paste the address, or add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mypropinfo": { "type": "http", "url": "https://mcp.mypropinfo.com/mcp" }
  }
}
```

### Gemini CLI

```sh
gemini extensions install https://github.com/krishna-404/mypropinfo-mcp
```

Then run `/mcp auth mypropinfo` inside Gemini CLI to sign in.

### Cline

Add this to `cline_mcp_settings.json`, then authorize it in your browser when Cline asks:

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

### Any other app

Any app that supports remote MCP servers with OAuth sign-in works the same way: paste the address, then sign in.

## What it can do

| Area | Examples of tools |
|---|---|
| Properties | `list_properties`, `search_properties`, `create_property`, `update_property`, `get_property_link` |
| Photos and documents | `upload_media`, `add_media_from_url`, `list_document_pages`, `add_photos_from_document`, `set_cover_photo` |
| Forwarding | `preview_forward`, `forward_property`, `change_forward`, `renew_forward`, `revoke_forward` |
| Activity | `get_alerts`, `get_portfolio_analytics`, `get_property_analytics`, `list_requests`, `answer_request` |
| Contacts and notes | `list_contacts`, `save_contact`, `list_notes`, `add_note` |
| Groups and broadcast lists | `list_groups`, `create_group`, `list_group_members`, `get_group_link` |
| Units in a project | `get_units`, `set_units`, `set_unit_status` |

## What you allow

You choose this when you connect, separately for each app:

- **Read** your properties, contacts, forwards, alerts and analytics. This is always on.
- **Add and change** properties, contacts, notes, photos and documents.
- **Forward** properties and answer requests. Forwarding spends credits and messages people, so the app shows you the cost and what the person will see, and you confirm first.

You can take a permission away or disconnect an app at any time from your [profile](https://app.mypropinfo.com/profile), under Connected apps.

## Privacy

- The people you send a property to are told what you can see. The property's page says so under your name, and the [Privacy Policy](https://mypropinfo.com/privacy-policy#forwards) lists it.
- Photos and documents that other people forwarded to you never pass through a connected app.
- A connected app cannot change your sign-in, mobile number or email, and cannot delete your account.
- Your conversation stays in your AI app. MyPropInfo gets only what the app sends to a tool.

## Help

- Full guide: [mypropinfo.com/help/connected-apps](https://mypropinfo.com/help/connected-apps)
- Contact: [mypropinfo.com/contact](https://mypropinfo.com/contact)
- [Privacy Policy](https://mypropinfo.com/privacy-policy) and [Terms](https://mypropinfo.com/terms)

## License

The text and settings files here are under the [MIT License](LICENSE). The MyPropInfo name and logo are not part of that license. MyPropInfo is made by Hexatech Hub Solutions LLP, India.
