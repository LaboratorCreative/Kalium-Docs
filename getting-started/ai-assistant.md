---
description: Describe a change in the Customizer, see what AI proposes in the preview, and keep what you accept.
---

# AI Assistant

The AI Assistant is a chat in the Customizer. Ask it about your site or describe a change, and it answers or proposes changes to your options, layouts, fonts, menus and more. Nothing is kept until you accept it.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> AI Assistant after one request that changed two or three options, before accepting. Show: the chat with its answer, the bar above the message box with the changes marked Preview only, and the changed page in the preview. Caption: "Appearance -> Customize -> AI Assistant".
{% endhint %}

### What it needs

* WordPress 7.2 or later. On older versions the assistant and its settings don't appear.
* An AI provider, connected in **Settings** -> **Connectors** in the WordPress admin. The provider runs the AI and bills you for it, apart from your Kalium license. Until one is connected, the section reads **Connect an AI provider** with an **Open Connectors** button.
* An active Kalium license, activated on this site. Without it, the section reads **An active subscription is needed** with **Go to your account**. See [License](license/README.md).
* **AI** and **AI Assistant** on under **Kalium** -> **Settings** -> **AI & MCP**. Both are on by default. See [AI & MCP Settings](ai-settings.md).
* A user who can change the theme's options, administrators by default.

#### Providers and effort

Any provider WordPress connects can run the assistant. With Anthropic, OpenAI or Google, the chat's **Effort** picks the model:

| Effort | Anthropic | OpenAI | Google |
| --- | --- | --- | --- |
| **Low** | `claude-haiku-5-5` | `gpt-6.1-terra` | `gemini-4-hydrogen` |
| **Medium** (the default) | `claude-sonnet-5-5` | `gpt-6.2-sol` | `gemini-4-neon` |
| **High** | `claude-opus-5-5` | `gpt-6.3-astra` | `gemini-4-carbon` |
| **Extra High** | `claude-opus-5-5` | `gpt-6.3-astra` | `gemini-4-neon` |
| **Max** | `claude-opus-5-5` | `gpt-6.3-astra` | `gemini-4-carbon` |

Where two levels share a model, the higher one lets it think longer. When your account doesn't offer a model, Kalium falls back to an earlier one from the same provider. Another provider picks its own model, and **Effort** changes nothing there.

Higher effort takes longer and costs more with your provider.

#### What it reads and sends

To answer, the assistant reads your site: the theme's settings and layouts and, as far as your user may read them, your posts and pages, categories and tags, media, users, menus and widget areas. What it reads goes to your AI provider with your message and the **Site Brief**. API keys and tokens saved in Kalium's settings are never read or sent.

Questions about the theme are answered from Kalium's documentation, which a licensed site downloads in the background once a provider is connected.

### Open it

* In the Customizer: go to **Appearance** -> **Customize** and click **AI Assistant**, under **Design with AI** below the search box.
* From the dashboard: go to **Kalium** -> **Dashboard** and click **Design with AI**, the first of the **Quick Links**, or **Open the AI Assistant** in the welcome panel.
* From a builder: click the wand beside the builder's tabs. See [Design a layout from its builder](#design-a-layout-from-its-builder).

### Ask for a change

1. Go to **Appearance** -> **Customize** -> **AI Assistant**.
2. Type your request in the message box. A new chat lists **Ideas**: click one to put it in the box, then edit or send it.
3. Press **Enter** or click **Send**. **Shift+Enter** starts a new line.
4. Wait for the answer. The chat lists the steps it has finished, the one it's on and the time so far.
5. Look at the changes in the preview, then accept or discard them. See [Reviewing Changes](ai-reviewing-changes.md).

"This page" or "this post" in a request means the one open in the preview. The assistant answers in the language you write in, and text it adds to your site is in the site's language. AI can misread a request or get a fact wrong, so check each change before you accept it.

**Publish** waits while AI works. **Cancel** stops a request: nothing it proposed is kept, and your message goes back into the box. You can also leave the Customizer and open the chat later, and it continues.

When a request fails, **AI couldn't finish this** shows in place of the answer and nothing has changed. Click **Try again**. A large request can run out of steps: the parts it finished wait for you like any other change, and you ask for the rest in a new message.

### What it can change

| Area | What it covers | When you accept |
| --- | --- | --- |
| **Theme Options** | The Customizer's settings | Waits for **Publish** |
| **Style Tokens** | The colors, spacing and other values your settings follow. See [Style Tokens](../styling/style-tokens/README.md) | Waits for **Publish** |
| **Laborator Builder Content** | The layouts built from rows and elements. See [The Builder](../builder/README.md) | Waits for **Publish**. A card is saved as one of your **User Templates** |
| **Typography** | The fonts in **Kalium** -> **Typography**, added from Google Fonts, Premium Fonts or the system fonts. Administrators only | Saved at once. The Customizer reloads with the chat still open, so the font shows in the preview |
| **Template Parts** | Sections, headers, footers, pages and popups | A new one is saved as a draft. A change to a published one is live at once |
| **Menus** | The menus in **Appearance** -> **Menus** and the two menu locations, **Main Menu** and **Mobile Menu**. Items a plugin added stay as they are | A menu your site shows changes at once, with no preview. A new menu that's assigned nowhere waits |
| **Code Snippets** | PHP, CSS and JavaScript snippets. Administrators only | Runs on the live site at once, unless it's saved disabled. A PHP snippet is tested first and isn't saved if it would break the site |
| **Settings** | The options in **Kalium** -> **Settings** | Live at once |
| **Page Settings** | One page's or post's settings in the [Kalium sidebar](../other/kalium-sidebar.md) | Live at once |

One request can touch several areas: "Playfair Display for the headings" adds the font and sets the option that uses it.

The assistant uses an option, a style token or a builder element first, then Custom CSS on the element, and writes a code snippet only for what's left. Read a snippet's code before you accept it, or have someone who knows code look at it.

In **Kalium** -> **Settings**, a few options stay yours to change on the screen: API keys, **Template Parts Extension**, **Snippet Files**, **Snippets Safe Mode**, **AI**, **AI Assistant** and **Default Effort**.

### Chat Settings

Click the gear, **Chat Settings**, to set how the open chat works, and **Done** to go back.

* **Effort**: **Low**, **Medium**, **High**, **Extra High** or **Max**. A new chat starts with the **Default Effort** from **Kalium** -> **Settings** -> **AI & MCP**.
* **Scope**: the areas this chat may change, one checkbox for each area in the table above. All are checked in a new chat. The assistant still reads an unchecked area and answers questions about it, but proposes no change there.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> AI Assistant with the gear clicked, logged in as an administrator. Show: the Effort select, all nine Scope checkboxes and the Done button; crop out the preview. Caption: "Chat Settings".
{% endhint %}

### Your chats

The bar at the top has **Chats**, **New chat** and **Chat Settings**. They're off while AI works.

* **Chats** lists your earlier chats under **Today**, **Yesterday** and **Earlier**. Each user sees only their own.
* **New chat** starts an empty one. AI names it after your first message.
* To delete a chat, click the three dots beside it in the list, then **Delete**. It can't be brought back. Changes you accepted stay, and the rest are discarded.
* **Copy run details**, in the same menu while `WP_DEBUG` is on, copies what AI read and did for each answer, for a support ticket. It can include text from your site, so read it before you send it.

### Site Brief

A chat doesn't know what you said in another one. What should always hold goes in the **Site Brief**, a text AI reads before every answer: what the site is about, who visits it, its tone and what to avoid. What you ask for in a message wins over the brief.

* For a first one, click the idea **Write a site brief from my content** in an empty chat. AI reads your pages and posts and proposes a text.
* To add to it, say so in any chat, such as "Remember that we never use red", and accept the new text.
* To write it yourself, go to **Kalium** -> **Settings** -> **AI & MCP** -> **Site Brief**.

### Design a layout from its builder

Every builder has a wand, **Design with AI**, once an AI provider is connected: beside the builder's tabs, or at the right of the dock's bar when the builder is docked under the preview.

1. Open a layout in the Customizer, for example **Blog** -> **Single Page**.
2. Click the wand. A chat about that layout opens over the section, with ideas of its own.
3. Describe what you want and send it. Until AI is done, the builder is locked and reads **The builder unlocks when AI finishes**.
4. Look at the result in the builder and in the preview, then click **Accept** or **Discard**.
5. Click **Publish**.

Click the wand again to hide the chat. The layout's name in the chat's top bar also takes you back to the builder.

<figure><img src="../.gitbook/assets/ai-assistant-builder-chat.png" alt="The Customizer with Design with AI pressed in the dock's bar and the chat about Archive Page open in the sidebar"><figcaption><p>The chat about Blog -> Archive Page, opened from the dock's wand</p></figcaption></figure>

What **Accept**, **Publish** and **Undo** do with each kind of change is next:

{% content-ref url="ai-reviewing-changes.md" %}
[ai-reviewing-changes.md](ai-reviewing-changes.md)
{% endcontent-ref %}
