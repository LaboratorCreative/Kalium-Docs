---
description: >-
  Translate Kalium's wording, or change it, from the WordPress dashboard with
  the Loco Translate plugin.
---

# Translating with Loco Translate

[Loco Translate](https://wordpress.org/plugins/loco-translate/) is a free plugin that edits a theme's translation from the WordPress dashboard. Use it to translate Kalium into a language it doesn't have yet, or to change a few words in a translation it does have.

<figure><img src="../.gitbook/assets/loco-translate.jpg" alt=""><figcaption></figcaption></figure>

### Install the plugin

1. Go to **Plugins** -> **Add New Plugin**.
2. Search for **Loco Translate**.
3. Click **Install Now**, then **Activate**.

### Translate Kalium

1. Go to **Loco Translate** -> **Themes**.
2. Click **Kalium**.
3. Click **New language**.
4. Choose your language.
5. For the location, pick **Custom**.
6. Click **Start translating**.
7. Click a text in the list and type its translation in the box below it.
8. Click **Save**.

{% hint style="warning" %}
Screenshot needed: Loco Translate -> Themes -> Kalium -> New language, with a language chosen and the Custom location selected. Show: the language field, the three location choices and the Start translating button. Crop out the WordPress admin menu. Caption: "Pick the Custom location".
{% endhint %}

Loco Translate writes the `.po` and `.mo` files when you save. You don't have to translate every text: the ones you skip stay as they were.

**Custom** is the one location nothing overwrites. **System** is the folder Kalium's own translation updates install into, so an update can replace your work there, and **Author** is the theme's folder, which every theme update replaces.

### Change a translation Kalium already has

Follow the same steps, and choose the language your site runs in. In the **Custom** file, translate only the texts you want to change. Loco Translate loads your file first, and the rest keeps coming from Kalium's translation.

### After a Kalium update

A new version of Kalium can add texts. To pick them up:

1. Go to **Loco Translate** -> **Themes** -> **Kalium**.
2. Click your language.
3. Click **Sync**.
4. Translate the new texts and click **Save**.

### What Loco Translate doesn't cover

Loco Translate edits Kalium's own wording. Text you typed into the builder, such as a header button's label, isn't in its list: change it where you typed it. On a site in several languages, see [Translating Builder Text](translating-builder-text.md).
