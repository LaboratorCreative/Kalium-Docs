---
description: >-
  Every shortcode Kalium registers, with its attributes: the copyright line,
  social icons, sections, snippets, like and share buttons, the date, and the
  video and audio additions.
---

# Shortcodes

A shortcode is a short tag in square brackets that WordPress replaces with content when the page loads. This page lists every shortcode Kalium registers, with its attributes and defaults, and what to check when one doesn't work.

`[date format="Y"]` becomes the current year, and `[kalium_social_icons]` becomes your row of social links. Shortcodes help wherever you can type text but can't add an element.

Kalium's footer templates already use one. Every footer template except **Minimal** prints its copyright line with `[kalium_site_info]` in a **Text** element, which is why the year updates itself.

***

### Where shortcodes work

| Place | Works |
| --- | --- |
| Post and page content | Yes |
| The builder's **Text** element | Yes |
| Text widgets | Yes |
| WPBakery's **Text Block** | Yes |
| Other builder and Customizer text fields | Only where the field says so |

A field that runs shortcodes says *HTML and shortcodes are supported.* below it, as the builder's **Text** element does.

{% hint style="info" %}
**A shortcode prints as plain text** when the field you put it in doesn't run shortcodes. Move it to page content, a text widget or a builder **Text** element.
{% endhint %}

***

### All shortcodes

| Shortcode | Shows | Registered |
| --- | --- | --- |
| `[kalium_site_info]` | The copyright line | Always |
| `[kalium_social_icons]` | A social icons group | Always |
| `[lab_social_networks]` | The global social icons, older form | Always |
| `[kalium_section]` | A **Section** template part | While **Template Parts Extension** is on |
| `[kalium_snippet]` | A **Snippet** template part | While **Template Parts Extension** is on |
| `[kalium_ajax_like_button]` | A like button with its count | Always |
| `[kalium_portfolio_share_buttons]` | A portfolio item's share buttons | Always |
| `[kalium_wishlist]` | The visitor's wishlist. See [Wishlist](../post-types/woocommerce/general-settings/wishlist.md#the-shortcode) | While WooCommerce is active |
| `[kalium_compare]` | The visitor's product comparison. See [Compare](../post-types/woocommerce/general-settings/compare.md#the-shortcode) | While WooCommerce is active |
| `[date]` | Today's date | Unless a plugin already registered `[date]` |

Kalium also adds attributes to WordPress's `[video]` and `[audio]` (see [Video and audio](#video-and-audio)). The WPBakery elements Kalium adds are shortcodes too, such as `[lab_blog_posts]`, but you add those through WPBakery. See [WPBakery](page-builders/wpbakery.md).

***

### The copyright line

#### `[kalium_site_info]`

| Attribute | Default |
| --- | --- |
| `display` | `{copyright} {year} {site_title}`, then a dash and `{theme_credits}` |

Four placeholders are replaced with real values:

| Placeholder | Becomes |
| --- | --- |
| `{copyright}` | © |
| `{year}` | The current year |
| `{site_title}` | Your **Site Title** from **Settings** -> **General** |
| `{theme_credits}` | "WordPress theme by Laborator", with a link |

To remove the theme credit and keep a year that updates itself:

```
[kalium_site_info display="{copyright} {year} {site_title}"]
```

Anything that isn't a placeholder prints as you wrote it:

```
[kalium_site_info display="{copyright} {year} {site_title}. All rights reserved."]
```

{% content-ref url="../general/footer/adding-editing-content.md" %}
[adding-editing-content.md](../general/footer/adding-editing-content.md)
{% endcontent-ref %}

***

### Social icons

#### `[kalium_social_icons]`

Shows the icons of a social icons group from **Appearance** -> **Customize** -> **General** -> **Social Icons**. The attributes change only how they look.

| Attribute | Values | Default |
| --- | --- | --- |
| `group` | A group's number, for example `2` | The **Global Social Icons** |
| `display` | `icon`, `label` or `both` | `icon` |
| `gap` | The gap between icons: a number in pixels, or a value with a unit such as `1.5em` | The theme's gap |
| `icon_size` | The icon size: a number in pixels, or a value with a unit | The theme's size |
| `shape` | `circle` or `square` | No shape |
| `shape_radius` | A square's corner radius: a number in pixels, or a value with a unit | Square corners |
| `shape_padding` | The space around the icon in its shape: a number in pixels, or a value with a unit | `0.55em`, which grows with the icon |
| `shape_fill` | `solid` or `outline` | `solid` |
| `new_tab` | `yes` / `no` | `yes` |
| `no_follow` | `yes` / `no` | `no` |

Six color attributes take `brand`, each icon's **Brand Color**, or any CSS color:

| Attribute | Colors |
| --- | --- |
| `color` | The icons |
| `color_hover` | The icons on hover |
| `label_color` | The labels. Empty, they take the icons' color |
| `label_color_hover` | The labels on hover |
| `shape_color` | The shapes. Empty, a solid shape takes the page background and an outline the icon's color |
| `shape_color_hover` | The shapes on hover. Empty, it follows `shape_color` |

```
[kalium_social_icons group="2" shape="circle" shape_color="brand" color="#ffffff"]
```

Each group shows its number, and a shortcode example, below its icons in the Customizer. A deleted group's number shows the **Global Social Icons**.

<details>

<summary>Shortcodes written for Kalium 4</summary>

Shortcodes written for Kalium 4 keep working. Their attributes are read as the new ones, and a new attribute wins over its old one:

| Kalium 4 | Read as |
| --- | --- |
| `icon` and `label`, `yes` / `no` | `display`. With both `no`, nothing shows |
| `spacing` and `size` | `gap` and `icon_size` |
| `radius` | `rounded` is `shape="circle"`, `square` is `shape="square"`, and a value such as `8px` a square with that `shape_radius` |
| `outline="yes"` | `shape_fill="outline"` |
| `label_hover` | `label_color_hover` |
| `background` and `background_hover` | `shape_color` and `shape_color_hover`. On a shape, `background="brand"` also turns the icons the page background color, or brand with `outline="yes"`, and the labels brand, as in Kalium 4 |

</details>

{% hint style="info" %}
**Nothing appears?** The group has no icons.

**`shape_color`, `shape_fill` or `shape_padding` is ignored?** They need a shape. Set `shape` first.
{% endhint %}

{% content-ref url="social-icons.md" %}
[social-icons.md](social-icons.md)
{% endcontent-ref %}

#### `[lab_social_networks]`

The original social shortcode, kept so that older pages keep working. It shows the **Global Social Icons** as labels. Use `[kalium_social_icons]` for anything new.

***

### Template parts and snippets

Both shortcodes are registered only while **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts**. The Template Parts list shows each section's and snippet's tag in its **Shortcode** column.

#### `[kalium_section]`

Places a template part of type **Section** where you put the tag.

| Attribute | Values | Default |
| --- | --- | --- |
| `id` | The template part's ID | `0` |
| `check_conditions` | `yes` / `no` | `no` |

```
[kalium_section id="482"]
```

Display Conditions are skipped by default, so the section shows where you put it. Set `check_conditions="yes"` to show it only where its conditions match.

{% hint style="info" %}
**Nothing renders?** The ID must belong to a template part whose **Type** is **Section**. Any other type shows nothing.
{% endhint %}

#### `[kalium_snippet]`

Runs a template part of type **Snippet** in place of the tag.

| Attribute | Values | Default |
| --- | --- | --- |
| `id` | The snippet's ID | `0` |
| `check_conditions` | `yes` / `no` | `no` |
| Any other attribute | Any text | None |

```
[kalium_snippet id="512" title="Hello" count="3"]
```

Any other attribute you add is passed to the snippet's code, so one snippet can print different output in different places.

Only an enabled snippet runs. A disabled one shows nothing.

{% content-ref url="../template-parts/creating-template-parts/code-snippets/" %}
[code-snippets](../template-parts/creating-template-parts/code-snippets/)
{% endcontent-ref %}

***

### Likes and sharing

#### `[kalium_ajax_like_button]`

The like button, with its count.

| Attribute | Default |
| --- | --- |
| `id` | The current post |

It shows only for a post whose post type has likes:

* A custom post type, with **Post Likes** on in **Kalium** -> **Settings** -> **Custom Post Types**. See [Post Likes](../post-types/custom-post-types/post-likes.md).
* A portfolio post type, with **Like Feature** on in **Appearance** -> **Customize** -> **Portfolio** -> **Portfolio Page**.

For any other post, it shows nothing.

#### `[kalium_portfolio_share_buttons]`

A portfolio item's share buttons.

| Attribute | Default |
| --- | --- |
| `id` | The current post |

The networks come from **Share Networks**, and the look (**Labels** or **Icons**) from **Layout**, both in **Appearance** -> **Customize** -> **Portfolio** -> **Project Page** -> **Social Sharing**. For a post that isn't a portfolio item, the first portfolio post type's settings apply.

***

### Dates

#### `[date]`

Prints today's date.

| Attribute | Default |
| --- | --- |
| `format` | Your **Date Format** from **Settings** -> **General** |

```
[date format="Y"]
```

That prints the year alone.

{% hint style="info" %}
Kalium registers `[date]` only if no plugin has registered it first. If the output looks unfamiliar, another plugin owns the tag.
{% endhint %}

***

### Video and audio

Kalium adds attributes to WordPress's own `[video]` and `[audio]` shortcodes.

| Attribute | Values | Applies to |
| --- | --- | --- |
| `autoplay` | Also takes `on-viewport`: starts playback when the video scrolls into view | video |
| `playsinline` | `yes` / `no`: plays inline on iPhone instead of going full screen | video |
| `object_fit` | `contain` / `cover`: how the video fills its box | video |
| `controls` | `yes` / `no`: shows or hides the controls | both |
| `poster` | An attachment ID as well as a URL. On `[audio]`, adds an image | both |

```
[video src="film.mp4" autoplay="on-viewport" object_fit="cover" playsinline="yes"]
```

The site-wide settings are in **Appearance** -> **Customize** -> **General** -> **Media**, among them **Media Player**, **Autoplay Videos**, **Auto Repeat** and **Default YouTube Player**. An attribute on the shortcode wins over the site-wide setting.

{% hint style="info" %}
**A video won't autoplay.** Browsers block autoplay with sound. Kalium mutes an autoplaying `[video]` for you, unless the shortcode sets `muted` itself. `[audio]` is never muted. `autoplay="on-viewport"` is the most reliable choice.

**Every video on the site autoplays.** That's **Autoplay Videos** in **General** -> **Media**, not the shortcode.

**`[audio]` is small.** Without a `poster`, it's a narrow bar. Set a `width`, or add a `poster` image.
{% endhint %}

{% content-ref url="video-and-audio.md" %}
[video-and-audio.md](video-and-audio.md)
{% endcontent-ref %}

***

### When a shortcode doesn't work

<details>

<summary>It prints as plain text</summary>

The field doesn't run shortcodes. Move it to page content, a text widget or a builder **Text** element.

</details>

<details>

<summary><code>[acf]</code> does nothing</summary>

Kalium turns off ACF's shortcode. Use a builder element or a template part to show a custom field.

</details>

<details>

<summary><code>[kalium_section]</code> or <code>[kalium_snippet]</code> shows nothing</summary>

Check that **Template Parts Extension** is on, that the ID is right, and that the template part has the right **Type** and is enabled. A PHP snippet that prints nothing shows nothing, and that isn't an error.

</details>

<details>

<summary><code>[kalium_ajax_like_button]</code> shows nothing</summary>

The post's type has no likes. See [Likes and sharing](#likes-and-sharing).

</details>
