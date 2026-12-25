---
description: Connect Claude, the ChatGPT desktop app, Codex, Cursor or VS Code to your site over MCP, and work on it from a chat in that app.
---

# Connect AI Apps

An AI app such as Claude or the ChatGPT desktop app can read and change your Kalium site from a chat: ask about your settings, change colors and layouts, build a menu or create a template part. The connection uses MCP, the Model Context Protocol, and the steps are on one screen: **Kalium** -> **Settings** -> **AI & MCP** -> **Connect over MCP**.

The app uses its own AI and your plan with it, so it needs no AI provider under **Settings** -> **Connectors**. The [AI Assistant](ai-assistant.md) is the other route: a chat inside the Customizer, with a preview and an **Accept** step.

### Which apps can connect

| App | Connects | What you need |
| --- | --- | --- |
| Claude on the web | Yes | A site on the public internet |
| Claude Desktop | Yes | Node.js 22 or later on your computer |
| Claude Code | Yes | |
| Cursor and VS Code | Yes | |
| ChatGPT desktop app and Codex | Yes | |
| Another AI app | If it can add an MCP server with a sign-in header | |
| ChatGPT on the web | Not with these steps | It signs in with OAuth, which neither WordPress nor MCP Adapter includes. Use the desktop app, or a plugin that adds an OAuth sign-in |

### 1. Open the steps

You need WordPress 7.2 or later.

1. Go to **Kalium** -> **Settings** -> **AI & MCP**.
2. Check that **AI** is on, as it is by default. **Connect over MCP** shows below the settings.
3. If its first step asks for it, click **MCP Adapter**, install and activate the plugin, and come back.

<figure><img src="../.gitbook/assets/connect-ai-apps-connect-over-mcp.png" alt="The Connect over MCP steps with the password field, the Add to Claude, Add to Claude Code, Add to Cursor and Add to VS Code buttons, and the Claude entry open with its address and sign-in value"><figcaption><p>Kalium -> Settings -> AI & MCP -> Connect over MCP</p></figcaption></figure>

### 2. Create a password for the app

The app signs in as your WordPress user with an application password made for it. It never gets your normal password.

1. In **Connect over MCP**, open the **application password** link in a new tab. It leads to **Application Passwords** on your profile.
2. Type a name you'll recognize, such as *Claude Desktop*, and click **Add New Application Password**.
3. Copy the password. WordPress shows it only once.
4. Back in **Connect over MCP**, paste it into the password field. The buttons and the values below it now work.

{% hint style="warning" %}
Screenshot needed: Users -> Profile, scrolled to Application Passwords, after adding a password named Claude Desktop. Show: the name field, the Add New Application Password button and the new password in its box (use a throwaway password and revoke it afterward); crop out the rest of the profile. Caption: "Users -> Profile -> Application Passwords".
{% endhint %}

Kalium doesn't save the password. It goes only to the app you add, and you paste it again after reloading the screen. Make one password per app, so you can disconnect one and keep the others.

If the step reads "Application passwords are not available on this site", the site needs HTTPS, or a security plugin or your host has turned them off.

{% hint style="warning" %}
The app can do what your user can, and an administrator can do everything. Connect only apps you trust, and never share the values you copy: they hold the password. Some changes go live at once, so try a staging site first and keep a backup.
{% endhint %}

### 3. Add your site to the app

Use a button, for Claude, Claude Code, Cursor and VS Code, or an entry under **Or copy what your app needs**, where **Copy** takes each value.

#### Claude on the web

Claude connects from its own servers, so the site must be on the public internet.

1. Click **Add to Claude**. Claude opens in a new tab with your site's name and address filled in, and Kalium copies the sign-in value for you.
2. In Claude, choose **API key** as the sign-in method, then **Authorization (no prefix)**, and paste the value. It starts with *Basic*.
3. Confirm in Claude.

To do it by hand, open Connectors in Claude's settings and add a custom connector. The **Claude** entry in Kalium has the address and the sign-in value.

#### Claude Desktop

Claude Desktop connects through a small helper on your computer, so a site on your own computer works too. Install [Node.js](https://nodejs.org) 22 or later first.

1. In Claude Desktop, go to **Settings** -> **Developer** and click **Edit Config**.
2. Open the file it shows in a text editor.
3. In Kalium, open **Claude Desktop** and copy the value. Paste it into the file.
4. Save the file, then quit and reopen Claude Desktop.

If the file already has content, add only your site's entry, the part inside `"mcpServers"`, beside the entries that are there, with a comma between them.

#### Claude Code

Open **Claude Code** under **Or copy what your app needs**, copy the command and run it in a terminal. It adds your site for all your projects.

**Add to Claude Code** does the same from a chat, but puts the command, with your password in it, into Claude Code's prompt. Run the command yourself to keep the password out of the chat.

#### Cursor and VS Code

Click **Add to Cursor** or **Add to VS Code**, and allow your browser to open the app. The app shows your site's details and asks before it adds it.

#### ChatGPT desktop app and Codex

Both read the same file.

1. Open `.codex/config.toml` in your home folder with a text editor. Create it if it doesn't exist.
2. In Kalium, open **ChatGPT desktop app and Codex**, copy the value and paste it at the end of the file.
3. Save the file and restart the app.

#### Another AI app

An app that can change its own settings can add your site itself.

1. In Kalium, open **Any AI app, with a prompt** and copy the prompt.
2. Paste it into a chat in the app and send it.
3. Allow the change if the app asks, and restart the app if it says so.

An app that can't change its own settings tells you where to enter the values. The prompt holds your application password, so the company behind the app's AI receives it too. When your app has steps of its own above, use those.

### 4. Test the connection

Start a new chat in the app and send:

> List the WordPress abilities you can use on my site.

The answer should list Kalium's tools, such as reading the theme options, the menus and the template parts. Then ask something that changes nothing:

> Which fonts and colors does my Kalium site use?

If the app lists no tools or can't sign in, see [AI Assistant and MCP Problems](../troubleshooting/ai-problems.md).

### What the app's changes do

There is no **Accept** step, so where a change lands matters:

| Change | Where it lands |
| --- | --- |
| Theme Options, Style Tokens and builder layouts | An unpublished Customizer draft. Ask the app for the link, review the draft in the Customizer and click **Publish**. The app can also publish it |
| Template parts | Drafts, which the app can publish too |
| Everything else, such as menus, fonts, code snippets, **Kalium** -> **Settings** and page settings | Live when the app saves it |

Reading the site needs no Kalium license. Changing it, and running Kalium's agents, needs an active one. See [License](license/README.md).

### What the app gets

Kalium runs its own MCP server on your site. Its address, the one **Connect over MCP** fills in, ends in `mcp/kalium`.

| What | For |
| --- | --- |
| Kalium's tools, each by name | Reading and changing the Theme Options, Style Tokens, fonts, builder layouts, template parts, menus, code snippets, **Kalium** -> **Settings** and page settings, and reading your site's content |
| The AI Assistant, as an agent | Handing a whole request to Kalium's own AI. This uses the provider under **Settings** -> **Connectors** and its credits |
| A short guide | How the tools work together. The app reads it when it connects |
| **Kalium guide** and **Site overview** | Two things to attach to a chat: the whole guide, and what your site is and runs |
| **Review the site's setup** and **Restyle the site** | Two ready-made prompts. The first reads how the site is set up and changes nothing. The second takes the look you're after, then changes your colors, fonts and the options that follow them. Its colors and options wait in an unpublished draft, and a font it adds is saved at once |

How an app shows the prompts and the things to attach is up to the app, and not every app supports them. Both are for users who can change the Theme Options. An app signed in as an Editor reads your site's content and none of the theme's settings.

### Disconnect an app

Go to **Users** -> **Profile** -> **Application Passwords** and click **Revoke** beside the app's password. It loses access at once. To cut every app off from Kalium's tools, deactivate MCP Adapter or turn **AI** off.
