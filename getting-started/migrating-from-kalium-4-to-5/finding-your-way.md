---
description: >-
  A walkthrough for Kalium 4 users: the ideas behind Kalium 5, a first tour of
  an upgraded site, how a page comes together, and the habits to change.
---

# Finding Your Way in Kalium 5

Kalium 5 changes how you work with the theme more than it changes how your site looks. This page is for Kalium 4 users. It explains the ideas behind Kalium 5, takes you on a first tour of an upgraded site, shows how a page comes together, and lists the Kalium 4 habits to change.

To run the upgrade itself, see [Migrating from Kalium 4 to 5](README.md). For the full list of what moved, see [What Changes in Kalium 5](what-changes.md).

***

### The ideas behind Kalium 5

#### Pages are layouts you build, not lists of options

In Kalium 4, the header, the blog, the shop and the search results each had a panel of options, such as **Blog Page** and **Post Page**, and the theme drew the page from your choices. In Kalium 5, each of them is a layout: rows, columns and elements you arrange yourself in the Customizer, starting from a template.

You don't lose your work. The upgrade builds each layout from your Kalium 4 settings, and the templates and cards it creates carry **(4.x)** in their names.

<figure><img src="../../.gitbook/assets/builder-anatomy-overview.png" alt="The Customizer at Blog, Archive Page, with the layout built in the dock under the preview"><figcaption><p>The blog's archive in Kalium 5: a layout in the Customizer, with the preview above it</p></figcaption></figure>

#### One builder everywhere

The same builder lays out the header, the footer, pages, the blog, custom post types, the search page and the store. Once you know it in one place, you know it in all of them. Start with [Builder Anatomy](../../builder/anatomy.md) for the screen, then [How the Builder Works](../../builder/README.md) for the tasks.

#### Exceptions are views and conditions

In Kalium 4, a page that had to look different carried its own settings. In Kalium 5, you describe the exception once and say where it applies:

* **A view** is another layout for the same kind of page, for example an archive layout for one blog category. See [Views](../../builder/views.md).
* **A custom header or footer** replaces the Global Header or Global Footer on some pages. See [Custom Headers](../../general/header/custom-headers.md).
* **Display Conditions** decide where a view, a header, a footer or a builder element shows. They're the same rules template parts use. See [Display Conditions](../../template-parts/settings/display-conditions.md).

For a setting that belongs to one page only, such as its logo or its container width, use the block editor's **Kalium** sidebar. See [Kalium Sidebar](../../other/kalium-sidebar.md).

#### Design values live in one place

Colors, fonts, spacing, corners, shadows and timing are **Style Tokens**, in **Appearance** -> **Customize** -> **Styling** -> **Style Tokens**. A setting can follow a token instead of holding its own value, so you change a token once and everything that follows it changes too. Your Kalium 4 Theme Colors are tokens now. See [Style Tokens](../../styling/style-tokens/README.md).

Text sizes and fonts for the whole site are in **Styling** -> **Typography**, where Kalium 4's **Font Sizes** went. See [Typography](../../styling/typography.md).

#### The Customizer styles a feature, Theme Settings switches it

* **Appearance** -> **Customize** decides how your site looks: layouts, colors, typography.
* **Kalium** -> **Settings** decides which features exist: template parts, custom post types, the portfolio, performance and more. Its settings save at once.

See [Theme Settings](../theme-settings/README.md).

#### Nothing goes live until you publish

Every layout is a Customizer setting. You see each change in the preview, and your visitors see it only after you click **Publish**. A few actions save at once: adding, duplicating, renaming, deleting and reordering views, headers and footers.

***

### A first tour after the upgrade

Do this on your staging copy, right after the database upgrade finishes.

#### 1. Start from the page

1. Go to **Appearance** -> **Customize**.
2. In the preview, point at the header.
3. Click the **Edit** button that appears, for example **Edit Global Header**.

The Customizer opens the section that styles that part of the page. It works for the header and footer, the menu panels, sidebars, and the layout of the page you're looking at. When you don't know where a setting lives, start here.

#### 2. Look at your header

Your Kalium 4 header is now the **Global Header**, in **Header** -> **Global Header**. Its layout has three fixed rows, **Top**, **Main** and **Bottom**, with your logo, menus and buttons as elements. Each header has its own sticky and transparent behavior, mobile menu and menu panels, in its own settings. See [Header](../../general/header/README.md).

#### 3. Look at your blog

1. Open **Blog** -> **Archive Page**. This is the layout of the posts page and the blog's archives.
2. Under **Posts Loop**, click **Post Card**. This is the card each post shows in, as a template you edit in the builder.
3. Go back and open **Single Page**, the layout of each post.

The shop, the search page and pages work the same way, each in its own section. See [Blog](../../post-types/blog/README.md).

#### 4. Check your styling

1. Open **Styling** -> **Style Tokens** -> **Colors**. **Color 1** to **Color 8** hold your Kalium 4 Theme Colors.
2. Open **Styling** -> **Typography** and check the body, heading and button sizes.
3. Click **Preview Style Guide**, the book icon in the section's title bar. The preview shows your colors, type, links, buttons and forms on one page.

See [Style Guide](../../styling/style-guide.md).

#### 5. Open one page's own settings

1. Edit a page in the block editor.
2. Click the **Kalium** icon in the editor's top bar.
3. Open its panels: **Layout**, **Header**, **Footer** and **Custom CSS**.

This is where Kalium 4's per-page header settings, custom container width and page CSS went. A page starts on **Inherit** in the **Header** and **Footer** panels, which means it follows the site.

#### 6. Visit Theme Settings

Go to **Kalium** -> **Settings**. **Performance** and the Google Maps API key, under **Integrations**, moved here from the Customizer.

***

### How a page comes together

When a visitor opens a page, Kalium builds it from these parts, in this order of decision:

1. **The header.** A Header template part whose conditions match replaces every header. Otherwise the last switched-on custom header whose conditions match wins, and the Global Header covers the rest. The page's **Header** panel in the Kalium sidebar can hide the header or change its logo, transparency and stickiness on that page.
2. **The layout.** The page's section picks a view: the last switched-on view whose conditions match, or the default view. The view's layout lays out the content.
3. **Template parts.** Sections print at the locations you placed them, including locations inside the layouts, such as before the loop.
4. **The footer.** Chosen the same way as the header.
5. **The styling.** Style Tokens, **Styling** settings and each element's own settings decide how it all looks.

So when something on a page isn't what you expect, ask which header, which view and which template parts matched it. [Which header shows](../../general/header/custom-headers.md#which-header-shows) and [Which view shows](../../builder/views.md#which-view-shows) explain the rules.

***

### Habits to change

| In Kalium 4, you... | In Kalium 5, you... |
| --- | --- |
| Changed the blog in **Blog Page** and **Post Page** options | Change the **Archive Page** and **Single Page** layouts, and the **Post Card**, under **Blog** |
| Gave a page its own header styling | Add a custom header with Display Conditions, or use the page's **Header** panel in the Kalium sidebar for its logo, transparency and stickiness |
| Set a page's container width or CSS in **Parameters and Options** | Use the page's **Layout** and **Custom CSS** panels in the Kalium sidebar. Portfolio items still use **Parameters and Options** |
| Changed a Theme Color | Change its color token in **Styling** -> **Style Tokens** |
| Set text sizes in **Font Sizes** | Set them in **Styling** -> **Typography**, or in the settings of the element they style |
| Copied a template file into a child theme to change it | Change the layout in the builder, or add Custom CSS. Many Kalium 4 template files no longer load |
| Turned on the breadcrumb bar | Add the **Breadcrumb** element to your header |
| Relied on Theme Backups before an update | Back up the site yourself, and use **Version Control** to go back to a version |
| Read the **Status** tab | Open **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**, or the **System Status** card on the Kalium dashboard |
| Wrote CSS for the theme's own class names | Give the element a class in its **CSS Classes** setting. Converted elements keep their Kalium 4 class names |

[What Changes in Kalium 5](what-changes.md) covers each of these in detail, area by area.

{% content-ref url="what-changes.md" %}
[what-changes.md](what-changes.md)
{% endcontent-ref %}
