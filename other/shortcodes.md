---
description: >-
  Every shortcode Kalium registers, with its attributes and defaults, and the
  attributes it adds to WordPress's video and audio shortcodes.
---

# Shortcodes

A shortcode is a tag in square brackets that WordPress replaces with content when the page loads: `[date format="Y"]` becomes the current year. Use one wherever you can type text but can't add an element.

Shortcodes run in post and page content, the builder's **Text** element, text widgets, Elementor's **Shortcode** widget and WPBakery's **Text Block**. Another field runs them only when it says *HTML and shortcodes are supported.* below it. Anywhere else, the tag prints as plain text.

Try one now: Kalium's footer templates, except **Minimal**, print their copyright line with `[kalium_site_info]` in a **Text** element. Open it in **Footer** -> **Global Footer** and change the text around the tag.

### All shortcodes

| Shortcode | Shows | Available |
| --- | --- | --- |
| `[kalium_site_info]` | The copyright line | Always |
| `[kalium_social_icons]` | A social icons group | Always |
| `[lab_social_networks]` | The global social icons, older form | Always |
| `[kalium_section]` | A Section template part | While **Template Parts Extension** is on |
| `[kalium_snippet]` | A Snippet template part | While **Template Parts Extension** is on |
| `[kalium_ajax_like_button]` | A like button with its count | Always |
| `[kalium_portfolio_share_buttons]` | A portfolio item's share buttons | While **Portfolio Extension** is on |
| `[kalium_wishlist]` | The visitor's wishlist. See [Wishlist](../post-types/woocommerce/general-settings/wishlist.md) | While WooCommerce is active |
| `[kalium_compare]` | The visitor's product comparison. See [Compare](../post-types/woocommerce/general-settings/compare.md) | While WooCommerce is active |
| `[date]` | Today's date | Unless a plugin already registered `[date]` |

Kalium turns off ACF's `[acf]` shortcode. To show a custom field, use the builder's **Post Custom Field** element.

### `[kalium_site_info]`

| Attribute | Default |
| --- | --- |
| `display` | `{copyright} {year} {site_title}`, then a dash and `{theme_credits}` |

| Placeholder | Becomes |
| --- | --- |
| `{copyright}` | © |
| `{year}` | The current year |
| `{site_title}` | Your **Site Title** from **Settings** -> **General** |
| `{theme_credits}` | "WordPress theme by Laborator", with a link |

Anything that isn't a placeholder prints as you wrote it. This line drops the theme credit and keeps a year that updates itself:

```
[kalium_site_info display="{copyright} {year} {site_title}. All rights reserved."]
```

### `[kalium_social_icons]`

The icons of a group from **Appearance** -> **Customize** -> **General** -> **Social Icons**. The attributes change only how they look. See [Social Icons](social-icons.md).

| Attribute | Values | Default |
| --- | --- | --- |
| `group` | A group's number, for example `2` | The **Global Social Icons** |
| `display` | `icon`, `label` or `both` | `icon` |
| `gap` | The gap between icons: a number in pixels, or a value with a unit such as `1.5em` | The theme's gap |
| `icon_size` | A number in pixels, or a value with a unit | The theme's size |
| `shape` | `circle` or `square` | No shape |
| `shape_radius` | A square's corner radius | Square corners |
| `shape_padding` | The space around the icon in its shape | `0.55em`, which grows with the icon |
| `shape_fill` | `solid` or `outline` | `solid` |
| `new_tab` | `yes` or `no` | `yes` |
| `no_follow` | `yes` or `no` | `no` |

Six color attributes take `brand`, each network's own color, or any CSS color:

| Attribute | Colors |
| --- | --- |
| `color`, `color_hover` | The icons |
| `label_color`, `label_color_hover` | The labels. Empty, they take the icons' color |
| `shape_color`, `shape_color_hover` | The shapes. Empty, a solid shape takes the page background and an outline the icon's color |

```
[kalium_social_icons group="2" shape="circle" shape_color="brand" color="#ffffff"]
```

Each group shows its number, and a shortcode example, below its icons in the Customizer. A deleted group's number shows the **Global Social Icons**, and a group with no icons shows nothing. `shape_color`, `shape_fill` and `shape_padding` need a `shape`.

Older attributes are still read, and a new attribute wins over its old one:

| Older attribute | Read as |
| --- | --- |
| `icon` and `label`, `yes` or `no` | `display`. With both `no`, nothing shows |
| `spacing` and `size` | `gap` and `icon_size` |
| `radius` | `rounded` is `shape="circle"`, `square` is `shape="square"`, and a value such as `8px` a square with that `shape_radius` |
| `outline="yes"` | `shape_fill="outline"` |
| `label_hover` | `label_color_hover` |
| `background` and `background_hover` | `shape_color` and `shape_color_hover` |

### `[lab_social_networks]`

The original social shortcode, kept so older pages keep working. It shows the **Global Social Icons** as labels. Use `[kalium_social_icons]` for anything new.

| Attribute | What it does |
| --- | --- |
| `rounded` | Icons in a circle, without labels |
| `colored` | Each network's own color. `colored="hover"` uses it on hover only |
| `colored-bg` | Icons on a square in each network's color, without labels. `colored-bg="hover"` colors the square on hover only |

```
[lab_social_networks rounded colored-bg="hover"]
```

### `[kalium_section]`

Places a template part of type **Section** where you put the tag. This tag and `[kalium_snippet]` work only while **Template Parts Extension** is on, in **Kalium** -> **Settings** -> **Template Parts**, and print nothing while it is off. The Template Parts list shows each one's tag in its **Shortcode** column.

| Attribute | Values | Default |
| --- | --- | --- |
| `id` | The template part's ID | `0` |
| `check_conditions` | `yes` or `no` | `no` |

```
[kalium_section id="482"]
```

Display Conditions are skipped unless you set `check_conditions="yes"`. An ID that belongs to another type of template part shows nothing. See [Inserting a Section](../template-parts/creating-template-parts/creating-a-section/inserting-a-section.md).

### `[kalium_snippet]`

Runs a template part of type **Snippet** in place of the tag.

| Attribute | Values | Default |
| --- | --- | --- |
| `id` | The snippet's ID | `0` |
| `check_conditions` | `yes` or `no` | `no` |
| Any other attribute | Any text | None |

```
[kalium_snippet id="512" title="Hello" count="3"]
```

Any other attribute is passed to the snippet's code, so one snippet can print different output in different places. A disabled snippet shows nothing. See [Code Snippets](../template-parts/creating-template-parts/code-snippets/README.md).

### `[kalium_ajax_like_button]`

| Attribute | Default |
| --- | --- |
| `id` | The current post |

It shows only for a post whose post type has likes, and nothing for any other:

* A custom post type with **Post Likes** on. See [Post Likes](../post-types/post-features/post-likes.md).
* A portfolio post type with **Like Feature** on, in **Appearance** -> **Customize** -> **Portfolio** -> **Portfolio Page**.

### `[kalium_portfolio_share_buttons]`

| Attribute | Default |
| --- | --- |
| `id` | The current post |

The networks come from **Share Networks**, and the look (**Labels** or **Icons**) from **Layout**, both in **Appearance** -> **Customize** -> **Portfolio** -> **Project Page** -> **Social Sharing**. For a post that isn't a portfolio item, the first portfolio post type's settings apply.

The tag prints nothing while the portfolio is off. Turn on **Portfolio Extension** in **Kalium** -> **Settings** -> **Portfolio**.

### `[date]`

| Attribute | Default |
| --- | --- |
| `format` | Your **Date Format** from **Settings** -> **General** |

`[date format="Y"]` prints the year alone. Kalium registers the tag only if no plugin has registered it first, so if the output looks unfamiliar, another plugin owns it.

### Video and audio

Kalium adds attributes to WordPress's own `[video]` and `[audio]` shortcodes.

| Attribute | Values | Applies to |
| --- | --- | --- |
| `playsinline` | `yes` or `no`: plays inline on an iPhone, without going full screen | video |
| `object_fit` | `contain` or `cover`: how the video fills its box | video |
| `controls` | `yes` or `no` | both |
| `poster` | An attachment ID as well as a URL. On `[audio]`, adds an image. Without one, the audio player is a narrow bar | both |

```
[video src="film.mp4" autoplay="on" object_fit="cover" playsinline="yes"]
```

An attribute on the shortcode wins over the site-wide setting in **Appearance** -> **Customize** -> **General** -> **Media**. Browsers block autoplay with sound, so Kalium mutes an autoplaying `[video]` unless the shortcode sets `muted` itself. `[audio]` is never muted. See [Video and Audio](video-and-audio.md).
