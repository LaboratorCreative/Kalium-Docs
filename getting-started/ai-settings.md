---
description: The four AI settings in Kalium -> Settings, and which AI features use your provider's credits.
---

# AI & MCP Settings

**Kalium** -> **Settings** -> **AI & MCP** turns Kalium's AI on or off and sets how the [AI Assistant](ai-assistant.md) starts a chat. The section shows on WordPress 7.2 or later.

<figure><img src="../.gitbook/assets/ai-assistant-ai-mcp-settings.png" alt="The AI & MCP settings with AI and AI Assistant on, Default Effort set to Medium, and an empty Site Brief"><figcaption><p>Kalium -> Settings -> AI & MCP</p></figcaption></figure>

### The settings

| Setting | Default | What it does |
| --- | --- | --- |
| **AI** | On | Turns on the theme's AI, which uses the provider connected in **Settings** -> **Connectors**, and makes the site available to AI apps over MCP. Off, the assistant and MCP are both off |
| **AI Assistant** | On | Shows the assistant in the Customizer, the wand on each builder and the **Design with AI** quick link. Shown while **AI** is on |
| **Default Effort** | **Medium** | The effort a new chat starts with: **Low**, **Medium**, **High**, **Extra High** or **Max**. Each chat can change its own. Shown while **AI** and **AI Assistant** are on. See [Providers and effort](ai-assistant.md#providers-and-effort) |
| **Site Brief** | Empty | A few sentences about your site that AI reads before every answer, up to 2,000 characters. For example: "A family bakery in Lisbon for local customers, warm and friendly in tone, with no stock photos." Shown while **AI** is on |

The AI Assistant can't change **AI**, **AI Assistant** or **Default Effort**. It can propose a new **Site Brief**, which you accept like any other change.

### What uses your provider's credits

| Feature | Uses the provider in **Settings** -> **Connectors** |
| --- | --- |
| The AI Assistant | Yes, for each message and for naming a new chat |
| An app connected over MCP | No. The app uses its own AI |
| Kalium's agents, run by that app | Yes, on top of what the app itself uses |

What a request costs depends on your provider, the effort and the request.

### Connect over MCP

Below the settings, **Connect over MCP** has the steps that add your site to an AI app such as Claude or the ChatGPT desktop app. You then work on the site from a chat in that app.

{% content-ref url="connect-ai-apps.md" %}
[connect-ai-apps.md](connect-ai-apps.md)
{% endcontent-ref %}
