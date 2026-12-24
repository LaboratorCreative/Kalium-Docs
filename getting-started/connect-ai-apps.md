---
description: >-
  Connect Claude, ChatGPT or Codex to your site over MCP, so you can read and
  change your Kalium site from a chat in those apps.
---

# Connect Claude or ChatGPT

You can work on your Kalium site from an AI app such as Claude or the ChatGPT desktop app: ask about your settings, change colors and layouts, build a menu, or create a template part, all from a chat in that app. The connection uses MCP, the Model Context Protocol.

Kalium has the steps on one screen, with buttons that add your site to some apps, and your site's values ready to copy for the rest: **Kalium** -> **Settings** -> **AI & MCP** -> **Connect over MCP**. This page walks you through it.

This is separate from the [AI Assistant](ai-assistant.md), which works inside the Customizer. Here, the app uses its own AI and your plan with it, so you don't need an AI provider under **Settings** -> **Connectors**.

### Which apps can connect

| App | Can it connect? | What you need |
| --- | --- | --- |
| [Claude on the web](#claude-on-the-web) | Yes | A site on the public internet |
| [Claude Desktop](#claude-desktop) | Yes | Node.js 22 or later on your computer |
| [Claude Code](#claude-code) | Yes | Nothing else |
| [Cursor and VS Code](#cursor-and-vs-code) | Yes | Nothing else |
| [ChatGPT desktop app and Codex](#chatgpt-desktop-app-and-codex) | Yes | Nothing else |
| [Another AI app](#another-ai-app) | Yes, if it can add an MCP server with a sign-in header | Nothing else |
| [ChatGPT on the web](#chatgpt-on-the-web) | Not with MCP Adapter alone | A plugin that adds an OAuth sign-in |

***

### Step 1: Open the steps

You need WordPress 7.2 or later and a site on `https://`.

1. Go to **Kalium** -> **Settings** -> **AI & MCP**.
2. Check that **AI** is on. It's on by default. The **Connect over MCP** steps show below the settings.
3. If the first step there asks you to, click **MCP Adapter** to find the plugin, then install and activate it. Come back to this screen when it's done.

The app can also run Kalium's own AI agents, which use the AI provider under **Settings** -> **Connectors** and its credits.

<figure><img src="../.gitbook/assets/connect-ai-apps-connect-over-mcp.png" alt="The Connect over MCP steps with the password field, the Add to Claude, Add to Claude Code, Add to Cursor and Add to VS Code buttons, and the Claude entry open with its address and sign-in value"><figcaption><p>Kalium -> Settings -> AI & MCP -> Connect over MCP</p></figcaption></figure>

The app can read your site without an active Kalium license. To change anything, the license must be active. See [License Activation](installation/license-activation.md).

***

### Step 2: Create a password for the app

The app signs in with your WordPress user and an application password made for it. It never needs your normal password.

1. In **Connect over MCP**, right-click **application password** and open it in a new tab. It leads to **Application Passwords** on your profile.
2. Type a name you'll recognize, such as *Claude Desktop*, and click **Add New Application Password**.
3. Copy the password. WordPress shows it only once.
4. Go back to **Connect over MCP** and paste it into the password field. The buttons and values below it now work.

Kalium doesn't save the password you paste. It goes only to the app you add. After you load the screen again, paste it once more.

Make one password for each app, so you can disconnect one without the others.

{% hint style="warning" %}
**The app can do what your user can**, and an administrator can do everything. Connect only apps you trust. The values you copy contain the password, so never share them or post them in a support request. Some changes go live right away, so try it on a staging site first and keep a backup.
{% endhint %}

***

### Step 3: Add your site to the app

**Connect over MCP** has two ways to add your site:

* **A button**, for Claude, Claude Code, Cursor and VS Code. It opens the app, which asks you before it adds the site. The buttons stay off until you paste the password.
* **The list** under **Or copy what your app needs**, for Claude, Claude Desktop, Claude Code, the ChatGPT desktop app and Codex, and a prompt for any other app. Click an entry to open it, and use **Copy** to take each value.

#### Claude on the web

Claude connects from its own servers, so your site must be on the public internet. A connector you add here also works in Claude Desktop and the mobile apps.

1. In Kalium, click **Add to Claude**. Claude opens in a new tab with your site's name and address filled in, and the sign-in value is copied for you.
2. Check the address and click **Continue**.
3. Set **Sign-in method** to **API key** and paste the sign-in value as the key. It starts with *Basic*.
4. Set **Send as** to **Authorization (no prefix)**.
5. Click **Add**.

To do it by hand, open [claude.ai/customize/connectors](https://claude.ai/customize/connectors), click **+ Add**, then **Add custom connector**. The **Claude** entry in Kalium has the address and the sign-in value.

TODO(verify): connecting with the API key sign-in. Claude's help page describes it, while MCP Adapter's own guide says Claude on the web can't connect this way.

The Free plan allows one custom connector. On Team and Enterprise plans, an owner adds it under **Organization settings** -> **Connectors**.

#### Claude Desktop

Claude Desktop connects through a small helper that runs on your computer, so this also works for a site on your own computer. Install [Node.js](https://nodejs.org) 22 or later first.

1. In Claude Desktop, go to **Settings** -> **Developer** and click **Edit Config**.
2. Open the file it shows, `claude_desktop_config.json`, in a text editor.
3. In Kalium, open **Claude Desktop** and copy the value. Paste it into the file.
4. Save the file, quit Claude Desktop and open it again.

If the file already has content, don't paste the whole value after it. Add only your site's entry, the part inside `"mcpServers"`, next to the entries that are there, with a comma between them.

#### Claude Code

1. In Kalium, open **Claude Code** under **Or copy what your app needs** and copy the command.
2. Run it in a terminal. It adds your site to Claude Code for all your projects.
3. Start Claude Code and type `/mcp` to check that your site is connected.

**Add to Claude Code** does the same from a chat: it opens Claude Code with the command in the message box. Press **Enter**, allow the command, then restart Claude Code. The message contains your application password, so use the steps above to keep it out of the chat.

#### Cursor and VS Code

1. In Kalium, click **Add to Cursor** or **Add to VS Code**. Your browser may ask to open the app: allow it.
2. The app shows your site's details. Check them and confirm that you want to install it.

#### ChatGPT desktop app and Codex

The ChatGPT desktop app, Codex in the terminal and the Codex extension for code editors share one settings file, so you set this up once for all three.

1. Open the file `.codex/config.toml` in your home folder with a text editor. Create it if it doesn't exist.
2. In Kalium, open **ChatGPT desktop app and Codex** and copy the value. Paste it at the end of the file.
3. Save the file and restart the app.
4. Type `/mcp` in a chat to check that your site is connected.

#### Another AI app

Some AI apps can change their own settings, so you can ask the app to add your site itself.

1. In Kalium, open **Any AI app, with a prompt** and copy the prompt.
2. Paste it into a chat in the app and send it.
3. Allow the change if the app asks, and restart the app if it tells you to.

An app that can't change its own settings tells you where to enter the values instead.

{% hint style="warning" %}
**The prompt contains your application password**, so the company behind the app's AI receives it too. If your app has its own steps above, use those to keep the password out of the chat.
{% endhint %}

#### ChatGPT on the web

ChatGPT on the web isn't in the list. It signs in to a site with OAuth, which neither WordPress nor MCP Adapter includes, so it can't connect with the steps on this page. Use the ChatGPT desktop app instead, or a plugin that adds an OAuth sign-in to your site.

***

### Step 4: Test the connection

Start a new chat in the app and send:

> List the WordPress abilities you can use on my site.

The answer should list Kalium's tools, such as reading the theme options, the menus and the template parts. Then try a question that changes nothing:

> Which fonts and colors does my Kalium site use?

After that, ask for a change. Theme options, colors and layouts are saved as an unpublished draft. Ask the app for the link to it, review it in the Customizer and click **Publish** there. Other changes, such as page settings and code snippets, go live right away. See [Connect an AI app over MCP](ai-assistant.md#connect-an-ai-app-over-mcp).

***

### What the app gets

Kalium runs its own MCP server on your site. Its address is the one **Connect over MCP** fills in, and it ends in `mcp/kalium`. An app connected to it gets:

| What | For |
| --- | --- |
| **Kalium's tools**, each by name | Reading and changing the Theme Options, Style Tokens, fonts, builder layouts, template parts, menus, code snippets, the **Kalium** -> **Settings** screen and page settings, and reading your site's content |
| **The AI Assistant**, as an agent | Handing a whole request to Kalium's own AI. This uses the AI provider under **Settings** -> **Connectors** and its credits |
| **A short guide** | How the tools work together. The app reads it when it connects |
| **Kalium guide** and **Site overview** | Two things to attach to a chat: the whole guide, and what your site is and runs |
| **Review the site's setup** and **Restyle the site** | Two ready-made prompts. The first reads how your site is set up and changes nothing. The second takes the look to go for, then changes your colors, fonts and the options that follow them |

How an app shows the prompts and the things to attach is up to the app, and not every app supports them.

The prompts and the two things to attach are for users who can change the Theme Options. An app signed in as an Editor can read your site's content with Kalium's tools, and nothing of the theme's settings.

{% hint style="info" %}
**Restyle the site** publishes nothing. Its colors and options wait in an unpublished draft for you to review, and a font it adds is saved right away.
{% endhint %}

***

### Disconnect an app

Go to **Users** -> **Profile** -> **Application Passwords** and click **Revoke** beside the app's password. It loses access at once. To disconnect every app from Kalium's tools, deactivate the MCP Adapter plugin or turn **AI** off.

***

### If it doesn't connect

<details>

<summary>There are no Connect over MCP steps</summary>

They show while **AI** is on. If **AI & MCP** is missing too, the site runs a WordPress version older than 7.2.

</details>

<details>

<summary>"Application passwords are not available on this site."</summary>

WordPress needs `https://` for them. Some security plugins and hosts also turn them off: check the plugin's settings, or ask your host.

</details>

<details>

<summary>"401" or "Unauthorized"</summary>

Check that the value you copied doesn't still read `APPLICATION_PASSWORD` or `BASE64_CODE`. If it does, paste the password into **Connect over MCP** and copy it again. Then check that the password hasn't been revoked. If all that is right, your server may be removing the sign-in details from the request. Ask your host to pass the `Authorization` header to PHP.

</details>

<details>

<summary>"rest_no_route", or a web page instead of an answer</summary>

Check that MCP Adapter is active. Then go to **Settings** -> **Permalinks**, click **Save Changes** and copy the values from **Connect over MCP** again.

</details>

<details>

<summary>It connects, but lists nothing from Kalium</summary>

Check that **AI** is on, then start a new chat. Check too that the address the app has ends in `mcp/kalium`: copy it again from **Connect over MCP** if it doesn't.

</details>

<details>

<summary>It can read the site but not change it</summary>

Your Kalium license isn't active, or the user you connected isn't an administrator.

</details>

<details>

<summary>A button does nothing</summary>

Paste the application password first. Claude Code, Cursor and VS Code must also be installed on this computer. **Add to Claude Code** works only after you have sent at least one message in Claude Code on this computer.

</details>

<details>

<summary>Claude Desktop says "npx" wasn't found</summary>

Install [Node.js](https://nodejs.org), then quit and reopen Claude Desktop.

</details>

<details>

<summary>Your site runs on your own computer</summary>

Claude on the web can't reach it. Use one of the apps on your computer instead.

</details>
