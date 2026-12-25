---
description: >-
  The six ideas Kalium 5 is built on, a walk through the screens you work in,
  and how the theme puts a page together.
---

# A Tour of Kalium 5

Kalium 5 is built on six ideas. Knowing them tells you where a setting lives, and where to look when a page doesn't show what you expect.

### The ideas

#### Pages are layouts you build

The header, the footer, the blog, the shop, the search results and plain pages are each a layout: rows, columns and elements you arrange in the Customizer, starting from a template.

<figure><img src="../.gitbook/assets/builder-anatomy-overview.png" alt="The Customizer at Blog, Archive Page, with the layout built in the dock under the preview"><figcaption><p>The blog's archive in Kalium 5: a layout in the Customizer, with the preview above it</p></figcaption></figure>

#### One builder everywhere

The same builder lays out all of them, so what you learn in the header works in the shop. [The Builder](../builder/README.md) shows the screen, and [Building a Layout](../builder/building-a-layout.md) the tasks.

#### Exceptions are views and conditions

When some pages have to look different, you describe the exception once and say where it applies:

* A view is another layout for the same kind of page, for example an archive layout for one blog category. See [Views](../builder/views.md).
* A custom header or footer replaces the **Global Header** or **Global Footer** on some pages. See [Custom Headers](../general/header/custom-headers.md).
* Display Conditions decide where a view, a header, a footer or a single element shows. See [Display Conditions](../builder/display-conditions.md).

A setting that belongs to one page only, such as its logo or its container width, is in the block editor's **Kalium** sidebar. See [Kalium Sidebar](../other/kalium-sidebar.md).

#### Design values live in one place

Colors, fonts, spacing, corners, shadows and timing are Style Tokens, in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**. A setting can follow a token instead of holding its own value, so you change a token once and everything that follows it changes too. See [Style Tokens](../styling/style-tokens/README.md).

#### The Customizer styles a feature, Theme Settings switches it

**Appearance** -> **Customize** decides how your site looks: layouts, colors, typography. **Kalium** -> **Settings** decides which features exist, such as template parts, custom post types, the portfolio and the shop's wishlist. Its settings save as you change them. See [Theme Settings](theme-settings/README.md).

#### Changes go live when you publish

Every layout is a Customizer setting. You see each change in the preview, and your visitors see it after you click **Publish**. A few actions save at once: adding, duplicating, renaming, deleting and reordering views, headers and footers.

### A walk through the screens

If you followed [Your First Hour](your-first-hour.md), you've already opened the Customizer, the header and a page. This walk goes to the places it skipped.

{% stepper %}
{% step %}
#### The blog

1. Go to **Appearance** -> **Customize** -> **Blog** -> **Archive Page**. This is the layout of the posts page and the blog's archives.
2. Open **Post Card**. This is the card each post shows in, as a template you edit in the builder.
3. Go back and open **Single Page**, the layout of each post.

The shop, the search page and pages work the same way, each in its own section. See [Blog](../post-types/blog/README.md).
{% endstep %}

{% step %}
#### The style guide

1. Open **Styling** -> **Typography**.
2. Click **Preview Style Guide**, the book icon in the section's title bar.

The preview shows your colors, type, links, buttons and forms on one page. See [Style Guide](../styling/style-guide.md).
{% endstep %}

{% step %}
#### One page's own settings

1. Edit a page in the block editor.
2. Click the **Kalium** icon in the editor's top bar.
3. Open its panels: **Layout**, **Header**, **Footer** and **Custom CSS**.

A page starts on **Inherit** in the **Header** and **Footer** panels, which means it follows the site.

{% hint style="warning" %}
Screenshot needed: edit any page in the block editor and click the Kalium icon in the top bar. Show: the editor with the Kalium sidebar open and its "Layout", "Header", "Footer" and "Custom CSS" panels collapsed; the Kalium icon in the top bar must be in the frame. Caption: "The Kalium sidebar".
{% endhint %}
{% endstep %}

{% step %}
#### The Kalium menu

1. Go to **Kalium** -> **Dashboard**. It holds shortcuts into the Customizer, your license and the **System Status** card. See [Dashboard](dashboard.md).
2. Go to **Kalium** -> **Settings** and look through its sections.
{% endstep %}
{% endstepper %}

### How a page comes together

When a visitor opens a page, Kalium decides these parts in order:

1. The header. A Header template part whose conditions match replaces every header. Otherwise the last switched-on custom header whose conditions match wins, and the **Global Header** covers the rest. The page's **Header** panel in the Kalium sidebar can hide the header or change its logo, transparency and stickiness on that page.
2. The layout. The page's section picks the last switched-on view whose conditions match, or else the default view.
3. Template parts. Sections print at the locations you placed them, including locations inside the layouts, such as before the loop.
4. The footer, chosen the same way as the header.
5. The styling. Style Tokens, the **Styling** settings and each element's own settings decide how it all looks.

So when something on a page isn't what you expect, ask which header, which view and which template parts matched it. [Custom Headers](../general/header/custom-headers.md) and [Views](../builder/views.md) explain the rules.

{% hint style="info" %}
Coming from Kalium 4? [What Changes in Kalium 5](migrating-from-kalium-4-to-5/what-changes.md) lists where each option went.
{% endhint %}

From here, the builder is the thing to learn next.

{% content-ref url="../builder/README.md" %}
[README.md](../builder/README.md)
{% endcontent-ref %}
