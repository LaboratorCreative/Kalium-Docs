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
* **From the dashboard:** go to **Kalium** -> **Home** and click **Design with AI**, the first of the **Quick Links**, or **Open the AI Assistant** in the welcome panel above them.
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

A large request can run out of steps before it's done. The parts AI finished are listed there and wait for **Accept**, like any other change. Ask for the rest in a new message.

{% hint style="info" %}
AI can misread a request or get a fact wrong. Check each change in the preview before you accept it.
{% endhint %}

#### Your chats

The bar at the top shows the chat's name and three buttons: **Chats**, **New chat** and **Chat Settings**. They can't be used while AI works.

* **Chats** lists your earlier chats under **Today**, **Yesterday** and **Earlier**. Click one to open it. Each user sees only their own.
* **New chat** starts an empty one, so the button isn't there while the open chat is still empty. AI names the chat after your first message.
* **To delete a chat**, click the three dots beside it in the list, then **Delete**, and confirm. A deleted chat can't be brought back. Changes you accepted stay, published or not, and the rest are discarded.
* **Copy run details** is in the same menu while `WP_DEBUG` is on in `wp-config.php`. It copies what AI read, called and used in tokens for each answer in the chat, ready to paste into a support ticket. It can include text from your site, so read it before you send it.

In a long chat, earlier messages fold to one line each. Click one to read it again.

#### What AI remembers

A chat doesn't know what you said in another one. For what should always hold, use the **Site Brief**: a text AI reads before every answer, in every chat. It can say what your site is about, who visits it, its colors and tone, and what to avoid.

* **To write the first one**, click the idea **Write a site brief from my content** in an empty chat. AI reads your pages and posts and proposes a text.
* **To add to it**, say so in any chat, such as "Remember that we never use red". AI proposes the whole new text. Click the count of changes above the message box to read it, then **Accept**.
* **To write or change it yourself**, go to **Kalium** -> **Settings** -> **AI & MCP** -> **Site Brief**.

What you ask for in a message wins over the brief.

***

### Review the changes

Proposed changes wait in a bar above the message box. It shows how many there are, with a trash button, **Discard All**, and **Accept All** beside it.

* **Accept All** keeps them.
* **Discard All** takes them back.

To decide one at a time, click the count, such as **4 changes**. The list shows each change's area, what it does and what accepting it does, with an X to discard it and a check to accept it. A single change has plain **Accept** and **Discard** buttons in the bar.

One change can use another, such as a header row colored with a token added in the same answer. Accepting the header change accepts the token too, and discarding or undoing the token takes the header change with it. The list says so under both.

Ask for a correction before you decide, and the new change takes the place of the one that waits. This applies to what's saved as soon as you accept it, such as a template part, a code snippet or a font. The earlier message then reads **Replaced**. Discard the new change to get the earlier one back.

Some changes have a line with a caution icon, such as **Text in the footer: a contrast of 2.0:1 is hard to read.** AI checks its own work for text that's hard to read, elements that show nothing, images without alt text, and template parts or snippets that never show. It corrects what it didn't mean to do, and keeps what you asked for with that line. You can still accept the change.

Once the preview shows the changes, the theme also checks the page itself. If something went wrong, the answer says so, such as **The preview shows 1 problem**, and lists it: the page scrolls sideways, an element shows nothing, is cut off or is wider than the screen, or a script failed. Click **Fix** to have AI correct it.

This covers the page and device the preview shows at that moment, so switch the preview to mobile before you ask for a change that matters there. Problems the page already had aren't listed.

The eye icon says whether the preview shows a change:

| Label | What it means |
| --- | --- |
| **Preview only** | The preview shows the change, and it isn't kept yet |
| **Not in the preview** | The preview doesn't show the change. Click **Show in preview** where it's offered |

{% hint style="warning" %}
Screenshot needed: the bar above the message box with changes in several areas, its list open, showing Accept All, the trash button and each change's own X and check.
{% endhint %}

#### What the preview shows

The preview shows nearly every change before you accept it, and only to you: options, layouts, template parts, fonts, page settings, settings and CSS snippets. A new template part shows as if it were published, even though **Accept** saves it as a draft.

These are different:

* **JavaScript snippets** wait until you click **Show in preview**, so you can read what they do first.
* **PHP snippets** never show. They would act on your site before you accept them.
* **Menus** don't show. The list of changes says what the change does: the menu, its items and the menu locations it's assigned to.
* **Premium fonts** that aren't on your site yet don't show. Google Fonts do.
* **Font Preload**, **Pull Google Fonts** and **Font Face Rendering**, in **Kalium** -> **Settings** -> **Typography**, don't show, because saving them changes your font files.
* **A chat you open again** waits for **Show in preview**.

If you change a setting yourself while AI works, your edit stays. The proposed change reads **Not in the preview** and **You changed this during the run.** Open the list and click **Show in preview** under it to see it in place of your edit, and **Discard** to bring your edit back.

#### What Accept does

It depends on what the change is:

| Change | After you accept it |
| --- | --- |
| Theme Options, Style Tokens and builder layouts | Waits in the Customizer until you click **Publish** |
| A new template part | Saved as a draft. Publish it from **Kalium** -> **Template Parts** |
| A change to a published template part, a menu your site shows, code snippets, fonts, the **Kalium** -> **Settings** screen and a page's settings | **Live right away**, without **Publish** |
| A change to a template part that is still a draft, or a snippet saved disabled | Saved, and stays off the site until you publish it |
| A new menu that isn't assigned to a menu location | Saved, and shows nowhere until you assign it to a menu location or pick it in a Menu element |
| A new header, footer or similar entry | Created right away. The Customizer reloads and opens it, with the chat still there |
| Deleting a header, footer or similar entry | **Deleted right away**, with all its options. It can't be undone |

#### What came of a change

After you decide, a line under the answer says where the change stands:

| Line | What it means |
| --- | --- |
| **Accepted. Goes live when you publish.** | Kept with your unpublished Customizer changes |
| **Accepted. Saved as a draft.** | Saved, and not on the site until you publish the draft. For a new menu: until you assign it to a menu location |
| **Accepted.** | Kept in Customizer changes other than the ones you have open now |
| **Live on your site.** | In effect on your site now |
| **Failed:** and a reason | It couldn't be saved |
| **Undone. Your site is as it was.** | You took it back with **Undo** |
| **Discarded. Nothing has changed.** | You discarded it |
| **Replaced by a later change.** | A follow-up took its place |

#### Publish

Clicking **Publish** also accepts every change still marked **Preview only**, in any of your chats. That includes changes that go live as soon as they're accepted, such as settings, fonts and snippets. Discard what you don't want first. Changes marked **Not in the preview** aren't included: they wait until you accept them. Card layouts are the exception: they stay pending until you accept them. See [Card layouts](#card-layouts).

#### Undo and Try another

**Undo** shows beside a change you accepted, where it can be taken back:

* Changes that wait for **Publish** can be undone until you publish, or until you close or reload the Customizer. When the Customizer reloads by itself after a new font or entry, you can still undo them.
* Changes that went live when you accepted them can be undone after that too. Undoing a new code snippet moves it to the trash, and undoing a new font or a new menu deletes it.
* Undoing the deletion of a menu brings it back as a new menu, with its items and the menu locations it had. If a Menu element showed the deleted menu, pick the new one there. Items a plugin had added to it don't come back.
* Creating a template part, or a header, footer or similar entry, can't be undone from the chat. Delete it yourself if you don't want it.
* **Deleting a font, or a header, footer or similar entry, can't be undone at all.** An entry's options are deleted with it.

**Try another** asks for a different answer to your last message. Changes from the first answer that are still **Preview only** are discarded. The arrows beside it switch between the answers.

***

### Chat Settings

Click the gear icon, **Chat Settings**, to change how the open chat works. Click **Done** to go back to it.

* **Effort**: **Low**, **Medium**, **High**, **Extra High** or **Max**. Higher effort uses a stronger model, takes longer and costs more with your provider. A new chat starts with the **Default Effort** set in **Kalium** -> **Settings** -> **AI & MCP**.
* **Scope**: the areas this chat may change. Every area is checked in a new chat. Uncheck one and the assistant still reads it and answers questions about it, but proposes no changes there.

| Scope | What it covers |
| --- | --- |
| **Theme Options** | The Customizer's settings |
| **Style Tokens** | The colors, spacing and other values your settings follow. See [Style Tokens](../styling/style-tokens/README.md) |
| **Typography** | The fonts in **Kalium** -> **Typography**. Administrators only |
| **Laborator Builder Content** | The layouts you build from rows and elements. See [How the Builder Works](../builder/README.md) |
| **Template Parts** | Sections, headers, footers, pages and popups |
| **Menus** | Your navigation menus and the menu locations that show them, **Main Menu** and **Mobile Menu**, as in **Appearance** -> **Menus** |
| **Code Snippets** | PHP, CSS and JavaScript snippets. Administrators only |
| **Settings** | The options in **Kalium** -> **Settings** |
| **Page Settings** | A single page's or post's settings in the [Kalium sidebar](../other/kalium-sidebar.md) |

In **Settings**, some options can only be changed by you, on the screen itself: API keys, **Template Parts Extension**, **Snippet Files**, **Snippets Safe Mode** and everything under **AI & MCP**.

***

### Design a layout from its builder

Every builder has a wand, **Design with AI**, beside its tabs: headers, footers, menu panels, page layouts and cards. A builder docked under the preview also has it, with its label, at the right of the dock's bar. A builder without tabs, such as your social networks, has it at the end of the row with the **Add Element** button. It shows once an AI provider is connected.

1. Open the layout in the Customizer, for example **Blog** -> **Single Page**.
2. Click the wand. A chat about that layout opens over the section, with ideas of its own. The builder and the preview stay where they were.
3. Describe what you want and send it. While AI works, the builder is locked and reads **The builder unlocks when AI finishes**.
4. Look at the result in the builder and in the preview, then click **Accept** or **Discard**.
5. Click **Publish**.

Click the wand again to hide the chat, and once more to show it. The layout's name in the chat's top bar also takes you back to the builder.

<figure><img src="../.gitbook/assets/ai-assistant-builder-chat.png" alt="The Customizer with Design with AI pressed in the dock's bar and the chat about Archive Page open in the sidebar"><figcaption><p>The chat about Blog -> Archive Page, opened from the dock's wand</p></figcaption></figure>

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

### Menus

The assistant builds and changes the menus you manage in **Appearance** -> **Menus**. Ask for "a main menu with Home, Shop, Blog and Contact", for example, and it can propose both the menu and the menu location that shows it. Kalium has two menu locations, **Main Menu** and **Mobile Menu**.

* A menu can link to pages, posts, categories and other terms, post type archives and custom links, with dropdowns.
* In a menu you already have, it can add, rename, move or remove items. Items a plugin added stay as they are.
* A change to a menu your site shows goes live when you accept it. A new menu that isn't assigned anywhere is saved and waits.
* How a menu looks is set in the builder's Menu element and the Theme Options, which the same request can change.

{% hint style="info" %}
A menu change doesn't show in the preview. Read what it does in the list of changes before you accept it.
{% endhint %}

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
| **AI** | On | Turns on Kalium's AI, using the AI provider from **Settings** -> **Connectors**, and makes your site available to AI apps over MCP. Off, every AI feature of the theme is off, MCP included |
| **AI Assistant** | On | Shows the assistant in the Customizer, the wand on each builder and the **Design with AI** quick link. Shown while **AI** is on |
| **Default Effort** | **Medium** | The effort new chats start with. Each chat can change its own. Higher gives better results but costs more. Shown while **AI** and **AI Assistant** are on |
| **Site Brief** | Empty | A few sentences about your site that AI reads before every answer, up to 2,000 characters. See [What AI remembers](#what-ai-remembers). Shown while **AI** is on |

Below them, **Connect over MCP** has the steps to connect an AI app. See [Connect Claude or ChatGPT](connect-ai-apps.md).

<figure><img src="../.gitbook/assets/ai-assistant-ai-mcp-settings.png" alt="The AI & MCP settings with AI and AI Assistant on, Default Effort set to Medium, and an empty Site Brief"><figcaption><p>Kalium -> Settings -> AI & MCP</p></figcaption></figure>

#### Connect an AI app over MCP

MCP, the Model Context Protocol, is how an AI app outside WordPress, such as Claude or the ChatGPT desktop app, works with your site. You chat in that app instead of the Customizer. While **AI** is on, the **Connect over MCP** steps on this screen add your site to it. For the whole setup, step by step:

{% content-ref url="connect-ai-apps.md" %}
[connect-ai-apps.md](connect-ai-apps.md)
{% endcontent-ref %}

It needs the **MCP Adapter** plugin. Kalium runs its own MCP server on your site, so the app gets each of Kalium's tools by name, with a short guide on how to use them. The app signs in as one of your site's users and can do only what that user can.

What the app changes lands in the same places as in [What Accept does](#what-accept-does), but there is no **Accept** step in Kalium:

* Theme Options, Style Tokens and builder layouts are saved as an unpublished Customizer draft. The app gets a link to it, where you review and publish it. It can also publish the draft itself.
* Template parts are created as drafts. The app can publish them too.
* Everything else goes live when the app saves it.

The app can read your site with Kalium's tools without an active license. Changing it, and running agents, needs one.

#### What uses your provider's credits

| Feature | Uses the provider in **Settings** -> **Connectors** |
| --- | --- |
| **AI Assistant** | Yes, for each message and for naming a new chat |
| **An app connected over MCP** | No. The app uses its own AI |
| **Kalium's agents, run by that app** | Yes, on top of what the app itself uses |

What a request costs depends on your provider, the effort and the request.

***

### If something is missing

<details>

<summary>There's no AI Assistant in the Customizer</summary>

Check that your site runs WordPress 7.2 or later, and that **AI** and **AI Assistant** are on under **Kalium** -> **Settings** -> **AI & MCP**. If that section is missing too, the WordPress version is the reason. If everything is on, a plugin or your host may have turned AI off for WordPress.

</details>

<details>

<summary>The builders have no wand</summary>

Connect an AI provider in **Settings** -> **Connectors**, then load the Customizer again.

</details>

<details>

<summary>Typography and Code Snippets aren't listed under Scope</summary>

Only administrators get them.

</details>

<details>

<summary>The assistant says it can't change something</summary>

Open **Chat Settings** and check that the area is checked under **Scope**.

</details>

<details>

<summary>An accepted change isn't on the site</summary>

Read the line under the answer. **Goes live when you publish** waits for **Publish**, and **Saved as a draft** waits in **Kalium** -> **Template Parts**, or for a new menu, in **Appearance** -> **Menus** until you assign it to a menu location. If it reads **Live on your site.**, clear your caches. See [A Setting Isn't Working](../troubleshooting/settings-not-applying.md).

</details>
