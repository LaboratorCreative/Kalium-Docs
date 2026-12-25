---
description: Connect your Adobe Fonts account with an API token, then add the fonts of your web projects.
---

# Adding Adobe Fonts

Kalium reads the fonts in your Adobe Fonts web projects through an API token. You put the font in a web project at Adobe, give Kalium the token, then add the font.

{% stepper %}
{% step %}
### Add the font to a web project

1. Sign in at [Adobe Fonts](https://fonts.adobe.com) and open the font you want.
2. Click **Add to Web Project**.
3. Enter a name for a new project, or pick one of your existing projects.
4. Tick the variants you want, for example Regular and Bold.
5. Click **Create**.

<figure><img src="../../../.gitbook/assets/typography-adobe-fonts-1.jpg" alt=""><figcaption><p>Add to Web Project, on the font's page at Adobe Fonts</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/typography-adobe-fonts-7.jpg" alt=""><figcaption><p>Naming the project and choosing its variants</p></figcaption></figure>

The variants you tick here are the ones Kalium loads. To change them later, edit the web project at Adobe Fonts.
{% endstep %}

{% step %}
### Copy your API token

1. At Adobe Fonts, click your profile picture, top right.
2. Click **API Tokens**.
3. Copy your token. If you have none, create one first.

<figure><img src="../../../.gitbook/assets/typography-adobe-fonts-5.jpg" alt=""><figcaption><p>API Tokens, in the profile menu</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/typography-adobe-fonts-4.jpg" alt=""><figcaption><p>Copying the token</p></figcaption></figure>
{% endstep %}

{% step %}
### Connect Kalium

1. Go to **Kalium** -> **Settings** -> **Typography**.
2. Under **Adobe Fonts**, paste the token into **Adobe Fonts API Token**.

The setting saves on its own. The **Get your Adobe Fonts API token** link below the field opens Adobe's token page.

<figure><img src="../../../.gitbook/assets/adding-adobe-fonts-token.png" alt="The Adobe Fonts heading in the Typography settings with the Adobe Fonts API Token field filled"><figcaption><p>Kalium -> Settings -> Typography</p></figcaption></figure>
{% endstep %}

{% step %}
### Add the font in Kalium

1. Go to **Kalium** -> **Typography**.
2. Click **Add Font**.
3. Under **Font Source**, choose **Adobe Fonts**.
4. Click **Continue**.
5. Under **Select Font**, click the font. Use the **Font Kit** filter to show one web project's fonts.
6. Click **Save Changes**.

{% hint style="warning" %}
Screenshot needed: Kalium -> Typography -> Add Font -> Adobe Fonts -> Continue, with a valid API token saved and one font clicked. Show: Select Font on the left with the Font Kit filter, and on the right the font's variants with the Kit ID, Kit Name and Last Modified line and the Reload Adobe Fonts icon marked; crop out Apply Font and everything below it. Caption: "Edit Font: Adobe Fonts".
{% endhint %}

The variants on the right come from the web project, and all of them load. Below them are the **Kit ID**, **Kit Name** and **Last Modified** date, and a refresh icon, **Reload Adobe Fonts**. Click it after you change the project at Adobe Fonts.

If **Select Font** stays empty and the screen shows Adobe's error in a notice, the token is missing or wrong: check it in **Kalium** -> **Settings** -> **Typography**. Kalium keeps the list of your web projects for a month, so a project you changed today needs **Reload Adobe Fonts** to show.
{% endstep %}
{% endstepper %}

The font is now listed under **Theme Fonts** in every **Font Family** list. To assign it, see [Typography](../../../styling/typography.md).
