---
description: >-
  Give your site dark colors that visitors switch to with a button: turn it on,
  add the switch, pick the dark colors and a dark logo, and see what stays the
  same.
---

# Dark Mode

Visitors switch your site between its light colors and dark ones with a button, a moon that turns into a sun. The colors change, and the logo if you give it a version for dark mode. The layout and the images stay as they are.

<figure><img src="../.gitbook/assets/dark-mode-switch.png" alt="A site's header in light mode, with a moon icon beside the search and the cart, marked Dark Mode"><figcaption><p>The switch in the header</p></figcaption></figure>

### Turn it on

1. Go to **Appearance** -> **Customize** -> **Styling**.
2. Turn on **Dark Mode**.
3. [Add the switch](#add-the-switch) to your header.
4. Click **Publish**.

Kalium suggests a dark value for each of your colors, so the site works in dark right away. To see it, click the switch in the preview. There it changes the preview only.

Click the arrow beside **Dark Mode** for its two settings:

* **Default Mode**: what visitors see until they use the switch. **Light** (the default), **Dark** or **Visitor's Device**, the light or dark setting of their phone or computer.
* **Edit Colors**: opens **Style Tokens** -> **Colors**, where the dark colors are.

<figure><img src="../.gitbook/assets/dark-mode-section.png" alt="The Dark Mode section with Default Mode set to Light and the Edit Colors link below it"><figcaption><p>Styling -> Dark Mode</p></figcaption></figure>

A visitor's choice is kept in their browser, for the next page and the next visit. Every visitor gets the same page from the server, so a page cache works as before.

When you turn **Dark Mode** off, Kalium keeps the dark colors you picked for the next time.

### Add the switch

The switch is a builder element, also called **Dark Mode**. Without it, visitors can't change the mode.

1. Go to **Appearance** -> **Customize** -> **Header**.
2. Click **Global Header**, or the custom header you want to edit.
3. In the dock, click the **+** at the top of a column.
4. Click **Dark Mode**, in the **Site** group.
5. Click **Publish**.

The mobile menu, the menu panels, mega menus and footers offer the element too. Add it in as many places as you like: a click on one switch changes them all.

Its **Style** tab has these options:

* **Icon Size**: the size of the header's other icons until you set it.
* **Icon Color**: **Normal** and **Hover**. In a header, the row's **Menu Links** color it until you set your own.
* **Sticky Header** and **Transparent Header**: an **Icon Color** for each state. The transparent one starts white.

### Pick the dark colors

While **Dark Mode** is on, each color in **Style Tokens** -> **Colors** has a light and a dark value. Its circle is split to show both: light at the top left, dark at the bottom right. Color pickers show your tokens the same way.

1. Go to **Appearance** -> **Customize** -> **Styling** -> **Style Tokens** -> **Colors**.
2. Click a color's circle.
3. Click **Dark**. The preview turns dark until you close the editor.
4. Pick the color.
5. Click **Publish**.

<figure><img src="../.gitbook/assets/dark-mode-color-editor.png" alt="The Colors list with split circles, Color 8's circle marked 2, and its editor open with Light and Dark above the picker, Dark marked 3, and Same in Both Modes below it"><figcaption><p>Style Tokens -> Colors, with Dark Mode on</p></figcaption></figure>

**Reset**, the arrow beside **Color**, brings back the value Kalium suggests. It suggests one for every color you change or add as well. A site whose colors are dark already keeps them in both modes until you pick others.

**Same in Both Modes** gives a color one value for both, and its circle is whole again.

A palette you save keeps the dark values you picked. The palettes under **Kalium** come with the suggested ones.

### Use another logo in dark mode

A black logo gets lost on a header that turns dark. Give it a light version, which shows in dark mode.

1. Go to **Appearance** -> **Customize** -> **General** -> **Brand**.
2. Under **Dark Mode Logo**, click **Select Logo** and pick the image.
3. Click **Publish**.

**Dark Mode Logo** shows once **Dark Mode** is on and a **Site Logo** is picked. **Logo Width** counts for both images, so use two files of the same shape.

These logos take a dark version in the same way, right under them:

* A **Logo** element's own image, and the logos of its **Sticky Header** and **Transparent Header** sections. See [Elements](../general/header/header-layout/elements.md).
* A page's own **Custom Logo** and **Sticky Logo**. See [Header Settings for One Page](../general/header/in-page-options.md).

A logo without a dark version is the same in both modes. A page's own logo never takes the site's dark one.

### Keep a footer dark in both modes

1. In **Style Tokens** -> **Colors**, click **Add Color** twice, for the footer's background and for its text. Name them on their **Settings** tab, for example Footer and Footer Text.
2. Turn on **Same in Both Modes** for both.
3. Go to **Appearance** -> **Customize** -> **Footer**, open the footer and click its **Style** tab.
4. Pick the Footer color for **Background**, and Footer Text for **Text**, **Headings** and **Links**.
5. Click **Publish**.

A header, a row or a button stays the same in both modes in the same way.

### What changes and what stays

Everything that follows a color token changes. What you picked by hand stays.

| On your site | In dark mode |
| --- | --- |
| A setting on a color token, and a gradient or shadow that uses one | Changes |
| A **Background** picked by hand: a color, a gradient or an image | Stays, and so does the text on it, so that part looks the same in both modes. A **Site Background** picked by hand keeps the whole page light |
| Text, an icon or a border with a color picked by hand | Stays, and can be hard to read on a page that turned dark. Pick a token for it |
| The **Background** of buttons in **Styling** -> **Buttons**, picked by hand | Stays. Outline and link buttons use it as their text color, so a dark one is hard to read there. Pick a token for it |
| The logo | Changes to its **Dark Mode Logo**. Without one, it stays |
| Images, and what lies on an image: captions, badges, slider arrows, the header of a fullscreen portfolio item | Stay |
| A transparent header | White links stay white. Dark links on a color token turn light, since the page under them can be dark. Over a bright photo, pick their color by hand |
| Social icons in their brand's color | Stay, except a brand color too dark for a dark page, which gets lighter |
| Elementor | **Global Colors** change, custom colors stay |
| WPBakery | Its own named colors, such as black, stay |
| Printed pages and the block editor | Always light |

A black icon you uploaded as an image gets lost on a box that turns dark. Give the box a **Background** picked by hand, such as white, and all of it keeps its light look. A header with such a background does too, and shows its light logo.

Dark Mode works in Chrome and Edge from version 123, Firefox from 120 and Safari from 17.5, all out by May 2024. An older browser shows the light site, without the switch.

### For developers

The mode is the `data-color-mode` attribute of the `html` tag, `light` or `dark`. CSS that uses a color token's variable, such as `var(--k-color-7)`, follows it. For a rule of one mode only, start the selector with the attribute:

```css
[data-color-mode="dark"] .my-box {
	outline: 1px solid #445566;
}
```

When your CSS sets a fixed background, or colors something that lies on a photo, add `color-scheme: light`. Every token there then keeps its light value, and the text stays readable:

```css
.my-box {
	background: #fff7e0;
	color: var(--k-color-3);
	color-scheme: light;
}
```

In HTML of your own, `data-color-mode="light"` on an element does the same for everything in it.

`kalium_logo()` takes the dark version of its `image` as `dark_image`, both the ID of an image in the media library.

`kalium_dark_mode_switch()` prints the switch in a template. Any other element with the class `dark-mode-switch` changes the mode too when it's clicked. The visitor's choice is in the browser's local storage, not in a cookie, under `kalium-color-mode`.

[Token Reference](style-tokens/token-reference.md) shows how to register a color with a dark value in PHP.

To check everything you set in **Styling** on one page, open the [Style Guide](style-guide.md). It opens in the mode you last chose with the switch.
