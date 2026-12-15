---
description: >-
  Describe a change in the Customizer, review what AI proposes in the preview,
  and keep only what you accept.
---

# AI Assistant

The AI Assistant is a chat in the Customizer. Ask it about your site, or describe a change, and it answers or proposes changes to your options, layouts, fonts and more. Nothing is kept until you accept it.

This page covers what it needs, how a chat works, how to review a change, and the **AI & MCP** settings.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> AI Assistant with an answer in the chat, changes marked Preview only above the message box, and the changed page in the preview.
{% endhint %}

***

### What it needs

* **WordPress 7.2 or later.** On older versions, the AI Assistant and its settings don't appear.
* **An AI provider**, connected in **Settings** -> **Connectors** in the WordPress admin. The provider runs the AI and bills you for it, separately from your Kalium license.
* **An active Kalium license**: activated on this site, and not expired. See [License Activation](installation/license-activation.md).
* **AI** and **AI Assistant** on, under **Kalium** -> **Settings** -> **AI & MCP**. Both are on by default.
* **A user who can change the theme's options**, administrators by default.

When the provider or the license is missing, the section says so in place of the chat:

| Message | What to do |
| --- | --- |
| **Connect an AI provider** | Click **Open Connectors** and connect a provider |
| **An active subscription is needed** | Click **Go to your account** to check your license. If it's active there, activate it on this site |

***

### Where to open it

* **In the Customizer:** go to **Appearance** -> **Customize** and click **AI Assistant**, under **Design with AI** below the search box.
* **From the dashboard:** go to **Kalium** -> **Home** and click **Design with AI**, the first of the **Quick Links**.
* **From a builder:** click the wand, **Design with AI**, beside the builder's tabs. See [Design a layout from its builder](#design-a-layout-from-its-builder).

***

### Ask for a change

1. Go to **Appearance** -> **Customize** -> **AI Assistant**.
2. Type your request in the message box. A new chat also lists three **Ideas**: click one to put it in the message box, then edit it or send it as it is.
3. Press **Enter**, or click the **Send** button. **Shift+Enter** starts a new line.
4. Wait for the answer. The chat lists the steps it has finished, the one it's on and the time so far.
5. Review the changes it proposes. See [Review the changes](#review-the-changes).

A request about "this page" or "this post" is about the one open in the preview. The assistant answers in the language you write in, and text it adds to your site is in the site's language.

**Publish** waits while AI works. To stop a request, click **Cancel**: nothing it proposed is kept, and your message goes back into the message box. You can also leave the Customizer. Open the chat again later, and it continues.

If a request fails, **AI couldn't finish this** shows where the answer would be. Nothing has changed on your site. Click **Try again** to send the request once more.

{% hint style="info" %}
AI can misread a request or get a fact wrong. Check each change in the preview before you accept it.
{% endhint %}

#### Your chats

The bar at the top shows the chat's name and three buttons: **Chats**, **New chat** and **Chat settings**. They can't be used while AI works.

* **Chats** lists your earlier chats under **Today**, **Yesterday** and **Earlier**. Click one to open it. Each user sees only their own.
* **New chat** starts an empty one. AI names it after your first message.
* **To delete a chat**, click the three dots beside it in the list, then **Delete**, and confirm. A deleted chat can't be brought back. Changes you accepted stay, published or not, and the rest are discarded.

In a long chat, earlier messages fold to one line each. Click one to read it again.

***

### Review the changes

Proposed changes wait above the message box, under one of two labels:

| Label | What it means |
| --- | --- |
| **Preview only** | The preview shows the changes, and they aren't kept yet |
| **Not in the preview** | The preview doesn't show the changes. A line says what **Accept** does, or a **Preview** button shows them |

Click the summary under the label, such as **Theme Options (2)**, to list the changes. Then decide:

* **Accept** keeps them.
* **Discard** takes them back.

When a request changes several areas, the buttons read **Accept All** and **Discard All**. Open the list to accept or discard one area at a time.

{% hint style="warning" %}
Screenshot needed: the strip above the message box with changes in two areas, opened, showing Accept All, Discard All and each area's own Accept and Discard.
{% endhint %}

**Changed a setting yourself while AI worked?** Your edit stays. The proposed change reads **Not in the preview** and **You changed this during the run.** Click **Preview** to see it in place of your edit, and **Discard** to bring your edit back.

#### What Accept does

It depends on what the change is:

| Change | After you accept it |
| --- | --- |
| Theme Options, Style Tokens and builder layouts | Waits in the Customizer until you click **Publish** |
| A new template part | Saved as a draft. Publish it from **Kalium** -> **Template Parts** |
| A change to a published template part, code snippets, fonts, the **Kalium** -> **Settings** screen and a page's settings | **Live right away**, without **Publish** |
| A change to a template part that is still a draft, or a snippet saved disabled | Saved, and stays off the site until you publish it |
| A new header, footer or similar entry | Created right away. The Customizer reloads and opens it, with the chat still there |
| Deleting a header, footer or similar entry | **Deleted right away**, with all its options. It can't be undone |

#### What came of a change

After you decide, a line under the answer says where the change stands:

| Line | What it means |
| --- | --- |
| **Accepted. Goes live when you publish.** | Kept with your unpublished Customizer changes |
| **Accepted. Saved as a draft.** | Saved, and not on the site until you publish the draft |
| **Accepted.** | Kept in Customizer changes other than the ones you have open now |
| **Live on your site.** | In effect on your site now |
| **Failed:** and a reason | It couldn't be saved |
| **Undone. Your site is as it was.** | You took it back with **Undo** |
| **Discarded. Nothing has changed.** | You discarded it |

#### Publish

Clicking **Publish** also accepts every change still marked **Preview only**, in any of your chats. Discard what you don't want first. Changes marked **Not in the preview** aren't included: they wait until you accept them. Card layouts are the exception: they stay pending until you accept them. See [Card layouts](#card-layouts).

#### Undo and Try another

**Undo** shows beside a change you accepted, where it can be taken back:

* Changes that wait for **Publish** can be undone until you publish, or until you close or reload the Customizer. When the Customizer reloads by itself after a new font or entry, you can still undo them.
* Changes that went live when you accepted them can be undone after that too. Undoing a new code snippet moves it to the trash, and undoing a new font deletes it.
* Creating a template part, or a header, footer or similar entry, can't be undone from the chat. Delete it yourself if you don't want it.
* **Deleting a font, or a header, footer or similar entry, can't be undone at all.** An entry's options are deleted with it.

**Try another** asks for a different answer to your last message. Changes from the first answer that are still **Preview only** are discarded. The arrows beside it switch between the answers.

***

### Chat settings

Click the gear icon, **Chat settings**, to change how the open chat works. Click **Done** to go back to it.

* **Effort**: **Low**, **Medium**, **High**, **Extra High** or **Max**. Higher effort uses a stronger model, takes longer and costs more with your provider. A new chat starts with the **Effort** set in **Kalium** -> **Settings** -> **AI & MCP**.
* **Scope**: the areas this chat may change. Every area is checked in a new chat. Uncheck one and the assistant still reads it and answers questions about it, but proposes no changes there.

| Scope | What it covers |
| --- | --- |
| **Theme Options** | The Customizer's settings |
| **Style Tokens** | The colors, spacing and other values your settings follow. See [Style Tokens](../styling/style-tokens/README.md) |
| **Typography** | The fonts in **Kalium** -> **Typography**. Administrators only |
| **Laborator Builder Content** | The layouts you build from rows and elements. See [How the Builder Works](../builder/README.md) |
| **Template Parts** | Sections, headers, footers, pages and popups |
| **Code Snippets** | PHP, CSS and JavaScript snippets. Administrators only |
| **Settings** | The options in **Kalium** -> **Settings** |
| **Page Settings** | A single page's or post's settings in the [Kalium sidebar](../other/kalium-sidebar.md) |

In **Settings**, some options can only be changed by you, on the screen itself: API keys, **Template Parts Extension**, **Snippet Files**, **Snippets Safe Mode** and everything under **AI & MCP**.

***

### Design a layout from its builder

Every builder has a wand, **Design with AI**, beside its tabs: headers, footers, menu panels, page layouts and cards. It shows once an AI provider is connected.

1. Open the layout in the Customizer, for example **Blog** -> **Single Page**.
2. Click the wand. A chat about that layout opens over the section, with ideas of its own. The builder and the preview stay where they were.
3. Describe what you want and send it. While AI works, the builder is locked and reads **The builder unlocks when AI finishes**.
4. Look at the result in the builder and in the preview, then click **Accept** or **Discard**.
5. Click **Publish**.

Click the wand again to hide the chat, and once more to show it. The layout's name in the chat's top bar also takes you back to the builder.

{% hint style="warning" %}
Screenshot needed: the builder docked under the preview with the wand pressed in its bar, and the chat open in the sidebar.
{% endhint %}

#### Card layouts

A card, such as the [Post Card](../post-types/blog/post-card.md), takes its layout from a template. When you accept a change to a card, it's saved as one of your **User Templates**, under the name in the **Template name** field:

* **The card uses one of your User Templates, and AI edited it:** the edits are saved into that template.
* **Anything else:** a new User Template is added and selected. The suggested name is the old template's name with **(Edited)**, or **AI Layout**.

Change the name before you click **Accept**. The new card shows on your site after you click **Publish**.

***

### Fonts

The assistant can add a font your site doesn't have, from Google Fonts, Premium Fonts or the system fonts. Ask for "Playfair Display for the headings", for example, and it can propose both the font and the setting that uses it.

When you accept a font, the Customizer reloads with the chat still open, so the new font shows in the preview and in the Font Family lists.

{% content-ref url="../typography/fonts/README.md" %}
[README.md](../typography/fonts/README.md)
{% endcontent-ref %}

***

### Code snippets

The assistant writes the same snippets you can add yourself in **Kalium** -> **Template Parts**, and can change the ones you have.

A new snippet runs as soon as you accept it, unless it's saved disabled. A PHP snippet is tested on your site first: if it would break the site, it isn't saved and the chat says why.

{% hint style="warning" %}
**Read the code before you accept a snippet**, or have someone who knows it take a look. It runs on your live site right away.
{% endhint %}

{% content-ref url="../template-parts/creating-template-parts/code-snippets/README.md" %}
[README.md](../template-parts/creating-template-parts/code-snippets/README.md)
{% endcontent-ref %}

***

### AI & MCP settings

Go to **Kalium** -> **Settings** -> **AI & MCP**. The section shows on WordPress 7.2 or later.

| Setting | Default | What it does |
| --- | --- | --- |
| **AI** | On | Lets Kalium use the AI provider from **Settings** -> **Connectors**. Off, every AI feature of the theme is off, MCP included |
| **AI Assistant** | On | Shows the assistant in the Customizer, the wand on each builder and the **Design with AI** quick link. Shown while **AI** is on |
| **Effort** | **Medium** | The effort new chats and agent runs start with. Shown while **AI** is on |
| **MCP** | Off | Lets AI apps you connect to your site read it and change it with Kalium's tools. See [Connect Claude or ChatGPT](connect-ai-apps.md) |
| **MCP Agents** | Off | Lets those apps run Kalium's own AI agents too. Shown while **MCP** is on |

{% hint style="warning" %}
Screenshot needed: Kalium -> Settings -> AI & MCP with AI and MCP on, showing all five settings.
{% endhint %}

#### Connect an AI app over MCP

MCP, the Model Context Protocol, is how an AI app outside WordPress, such as Claude or the ChatGPT desktop app, works with your site. You chat in that app instead of the Customizer. While **AI** and **MCP** are on, the **Connect an App** steps on this screen add your site to it. For the whole setup, step by step:

{% content-ref url="connect-ai-apps.md" %}
[connect-ai-apps.md](connect-ai-apps.md)
{% endcontent-ref %}

It needs the **MCP Adapter** plugin. The app signs in as one of your site's users and can do only what that user can.

What the app changes lands in the same places as in [What Accept does](#what-accept-does), but there is no **Accept** step in Kalium:

* Theme Options, Style Tokens and builder layouts are saved as an unpublished Customizer draft. The app gets a link to it, where you review and publish it. It can also publish the draft itself.
* Template parts are created as drafts. The app can publish them too.
* Everything else goes live when the app saves it.

The app can read your site with Kalium's tools without an active license. Changing it, and running agents, needs one.

#### What uses your provider's credits

| Feature | Uses the provider in **Settings** -> **Connectors** |
| --- | --- |
| **AI Assistant** | Yes, for each message and for naming a new chat |
| **MCP** | No. The app you connect uses its own AI |
| **MCP Agents** | Yes, on top of what the app itself uses |

What a request costs depends on your provider, the effort and the request.

***

### If something is missing

**There's no AI Assistant in the Customizer.**\
Check that your site runs WordPress 7.2 or later, and that **AI** and **AI Assistant** are on under **Kalium** -> **Settings** -> **AI & MCP**. If that section is missing too, the WordPress version is the reason. If everything is on, a plugin or your host may have turned AI off for WordPress.

**The builders have no wand.**\
Connect an AI provider in **Settings** -> **Connectors**, then load the Customizer again.

**Typography and Code Snippets aren't listed under Scope.**\
Only administrators get them.

**The assistant says it can't change something.**\
Open **Chat settings** and check that the area is checked under **Scope**.

**An accepted change isn't on the site.**\
Read the line under the answer. **Goes live when you publish** waits for **Publish**, and **Saved as a draft** waits in **Kalium** -> **Template Parts**. If it reads **Live on your site.**, clear your caches. See [A Setting Isn't Working](../troubleshooting/settings-not-applying.md).
