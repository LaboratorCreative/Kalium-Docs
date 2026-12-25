---
description: Set the links between projects, the share links, the lightbox and the gallery captions for every project.
---

# Project Page

**Project Page** in the Customizer holds what all your projects share, whichever item type each one uses: the links to the previous and next project, the share links, the lightbox and the gallery captions. A project's own layout and media are set on the project (see [Creating a Portfolio Item](creating-a-portfolio-item/README.md)).

Go to **Appearance** -> **Customize** -> **Portfolio** -> **Project Page**.

<figure><img src="../../.gitbook/assets/Project Page Options.jpg" alt="" width="332"><figcaption><p>Project page options</p></figcaption></figure>

A post type you added under [Portfolio Post Types](portfolio-post-types.md) has its own **Project Page**, in a Customizer section named after it.

### Navigation

Turn on **Navigation** to show links to the previous and next project. It's off by default. The arrow beside the toggle opens its settings, on a **General** and a **Style** tab.

<figure><img src="../../.gitbook/assets/project-page-navigation-general.png" alt="Project Page -> Navigation on the General tab, showing the three Layout choices and the Options group"><figcaption><p>Project Page -> Navigation</p></figcaption></figure>

#### Layout

The three choices show as pictures, in this order:

* **Type 1:** The links sit at the end of the project, with a **Back to Archive** link between them.
* **Type 2:** The links stay fixed at the left and right edges of the window, halfway down. This layout has no **Back to Archive** link.
* **Type 3:** Compact arrows stay fixed at the bottom of the window. **Alignment** places them **Left**, **Center** or **Right**.

<figure><img src="../../.gitbook/assets/project-page-navigation-type-1.png" alt="A project page with navigation Type 1: previous and next links at the end of the project with Back to Archive between them" width="375"><figcaption><p>Type 1</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/project-page-navigation-type-2.png" alt="A project page with navigation Type 2: previous and next links fixed at the left and right edges of the window" width="375"><figcaption><p>Type 2</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/project-page-navigation-type-3.png" alt="A project page with navigation Type 3: compact arrows fixed at the bottom of the window" width="375"><figcaption><p>Type 3</p></figcaption></figure>

A [Fullscreen](creating-a-portfolio-item/item-types.md#fullscreen) project uses Type 2 or Type 3 only. With Type 1 chosen here it shows Type 3, and its Type 3 always sits at the bottom right, whatever **Alignment** says.

#### Options

* **Loop:** After the first or last project, the links continue from the other end. On by default.
* **Reverse Order:** Swaps the places of the previous and next links.
* **Same Taxonomy Navigation:** Links only to projects in the same category or tag. Choose which in **Navigation Taxonomy**.
* **Title:** Shows a title on the links. Types 1 and 2.
* **Arrows:** Shows the arrows. Type 1.
* **Image:** Shows the featured image of the linked project. Types 1 and 2.
* **Subtitle:** Shows a second line of text with the title. Off by default. Types 1 and 2.
* **Back to Archive:** Shows the link back to the project list. On by default. Types 1 and 3.

Each option you turn on adds its own group of settings below:

* **Arrows:** **Arrow Type**, **Type 1** or **Type 2**.
* **Image:** **Alignment** (**Outside** or **Inside**), **Image Size** and **Aspect Ratio**.
* **Title:** **Content to Show**, **Post Title** or **Custom Titles**. Custom titles start as "Previous project" and "Next project", in **Previous Title** and **Next Title**.
* **Subtitle:** **Content to Show**, **Taxonomy** (with a **Taxonomy** to show) or **Custom Labels** (with **Previous Label** and **Next Label**), plus **Position** (**Above** or **Below**) and **Show on Hover**.
* **Back to Archive:** **Archive URL**, which starts as the project list's address. Turn on **Taxonomy as Archive Link** to link to the project's category instead, and choose the **Taxonomy**.

**Navigation Visible On**, **Label Visible On** and **Image Visible On** choose the devices each part shows on.

#### Style tab

* **Colors:** **Title & Arrows**, **Back to Archive** and **Subtitle**, each with a normal and a hover color. Type 3 has its own **Background**, **Separator** and **Arrows** colors instead.
* **Typography:** **Title**, **Subtitle** and **Arrows**, per device. **Arrows** sets the arrow size only.
* **Container:** **Background**, **Border**, **Border Radius**, **Min. Height** and **Box Shadow**, for Type 2.
* **Image:** **Width** and **Border Radius** of the linked project's image, while **Image** is on.

#### Navigation on one project

A project can link to projects of your choice instead. In the project's **Parameters and Options**, open **General Details** -> **Prev-Next Navigation**.

<figure><img src="../../.gitbook/assets/project-page-prev-next.png" alt="Parameters and Options -> General Details on the Prev-Next Navigation tab, with Custom Prev-Next Links on and the previous and next items chosen"><figcaption><p>Parameters and Options -> General Details -> Prev-Next Navigation</p></figcaption></figure>

See [Prev-Next Navigation](creating-a-portfolio-item/README.md#prev-next-navigation) for its fields.

### Social Sharing

Share links on the project, so visitors can post it to a social network. On by default. The like button sits beside them while **Like Feature** is on in [Portfolio Page](portfolio-page.md).

<figure><img src="../../.gitbook/assets/project-page-social-sharing.png" alt="Project Page -> Social Sharing, showing Layout with Labels and Icons, and the Share Networks list"><figcaption><p>Project Page -> Social Sharing</p></figcaption></figure>

The arrow beside the toggle opens two settings:

* **Layout:** **Labels** shows the network names. **Icons** shows icons only, and is the default.
* **Share Networks:** The networks to show. Click **Add Element** to add one, and remove one with **Remove** in its settings. The choices are:
  * Facebook
  * Twitter X
  * Bluesky
  * Threads
  * LinkedIn
  * Tumblr
  * Pinterest
  * Email
  * VKontakte
  * WhatsApp
  * Telegram
  * Print

{% hint style="warning" %}
Screenshot needed: open a project on the site with Social Sharing and Like Feature on, once with Layout set to Labels and once with Icons. Show: the like button and the share links only, the two versions one above the other. Caption: "Like and share with Labels (top) and Icons (bottom)".
{% endhint %}

On Columned and Zig Zag projects, **Share and Like Position** moves this row before or after the gallery (see [Item Types](creating-a-portfolio-item/item-types.md)).

### Lightbox

Opens gallery images in a lightbox when a visitor clicks them. On by default. The viewer's own controls are in [Lightbox](../../other/lightbox.md).

This toggle is for the images in a project's gallery. Projects of the [Lightbox](creating-a-portfolio-item/item-types.md#lightbox) item type are set up under [Lightbox Type](portfolio-page.md#lightbox-type) in Portfolio Page.

### Gallery

Settings for the images of every [Project Gallery](creating-a-portfolio-item/project-gallery.md).

* **Image Captions:** Shows image captions. On by default.
* **Caption Position:** **Hover** shows a caption when the visitor hovers over the image. **Below** shows it under the image. Shown while captions are on.
* **Image Size:** The size gallery images load at, **Large** by default, or a custom size set in **Custom Size**.

{% hint style="warning" %}
Screenshot needed: open a project with a captioned gallery image on the site, once with Caption Position set to Hover (hovering the image) and once with Below. Show: one gallery image with its caption in each state, side by side. Caption: "Caption Position: Hover (left) and Below (right)".
{% endhint %}

A project can replace the caption position with its own **Image Captions Position**, and a gallery item the size with its own **Image Size**. Both are in the project's **Project Gallery** tab.

### Fonts

**Project Page** has no font settings. A project's title and text use the site's headings and base font, set in [Typography](../../styling/typography.md).
