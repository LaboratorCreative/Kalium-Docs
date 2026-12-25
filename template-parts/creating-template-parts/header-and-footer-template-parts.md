---
description: >-
  Build a header or footer in the block editor, Elementor or WPBakery and use
  it on the pages you choose, in place of the one from the Customizer.
---

# Header and Footer Template Parts

A **Header** or **Footer** template part is one you build like a page, in the block editor, Elementor or WPBakery. On the pages its conditions match, it replaces the Customizer's header or footer: the global one and every custom one you added.

### Template part or custom header?

Most sites want a [custom header](../../general/header/custom-headers.md) or a [custom footer](../../general/footer/custom-footers.md). Both are built in the Customizer with Kalium's own elements and can show on chosen pages too.

Use a template part when the header or footer has to be built in a page builder. For a header, that choice has a cost:

* Kalium prints no mobile menu and no menu panels beside a Header template part, so the header's layout on phones is yours to build.
* The Customizer's logo, **Sticky Header** and **Transparent Header** settings don't apply. The part has its own **Sticky Header** and **Over the Content** switches.

A Footer template part gives up less: the Customizer's footer layout and its styling.

### Build one

{% stepper %}
{% step %}
#### Create it

1. Go to **Kalium** -> **Template Parts**.
2. Click the **Headers** or **Footers** tab.
3. Click **Add New**. The tab's type is already selected in the dialog.
4. Click **Create Header** or **Create Footer**.
{% endstep %}

{% step %}
#### Name and build it

1. Enter a title that says where it's used, for example *Pricing Page Header*.
2. Build it in the editor: a logo image, a menu, a button, columns of links, a copyright line.

<figure><img src="../../.gitbook/assets/header-1.jpg" alt=""><figcaption></figcaption></figure>

For a year that stays current in a copyright line, type `[date format="Y"]`.
{% endstep %}

{% step %}
#### Choose its pages

1. Click the Kalium icon at the top right of the editor to open the settings sidebar.
2. Under **Display Conditions**, click **Add Condition** and set where it shows.
{% endstep %}

{% step %}
#### Publish

Click **Publish** and visit a page your conditions match.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Screenshot needed: the front end of a page that a Header template part matches, scrolled to the top. Show: the built header above the page content, full browser width. Crop out the admin bar. Caption: "A Header template part on the page it matches".
{% endhint %}

### Conditions to start from

| Where | Condition |
| --- | --- |
| One page | **Singular Content** -> **Is** -> **Single Page**, then pick the page |
| The front page | **General Page** -> **Is** -> **Front Page** |
| Every blog post | **Singular Content** -> **Is** -> **Single Post** |
| Every product | **WooCommerce** -> **Is** -> **Product Page** |
| Everywhere but the front page | **General Page** -> **Is** -> **Entire Site**, **AND** **General Page** -> **Is Not** -> **Front Page** |

<figure><img src="../../.gitbook/assets/header-2.jpg" alt=""><figcaption></figcaption></figure>

With no condition, the part shows nowhere. When two headers (or two footers) match the same page, Kalium shows one of them and there's no setting for which, so give each its own pages. Custom headers and footers differ here: their list has an order you can drag. [Display Conditions](../../builder/display-conditions.md) lists every rule.

### Header Settings

<figure><img src="../../.gitbook/assets/header-3.jpg" alt=""><figcaption></figcaption></figure>

| Setting | What it does | Default |
| --- | --- | --- |
| **Sticky Header** | The header stays at the top of the screen while visitors scroll | Off |
| **Sticky Effect** | How the header comes in as it sticks: **None**, **Fade**, **Slide**, **Slide and Fade**, **Slide and Fade Up** | **None** |
| **Auto Hide** | The header shows only when the visitor scrolls back up | Off |
| **Progress with Scroll** | The animation follows the scroll, so the header comes in gradually | On |
| **Animation Duration** | Seconds the animation takes. Shown once you pick a **Sticky Effect** or turn **Progress with Scroll** off | `0.3` |
| **Over the Content** | The header sits on top of the page's content, for a page that opens with a full-width image | Off |
| **Content Spacing** | Room left at the top of the content so the header doesn't cover it, per device, in **PX**, **REM**, **EM**, **VW** or **VH**. Shown while **Over the Content** is on | Empty |

The four sticky settings show while **Sticky Header** is on.

{% hint style="warning" %}
Screenshot needed: a Header template part in the editor, Header Settings panel open, Sticky Header on and Sticky Effect set to Slide. Show: the panel from Sticky Header down to Animation Duration. Crop out the editor canvas. Caption: "Header Settings with Sticky Header on".
{% endhint %}

### Footer Settings

<figure><img src="../../.gitbook/assets/footer-3.jpg" alt=""><figcaption></figcaption></figure>

| Setting | What it does | Default |
| --- | --- | --- |
| **Fixed Footer** | The footer stays in place and the page slides up off it as visitors scroll. It's fixed on every device | Off |
| **Effect** | How the footer is revealed: **None**, **Fade**, **Slide**. Shown while **Fixed Footer** is on | **None** |

**Header Settings** and **Footer Settings** act on the part's wrapper, so both panels show only while **Wrap with Container** is on in **Container Settings**. It's on for a new part, and the wrapper's **Tag Name** starts as `header` or `footer`. [Creating a Section](creating-a-section/README.md) covers the other container settings.

### Keep it off one page

A page's own [**Header**](../../general/header/in-page-options.md) and [**Footer**](../../general/footer/README.md) settings, in the Kalium sidebar, act on the Customizer's header and footer only. A template part that matches the page still shows when the page is set to **Hide**. To keep it off, change the part's conditions so they no longer match that page.

A [Page template part](replace-a-page.md) with **Show Header** or **Show Footer** off hides it too.

To stop a header or footer without deleting it, click **Disable** under its name in the Template Parts list. The Customizer's header or footer comes back on those pages.
