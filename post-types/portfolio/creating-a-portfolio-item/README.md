---
description: Creating a project and choosing one of the seven layouts.
---

# Creating a Portfolio Item

A portfolio item is one project: its content, its images and the layout its page uses. This page covers adding an item and the settings every item has, whichever layout you choose.

{% hint style="info" %}
The portfolio has to be on, and the **ACF Pro** plugin active. See [Portfolio](../README.md).
{% endhint %}

***

### Add an item

1. Go to **Portfolio** -> **Add New Item**.
2. Enter the title.
3. Add the project's content in the editor.
4. In **Parameters and Options**, on the **Project Layout** tab, choose an **Item Type**.
5. Set a featured image. It's the image your project shows in portfolio listings.
6. Optional: choose **Portfolio Categories** and **Portfolio Tags**. Visitors filter projects by them.
7. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: the block editor on a new portfolio item, with Parameters and Options open on Project Layout (the Item Type choices) and the Kalium sidebar button in the toolbar.
{% endhint %}

New items start on the item type set in **Preselected Item Type**, under **Kalium** -> **Settings** -> **Portfolio**.

When you pick another item type, the tabs of **Parameters and Options** change to that type's settings, without saving first. If they don't change, save the item and reload the page. Switching type on a saved item can overwrite some of its current settings, and the field warns you about it.

***

### Where an item's settings are

**Parameters and Options**, below the editor, holds the project's own settings. Its tabs depend on the item type:

| Tab | Item types |
| --- | --- |
| **Project Layout** | All |
| The type's own tab, for example **Side Portfolio** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen, Lightbox |
| **General Details** | All |
| **Project Link** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen |
| **Checklists** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen |
| **Project Gallery** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen |
| **Featured Video** | All |
| **Other Settings** | All |

The **Kalium** sidebar, opened from the editor's toolbar, holds the settings items share with posts and pages: **Layout**, **Header**, **Footer** and **Custom CSS**. See [Kalium Sidebar](../../../other/kalium-sidebar.md).

The rest of this page covers the tabs every item type shares. Each item type's own tab is on its page, listed at the end.

***

### General Details

#### Item Details

{% hint style="warning" %}
Screenshot needed: Parameters and Options -> General Details -> Item Details, with the current tab list.
{% endhint %}

* **Sub Title:** A one-line description of the project. Optional. Listings can show it under the title (see [Subtitle](../portfolio-page.md#subtitle)).

#### Prev-Next Navigation

Replaces the previous and next links on this project, so you can set your own order.

{% hint style="warning" %}
Screenshot needed: Parameters and Options -> General Details -> Prev-Next Navigation with Custom Prev-Next Links on.
{% endhint %}

* **Custom Prev-Next Links:** Turns on this project's own links.
* **Previous Item:** The project the previous link goes to. Type to search your projects.
* **Next item:** The project the next link goes to.
* **Custom Archive URL:** Replaces the **Back to Archive** link set in [Project Page](../project-page.md#navigation). It only applies while **Custom Prev-Next Links** is on.

***

### Project Link

A link shown with the project's content, such as a link to the live website. You can also send visitors to that link instead of the project's page.

{% hint style="warning" %}
Screenshot needed: Parameters and Options -> Project Link.
{% endhint %}

* **Launch Link Title:** The link text. It starts as "Launch website".
* **Link URL:** Where the link goes. Leave it empty to hide the link.
* **Link Target:** Opens the link in a new tab. On by default.
* **Item Linking:** **Continue on Single Page** opens the project's page as usual. **Redirect to Link URL (Project URL)** sends visitors to the Link URL instead.

To make a project unclickable in listings, enter `#` in **Link URL** and choose **Redirect to Link URL (Project URL)**.

***

### Checklists

Lists of work or services that belong to the project, such as "Branding" or "Web design". Each item type places them in its own way. Optional.

{% hint style="warning" %}
Screenshot needed: Parameters and Options -> Checklists with one checklist added.
{% endhint %}

1. Click **New Checklist**.
2. Enter a **Checklist Title**.
3. In **Checklist**, enter one entry per line.
4. Choose a **Column Width**: **Full width** or **50% Column**.

Each checklist has its own Column Width. To delete one, hover over it and click the minus sign on the right.

***

### Featured Video

A video that replaces the featured image in portfolio listings. It shows in listings only, not on the project's page.

{% hint style="warning" %}
Screenshot needed: Parameters and Options -> Featured Video with a video added.
{% endhint %}

* **Featured Video:** Click **Add Video**, then choose a **Video Source** (MP4, OGG or WEBM).
* **Autoplay:** Plays the video when it scrolls into view, muted. On by default.
* **Mute:** Turns off the sound. Shown when Autoplay is off, since an autoplaying video is always muted.
* **Controls:** Shows the play button, volume and progress bar. With controls on, the hover layer doesn't show.
* **Loop:** Plays the video again when it ends.

***

### Other Settings

Hover settings for this project's card in portfolio listings.

{% hint style="warning" %}
Screenshot needed: Parameters and Options -> Other Settings.
{% endhint %}

* **Custom Hover Background Color**: The color of the hover layer on this project.
* **Custom Hover Text Color**: The color of the title and subtitle on that layer.
* **Hover Effect Style**: **Use from Theme Options**, **No hover effect**, **Full background hover** or **Distanced background hover**.
* **Hover Layer State**: **Show on Hover**, **Always Show** or **Hide on Hover**. Shown unless Hover Effect Style is **No hover effect**.

***

### Item types

Each item type is a layout for the project's page. Its own settings are on its page:

<table data-column-title-hidden data-view="cards"><thead><tr><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><strong>Side Portfolio</strong></td><td><a href="side-portfolio.md">side-portfolio.md</a></td></tr><tr><td><strong>Columned</strong></td><td><a href="columned.md">columned.md</a></td></tr><tr><td><strong>Carousel</strong></td><td><a href="carousel.md">carousel.md</a></td></tr><tr><td><strong>Zig Zag</strong></td><td><a href="zig-zag.md">zig-zag.md</a></td></tr><tr><td><strong>Fullscreen</strong></td><td><a href="fullscreen.md">fullscreen.md</a></td></tr><tr><td><strong>Lightbox</strong></td><td><a href="lightbox.md">lightbox.md</a></td></tr><tr><td><strong>Design Your Own</strong></td><td><a href="design-your-own.md">design-your-own.md</a></td></tr></tbody></table>
