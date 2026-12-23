---
description: >-
  Where the footer is set in the Customizer: the Global Footer and footers of
  your own, Fixed Footer, the footer templates and hiding the footer on one
  page.
---

# Footer

The footer is built in the Customizer, with the same builder as the header and the page layouts. This page covers the **Footer** list, what a footer's settings hold, the ready-made footer templates, **Fixed Footer**, and hiding the footer on one page.

***

### The Footer list

Go to **Appearance** -> **Customize** -> **Footer**. The section lists:

* **Global Footer**, always first. It shows on every page that no other footer takes.
* Each footer you add, with its own on/off switch. A footer you add shows where its Display Conditions match.
* **Add Footer**, the button that adds one.

Click a footer's name to open its settings.

<figure><img src="../../.gitbook/assets/footer-list.png" alt="The Footer section of the Customizer, listing Global Footer and a custom footer named Shop Footer, each with its switch, and the Add Footer button"><figcaption><p>Appearance -> Customize -> Footer</p></figcaption></figure>

The **Global Footer** has a switch too. Turn it off and pages that no other footer matches have no footer at all.

Adding footers, choosing where each shows and which one wins are covered here:

{% content-ref url="custom-footers.md" %}
[custom-footers.md](custom-footers.md)
{% endcontent-ref %}

{% hint style="info" %}
To open the footer a page shows, point at the footer in the Customizer's preview and click the edit button that appears over it.
{% endhint %}

***

### What a footer's settings hold

Each footer's settings have two tabs.

| Tab | Setting | What it does |
| --- | --- | --- |
| **General** | **Footer Layout** | The footer's rows, columns and elements, built in the builder under the preview |
| **General** | **Fixed Footer** | The page scrolls away to reveal the footer behind it, with **Effect** and **Enable On** (see [Fixed Footer](#fixed-footer)) |
| **General** | **Display Conditions** | Where the footer shows. Footers you add only, since the Global Footer shows wherever no other footer does |
| **Style** | **Background**, **Text**, **Headings**, **Links** | The colors and background of the whole footer. See [Styling](styling.md) |

<figure><img src="../../.gitbook/assets/footer-global-footer-general.png" alt="The Global Footer open in the Customizer: the General tab with Footer Layout set to Builder, Hide Builder and the Fixed Footer switch, and under the preview the docked builder with the Standard template's row and the Add Row or Group button"><figcaption><p>Global Footer, General tab</p></figcaption></figure>

***

### Footer Layout

A footer is a list of rows and groups. **Add Row or Group**, at the end of the layout, adds either, and you can drag one to another place or remove it. Each row holds up to 6 columns, and every other element goes in a column or a group. A row you leave empty prints nothing, and a footer with nothing in it takes no space on the page.

A footer saved by an earlier build of Kalium 5, for example with a starter site imported then, opens with the three rows it had, each a plain **Row**. One left empty prints nothing, and you can remove it.

The builder opens in a dock under the preview whenever you open a footer. Building the footer, the elements you can use and the widget areas are covered here:

{% content-ref url="adding-editing-content.md" %}
[adding-editing-content.md](adding-editing-content.md)
{% endcontent-ref %}

***

### Footer templates

Every footer can start from one of seven templates. A new site's footer uses **Standard**. Each template holds only the rows it fills.

| Template | What it holds |
| --- | --- |
| **Standard** | One row: the copyright line on one side and Social Icons on the other |
| **Columns** | Four columns: the logo with a short text, then three titled columns with a menu, contact details and Social Icons. The copyright line in a second row |
| **Centered** | The logo, a menu and Social Icons in one column. The copyright line in a second row |
| **Minimal** | One row: the logo, a menu and Social Icons in three columns |
| **Call to Action** | A heading and a **Get in Touch** button. The copyright line and Social Icons in a second row |
| **Widgets** | **Footer Widget Area 1**, its widgets 4 per row on desktops, 2 on tablets and 1 on phones. The copyright line and Social Icons in a second row |
| **Brand** | The logo, a short text and Social Icons, then three titled columns, each with a menu. The copyright line in a second row |

**Widgets** is the only template that holds a widget area. The others are built from elements, so you edit their text in the builder, not in **Appearance** -> **Widgets**.

To apply a template:

1. Go to **Appearance** -> **Customize** -> **Footer**.
2. Open the footer, for example **Global Footer**.
3. In the **Footer Layout** card, click **All Templates**. The first four are in the card itself.
4. Click a template.
5. Confirm *Replace current builder content?*.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/footer-templates.png" alt="The dock's Templates tab for the Global Footer, showing the seven footer templates"><figcaption><p>Footer templates</p></figcaption></figure>

A template replaces every row, column and element of the footer. The footer's **Fixed Footer** and **Style** settings stay as they are. See [Templates](../../builder/README.md#templates) for how templates work in every builder.

***

### Fixed Footer

A fixed footer sits behind the page. As a visitor reaches the end of the page, the content scrolls away and uncovers the footer.

1. Go to **Appearance** -> **Customize** -> **Footer**.
2. Open the footer, for example **Global Footer**.
3. Turn on **Fixed Footer**.
4. Choose an **Effect**: **None**, **Fade** or **Slide**.
5. In **Enable On**, choose the devices: **Desktop**, **Tablet** and **Mobile**.
6. Click **Publish**.

<figure><img src="../../.gitbook/assets/footer-fixed-footer.png" alt="A footer's General tab with Fixed Footer turned on, showing Effect set to None and Enable On with desktop and tablet selected"><figcaption><p>Fixed Footer</p></figcaption></figure>

Things to know:

* **Each footer has its own Fixed Footer.** A footer you add can be fixed while the Global Footer isn't.
* **Enable On** starts on **Desktop** and **Tablet**, so phones get an ordinary footer until you choose **Mobile**. On a device left out, the footer stays in the page's flow.
* **A footer taller than the window** can still be scrolled to its last line.
* **Fade** and **Slide** follow the visitor's reduced motion setting.
* **The preview reloads** when you change any of these three settings.

A Footer template part has its own **Fixed Footer** setting. See [Replace the Footer](../../template-parts/creating-template-parts/replace-the-footer.md).

***

### Hide the footer on one page

A page, post or portfolio item can hide the footer, or show it where the Global Footer is switched off.

1. Edit the page in the block editor.
2. Click the **Kalium** icon in the editor's top bar to open the Kalium sidebar.
3. Open the **Footer** panel.
4. In **Footer**, choose **Inherit**, **Show** or **Hide**.
5. Click **Save**.

* **Inherit**, the default: the page shows the footer the Customizer picks for it.
* **Hide**: the page has no Customizer footer. A Footer template part that matches the page still shows.
* **Show**: the Global Footer shows on the page even while its switch is off. A footer you added whose conditions match the page still takes its place.

{% content-ref url="../../other/kalium-sidebar.md" %}
[kalium-sidebar.md](../../other/kalium-sidebar.md)
{% endcontent-ref %}

***

### In this section

{% content-ref url="custom-footers.md" %}
[custom-footers.md](custom-footers.md)
{% endcontent-ref %}

{% content-ref url="adding-editing-content.md" %}
[adding-editing-content.md](adding-editing-content.md)
{% endcontent-ref %}

{% content-ref url="styling.md" %}
[styling.md](styling.md)
{% endcontent-ref %}
