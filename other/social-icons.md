---
description: >-
  Add your social profile links once in the Customizer, keep more than one set
  as groups, and show them with the Social Icons element, block or shortcode.
---

# Social Icons

Your social profile links live in one place, and every Social Icons element, block and shortcode shows them from there. This page covers adding icons, social icons groups, and the ways to show a group on your site.

***

### Add your social icons

1. Go to **Appearance** -> **Customize** -> **General** -> **Social Icons**.
2. Click **Add** below the list.
3. Pick a network, for example **Facebook**. You can search the list.
4. In the icon's settings, enter the **Link**.
5. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: General -> Social Icons with a few icons in the list and the network picker open below Add.
{% endhint %}

A new site starts with **Facebook**, **Instagram** and **Twitter**, linked to `#facebook`, `#instagram` and `#twitter`. Replace the links with your own, or remove the icons you don't use.

To change an icon later, click the three dots beside it. Drag icons to change their order. You can add the same network more than once.

#### An icon's settings

<figure><img src="../.gitbook/assets/Social Icon Label and Link.jpg" alt="" width="319"><figcaption><p>An icon's settings</p></figcaption></figure>

* **Label**: the text shown when an element shows labels. Empty, it's the network's name.
* **Link**: the profile's address. For **Email** it's the email address, and for **Phone** the phone number.
* **Brand Color**: the network's color, used wherever an element's color is set to **Brand**. It starts on the network's official color.

More than 40 networks are listed. If yours isn't, pick **Custom Icon** at the end of the list, then choose **Upload Icon** to use an image or SVG from the media library, or **Inline HTML** to paste SVG code.

***

### Social icons groups

A group is another set of icons, with its own networks and links. Use one when, for example, the footer should link to other profiles than the header.

The icons you add first are the **Global Social Icons**. Every element, block and shortcode shows them unless you pick another group.

#### Add your first group

1. Go to **Appearance** -> **Customize** -> **General** -> **Social Icons**.
2. Click **Duplicate** (the copy icon) in the section's title bar.
3. Enter a **Title**, for example "Footer Icons".
4. Click **Duplicate**.
5. Change the new group's icons and links.
6. Click **Publish**.

{% hint style="warning" %}
Screenshot needed: the Duplicate Global Social Icons dialog, with its Title field, help text and Duplicate button.
{% endhint %}

The Customizer reloads into the new group. From now on, **Social Icons** lists **Global Social Icons** and each group, with an **Add Social Icons Group** button below them.

{% hint style="warning" %}
Screenshot needed: General -> Social Icons listing Global Social Icons, one group and the Add Social Icons Group button.
{% endhint %}

#### Add another group

1. Open **Appearance** -> **Customize** -> **General** -> **Social Icons**.
2. Click **Add Social Icons Group**.
3. Enter a **Title**.
4. In **Start from**, choose **Blank**, or the group to copy.
5. Click **Create**.

**Blank** starts with the same three icons as a new site. A copy starts with the icons of the group you picked.

{% hint style="warning" %}
Adding and duplicating save at once, without **Publish**. The new group copies the **published** icons of the group you start from, so publish your changes first.
{% endhint %}

#### Rename or delete a group

Open the group and use the buttons in its title bar:

* **Rename** (the pencil): enter the **Title** and click **Save**.
* **Delete** (the bin): confirm to remove the group and its icons.

Both save at once. **Global Social Icons** can't be renamed or deleted.

When you delete a group, every element, block and shortcode that showed it shows the **Global Social Icons** instead.

#### The group number

Each group has a number, shown as **Social Icons Group** below its icons, with a shortcode example such as `[kalium_social_icons group="2"]`. The shortcode uses this number. A new group never takes a deleted group's number.

***

### Show your icons

| Where | How |
| --- | --- |
| Header, footer, menu panels and page layouts | The builder's **Social Icons** element |
| Block editor pages and posts | The **Social Icons** block |
| Text fields that run shortcodes | `[kalium_social_icons]` |
| WPBakery pages | **Social Networks** (Global only), or the shortcode in a **Text Block** |

#### The Social Icons element

Add a **Social Icons** element in the builder, then set it up:

* **Content** tab: **Group**, **Icon** (on by default) and **Label**. The **Links** section has **Open in New Tab** (on by default) and **Nofollow**.
* **Style** tab, **Icons** section: **Gap**, **Icon Size**, **Shape** (**None**, **Circle**, **Square** or **Custom**), **Radius** for a **Custom** shape, and **Fill** (**Solid** or **Outline**) for a shaped icon.
* **Style** tab, **Color**, **Label Color** and **Shape Color** sections: each color is **Inherit**, **Brand** or **Custom**, with a hover color beside it.

**Inherit** takes the color around the element, **Brand** uses each icon's **Brand Color**, and **Custom** shows a color picker.

In a header, the **Style** tab adds **Sticky Header** and **Transparent Header** sections while that header's sticky or transparent header is on.

{% hint style="warning" %}
Screenshot needed: a Social Icons element selected in the footer builder, with the Style tab open on the Icons section.
{% endhint %}

With **Icon** and **Label** both off, or a group without icons, the element shows nothing.

The settings every element shares are covered in [Element Settings](../builder/element-settings.md), and the element in [Elements](../builder/elements.md#social-icons).

#### The Social Icons block

In the block editor, add the **Social Icons** block from the **Kalium** category. It has the element's settings, except the **Sticky Header** and **Transparent Header** colors. See [The WordPress Block Editor](page-builders/block-editor.md#the-social-icons-block).

#### The shortcode

`[kalium_social_icons]` shows the **Global Social Icons**. Add `group` with a group's number to show that group:

```
[kalium_social_icons group="2" icon="yes" label="no" radius="rounded" color="brand"]
```

The attributes set the look, like the element's settings. They're listed in [Shortcodes](shortcodes.md).
