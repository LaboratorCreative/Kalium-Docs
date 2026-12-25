---
description: What the preview shows of a change the AI Assistant proposes, and what Accept, Publish and Undo do with it.
---

# Reviewing Changes

The changes the [AI Assistant](ai-assistant.md) proposes wait in a bar above the message box until you accept or discard them. Most show in the preview first, and only to you.

### Accept or discard

The bar shows how many changes wait, with **Accept All** and a trash button, **Discard All**. A single change has **Accept** and **Discard**.

To decide one at a time, click the count, such as **4 changes**. Each row names the change's area, what it does and what accepting it does, with a check to accept it and an X to discard it.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> AI Assistant after a request that changed options, a style token and a layout, with the count in the bar clicked. Show: the open list with Accept All, the trash button, each row's X and check, and one row with a caution line; crop out the preview. Caption: "The changes that wait, with the list open".
{% endhint %}

* A change can use another, such as a header row colored with a token added in the same answer. Accepting the row accepts the token, and discarding or undoing the token takes the row with it. The list says so under both.
* Ask for a correction before you decide, and the new change replaces the one that waits. The earlier message then reads **Replaced**. Discard the new change to get the earlier one back.

### Warnings

AI checks its own work for text that's hard to read, elements that show nothing, images without alt text, and template parts or snippets that never show. It corrects what it didn't mean, and marks what you asked for with a caution line, such as **Text in the footer: a contrast of 2.0:1 is hard to read.** You can still accept the change.

Once the preview shows the changes, the theme checks the page too: whether it scrolls sideways, an element shows nothing, is cut off or is wider than the screen, or a script failed. The answer then reads **The preview shows 1 problem** and lists it. Click **Fix** to have AI correct it.

The check covers the page and the device in the preview at that moment, so switch the preview to mobile before a request that matters there. Problems the page already had aren't listed.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> AI Assistant after a request that made an element wider than the screen (for example a fixed width of 2000px on a header row). Show: the answer with "The preview shows 1 problem", the problem's line and the Fix button. Caption: "A problem the preview found".
{% endhint %}

### What the preview shows

An eye icon on each change reads **Preview only** while the preview shows it, or **Not in the preview**, with **Show in preview** where the change can be shown.

The preview shows options, layouts, template parts, fonts, page settings, settings and CSS snippets. A new template part shows as if it were published. The rest:

| Change | In the preview |
| --- | --- |
| JavaScript snippets | After you click **Show in preview**, so you can read the code first |
| PHP snippets | Never. They would act on your site before you accept them |
| Menus | Never. The list says what the change does: the menu, its items and its menu locations |
| Premium fonts your site doesn't have yet | No. Google Fonts show |
| **Font Preload**, **Pull Google Fonts** and **Font Face Rendering** | No, because saving them changes your font files |
| A chat you open again | After you click **Show in preview** |

If you change a setting yourself while AI works, your edit stays and the proposed change reads **You changed this during the run.** Click **Show in preview** under it to see it in place of your edit, or **Discard** to keep yours.

### What Accept does

A line under the answer says where each change stands after you decide:

| Line | What it means | Which changes |
| --- | --- | --- |
| **Accepted. Goes live when you publish.** | Kept with your unpublished Customizer changes | Theme Options, Style Tokens and builder layouts |
| **Accepted.** | The same, in a Customizer draft other than the one you have open | The same |
| **Accepted. Saved as a draft.** | Saved, and off the site until you publish the draft in **Kalium** -> **Template Parts** or assign the menu in **Appearance** -> **Menus** | A new template part, a change to one that's still a draft, a snippet saved disabled, a new menu assigned to no menu location |
| **Live on your site.** | In effect now, without **Publish** | A change to a published template part or to a menu your site shows, code snippets, fonts, **Kalium** -> **Settings** and a page's settings |
| **Failed:** and a reason | It couldn't be saved | |
| **Discarded. Nothing has changed.** | You discarded it | |
| **Replaced by a later change.** | A correction took its place | |
| **Undone. Your site is as it was.** | You took it back with **Undo** | |

{% hint style="warning" %}
A new header, footer or similar entry is created as soon as you accept it, and the Customizer reloads and opens it with the chat still there. Deleting one is immediate too: its options go with it, and it can't be undone.
{% endhint %}

When a change reads **Live on your site.** and the site doesn't show it, a cache is serving the old page. See [Where to Start](../troubleshooting/README.md).

### Publish

**Publish** also accepts every change still marked **Preview only**, in any of your chats, including the ones that go live at once, such as settings, fonts and snippets. Discard what you don't want first. Changes marked **Not in the preview** and card layouts wait until you accept them yourself.

### Undo and Try another

**Undo** shows beside an accepted change that can be taken back:

* A change that waits for **Publish** can be undone until you publish, close the Customizer or reload it. A reload the Customizer does by itself, after a new font or entry, doesn't count.
* A change that went live can be undone afterward too. Undoing a new snippet moves it to the trash. Undoing a new font or a new menu deletes it.
* Undoing a deleted menu brings it back as a new menu with its items and menu locations. Pick it again in a Menu element that showed the old one. Items a plugin had added don't come back.
* A new template part, header, footer or similar entry has no **Undo**. Delete it yourself.
* A deleted font, header, footer or similar entry can't be brought back at all.

**Try another** asks for a different answer to your last message. Changes of the first answer that are still **Preview only** are discarded, and the arrows beside the button switch between the answers.

### Card layouts

A card, such as the [Post Card](../post-types/blog/post-card.md), takes its layout from a template. An accepted change to a card is saved as one of your **User Templates** under the name in the **Template name** field. If the card already uses one of your User Templates, the edits go into it. Otherwise a new one is added and selected, named after the old template with **(Edited)**, or **AI Layout**. Change the name before you click **Accept**, then click **Publish** for the card to show on your site.

{% hint style="warning" %}
Screenshot needed: Appearance -> Customize -> Blog -> Post Card with the wand's chat open after a request that changed the card, before accepting. Show: the bar with the Template name field above Accept and Discard. Caption: "A card change, saved as a User Template".
{% endhint %}
