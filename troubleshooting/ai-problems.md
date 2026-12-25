---
description: Fix an AI Assistant that's missing from the Customizer or won't change something, an accepted change that isn't on the site, and an AI app that won't connect over MCP.
---

# AI Assistant and MCP Problems

The AI Assistant and the MCP connection share one switch, **AI**, in **Kalium** -> **Settings** -> **AI & MCP**. Both need WordPress 7.2 or later.

### There's no AI Assistant in the Customizer

1. Check that the site runs WordPress 7.2 or later. On older versions **Kalium** -> **Settings** -> **AI & MCP** is missing too.
2. Check that **AI** and **AI Assistant** are on in **Kalium** -> **Settings** -> **AI & MCP**.
3. If both are on, a plugin or your host has turned AI off for WordPress. Ask your host.

The section is there but asks for a provider or a subscription: see [What it needs](../getting-started/ai-assistant.md#what-it-needs).

### The builders have no wand

The wand shows once an AI provider is connected. Connect one in **Settings** -> **Connectors**, then reload the Customizer.

### The assistant says it can't change something

That area is unchecked for this chat. Click the gear, **Chat Settings**, and check it under **Scope**. **Typography** and **Code Snippets** are listed for administrators only.

### The assistant doesn't seem to know Kalium

It answers questions about the theme from Kalium's documentation, which the site downloads in the background once the license is active and a provider is connected. Activate the license, open any admin page, and ask again a few minutes later.

### A change I accepted isn't on the site

Read the line under the answer.

| The line | What's left to do |
| --- | --- |
| **Goes live when you publish** | Click **Publish** |
| **Saved as a draft** | Enable the part in **Kalium** -> **Template Parts**, or assign the new menu to a location in **Appearance** -> **Menus** |
| **Live on your site.** | [Clear your caches](README.md#the-four-checks) |

See [Reviewing Changes](../getting-started/ai-reviewing-changes.md).

### An AI app doesn't connect over MCP

| What you see | What to do |
| --- | --- |
| No **Connect over MCP** steps | Turn on **AI**. If **AI & MCP** is missing too, update WordPress to 7.2 or later |
| "Application passwords are not available on this site." | WordPress needs `https://` for them. A security plugin or your host can also turn them off |
| "401" or "Unauthorized" | Check that the value you copied doesn't still read `APPLICATION_PASSWORD` or `BASE64_CODE`. If it does, paste the password into **Connect over MCP** and copy the value again. Then check that the password wasn't revoked. If both are right, ask your host to pass the `Authorization` header to PHP |
| "rest_no_route", or a web page where an answer should be | Check that MCP Adapter is active. Then go to **Settings** -> **Permalinks**, click **Save Changes**, and copy the values from **Connect over MCP** again |
| It connects, and lists nothing from Kalium | Check that **AI** is on and start a new chat. The address the app has should end in `mcp/kalium` |
| It reads the site and can't change it | The Kalium license isn't active, or the user you connected isn't an administrator |
| A button in the steps does nothing | Paste the application password first. Claude Code, Cursor and VS Code also have to be installed on this computer |
| Claude Desktop says "npx" wasn't found | Install [Node.js](https://nodejs.org), then quit and reopen Claude Desktop |
| The site runs on your own computer | Claude on the web can't reach it. Use an app installed on your computer |

See [Connect AI Apps](../getting-started/connect-ai-apps.md).
