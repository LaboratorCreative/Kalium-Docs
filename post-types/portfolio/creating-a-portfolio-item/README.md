---
description: Add a project, pick its layout, and fill in the settings every project has.
---

# Creating a Portfolio Item

A portfolio item is one project: its text, its images and the layout of its page. You need the portfolio turned on and the **ACF Pro** plugin active (see [Portfolio](../README.md)).

### Add a project

1. Go to **Portfolio** -> **Add New Item**.
2. Enter the title.
3. Write the project's text in the editor.
4. In **Parameters and Options**, below the editor, open the **Project Layout** tab and choose an **Item Type**.
5. Set a featured image. It's the picture the project shows in listings, and a project without one isn't listed.
6. Optional: choose **Portfolio Categories** and **Portfolio Tags**. Visitors filter projects by them.
7. Click **Publish**.

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-new.png" alt="The block editor on a new portfolio item titled Riverside Pavilion, with Parameters and Options open on Project Layout showing the Item Type choices, and a note on the Kalium sidebar icon in the toolbar"><figcaption><p>A new portfolio item</p></figcaption></figure>

The item type is the layout of the project's page. [Item Types](item-types.md) shows all seven. A new project starts on the one set in **Preselected Item Type**, under **Kalium** -> **Settings** -> **Portfolio**.

Pick another item type and the tabs of **Parameters and Options** change to that type's settings right away. If they don't, save the project and reload the page. Changing the type of a saved project can overwrite some of its settings, and the field warns you first.

In the list of projects, a **Thumbnail** and an **Item Type** column show each project's picture and layout, and you can filter the list by item type, category or tag.

### Copy From Item

**Copy From Item** fills the project you're editing from one you already made, which is the quick way to add a project that resembles an earlier one.

1. On the **Project Layout** tab, click **Copy From Item**, beside the item type pictures.
2. In **Copy Item Data**, choose the project to copy from in **Source Item (Copy From)**.
3. Tick what to copy. **Post Title** (it gets "(Copy)" added), **Post Content**, the categories and every settings tab of the source are ticked already. **Featured Image** and the tags are not.
4. Click **Copy Item Data**.

The editor reloads with the copied data, and the project takes the source's item type. Whatever you ticked replaces what the project held, so copy before you fill anything in.

{% hint style="warning" %}
Screenshot needed: edit a new portfolio item, click Copy From Item on the Project Layout tab, and choose a Side Portfolio project as the source. Show: the Copy Item Data popup with the source chosen and its checklist of entries, and the Copy From Item button beside the Item Type pictures behind it. Crop out the rest of the editor. Caption: "Copy From Item -> Copy Item Data".
{% endhint %}

### Where a project's settings are

**Parameters and Options** holds the project's own settings. Its tabs depend on the item type:

| Tab | Item types |
| --- | --- |
| **Project Layout** | All |
| The type's own tab, for example **Side Portfolio** | All except Design Your Own |
| **General Details** | All |
| **Project Link** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen |
| **Checklists** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen |
| **Project Gallery** | Side Portfolio, Columned, Carousel, Zig Zag, Fullscreen |
| **Featured Video** | All |
| **Other Settings** | All |

The type's own tab is described in [Item Types](item-types.md), and the gallery in [Project Gallery](project-gallery.md). The other tabs are the same on every project and follow here.

The project's container width, header, footer and custom CSS are in the **Kalium** sidebar, opened from the editor's toolbar. See [Kalium Sidebar](../../../other/kalium-sidebar.md).

### General Details

#### Item Details

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-item-details.png" alt="Parameters and Options -> General Details on the Item Details tab, with Sub Title and the other fields"><figcaption><p>Parameters and Options -> General Details -> Item Details</p></figcaption></figure>

**Sub Title** is a one-line description of the project, shown under its title. Listings can show it too (see [Subtitle](../portfolio-page.md#subtitle)).

#### Prev-Next Navigation

Your own previous and next links for this project, in place of the automatic order.

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-prev-next.png" alt="Parameters and Options -> General Details on the Prev-Next Navigation tab, with Custom Prev-Next Links on and the previous and next items chosen"><figcaption><p>Parameters and Options -> General Details -> Prev-Next Navigation</p></figcaption></figure>

* **Custom Prev-Next Links**: Turns on this project's own links.
* **Previous Item**: The project the previous link goes to. Type to search your projects.
* **Next item**: The project the next link goes to.
* **Custom Archive URL**: Replaces the address of **Back to Archive**, set in [Project Page](../project-page.md#navigation). It applies only while **Custom Prev-Next Links** is on.

### Project Link

A link shown with the project's text, such as one to the live website. It can also take the place of the project's page.

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-project-link.png" alt="Parameters and Options -> Project Link with its fields"><figcaption><p>Parameters and Options -> Project Link</p></figcaption></figure>

* **Launch Link Title**: The link text. It starts as "Launch website".
* **Link URL**: Where the link goes. Leave it empty to hide the link.
* **Link Target**: Opens the link in a new tab. On by default.
* **Item Linking**: **Continue on Single Page** (the default) opens the project's page as usual. **Redirect to Link URL (Project URL)** sends visitors to **Link URL** instead.

To make a project unclickable in listings, enter `#` in **Link URL** and choose **Redirect to Link URL (Project URL)**.

### Checklists

Lists of the work that went into the project, such as "Branding" or "Web design". Each item type places them in its own way.

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-checklists.png" alt="Parameters and Options -> Checklists with one checklist, Service, holding three items"><figcaption><p>Parameters and Options -> Checklists</p></figcaption></figure>

1. Click **New Checklist**.
2. Enter a **Checklist Title**.
3. In **Checklist**, enter one entry per line.
4. Choose a **Column Width**: **Full width** (the default) or **50% Column**.

To delete a checklist, hover over it and click the minus sign on the right.

### Featured Video

A video that plays in place of the featured image in listings. The project's page doesn't show it.

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-featured-video.png" alt="Parameters and Options -> Featured Video with a video file added"><figcaption><p>Parameters and Options -> Featured Video</p></figcaption></figure>

* **Featured Video**: Click **Add Video**, then choose a **Video Source** (MP4, OGG or WEBM).
* **Autoplay**: Plays the video, muted, when it scrolls into view. On by default.
* **Mute**: Turns off the sound. Shown while **Autoplay** is off, since an autoplaying video is always muted.
* **Controls**: Shows the play button, volume and progress bar.
* **Loop**: Plays the video again when it ends.

The card's hover layer shows over the video only while **Autoplay** is on and **Controls** is off.

### Other Settings

Hover settings for this project's card. They apply in listings whose card layout is **Type 2** (title over the image). A **Type 1** listing ignores them. See [Layout](../portfolio-page.md#layout).

<figure><img src="../../../.gitbook/assets/creating-a-portfolio-item-other-settings.png" alt="Parameters and Options -> Other Settings with its fields"><figcaption><p>Parameters and Options -> Other Settings</p></figcaption></figure>

* **Custom Hover Background Color**: The color of the hover layer on this project.
* **Custom Hover Text Color**: The color of the title and subtitle on that layer.
* **Hover Effect Style**: **Use from Theme Options** (the default), **No hover effect**, **Full background hover** or **Distanced background hover**.
* **Hover Layer State**: **Show on Hover** (the default), **Always Show** or **Hide on Hover**. It takes effect only when **Hover Effect Style** is **Full background hover** or **Distanced background hover**.

With the shared tabs filled in, set up the layout you picked:

{% content-ref url="item-types.md" %}
[item-types.md](item-types.md)
{% endcontent-ref %}
