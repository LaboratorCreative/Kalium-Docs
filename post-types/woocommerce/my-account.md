---
description: >-
  Lay out the My Account page in the builder, for visitors who log in or
  register and for logged-in customers, and lay out the order confirmation.
---

# My Account

Kalium lays out WooCommerce's account pages in the builder, with three layouts: one for visitors who log in or register, one for logged-in customers, and one for the page that confirms an order. This page covers the three layouts, their **Layout Builder** switches, their elements and views.

<figure><img src="../../.gitbook/assets/my-account-sections.png" alt="The Customizer's My Account group listing Login/Register Page, Account Page and Thank You Page"><figcaption><p>Appearance -> Customize -> WooCommerce -> My Account</p></figcaption></figure>

***

### Where to find it

Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account**. The **My Account** group lists three pages:

| Page | Lays out | Layout |
| --- | --- | --- |
| **Login/Register Page** | The My Account page as a visitor who isn't logged in sees it | **Login/Register Layout** |
| **Account Page** | The My Account page as a logged-in customer sees it: the dashboard, orders, addresses and account details | **Account Layout** |
| **Thank You Page** | The page that confirms an order once it's placed, on the Checkout page | **Thank You Layout** |

The first two lay out the page set in **WooCommerce** -> **Settings** -> **Advanced** -> **Page setup** -> **My account page**, whatever that page holds. The pages still work as WooCommerce's: logging in, registering, orders, addresses and account details. The layouts decide where each piece stands.

Whether customers can register, and what they see in their account, are WooCommerce's settings, in **WooCommerce** -> **Settings** -> **Accounts & Privacy**.

***

### The Layout Builder switch

Each of the three pages opens with **Layout Builder**, on by default. While it's on, the page shows its layout. Turn it off and the layout, its views and the builder are hidden.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account**.
2. Click **Login/Register Page**, **Account Page** or **Thank You Page**.
3. Turn **Layout Builder** off.
4. Click **Publish**.

Off, the page shows as WooCommerce lays it out:

* **Login/Register Page**: the login and register forms, without an image.
* **Account Page**: the page's own content, with the account's links beside the page on show, and no profile above the links.
* **Thank You Page**: WooCommerce's confirmation, below the **Checkout Steps** of **Checkout Layout** when that layout holds them.

The switches work apart. A visitor sees **Login/Register Layout** whichever way **Account Page**'s switch is set, and an order's confirmation shows **Thank You Layout** whichever way the **Checkout Page** switch is set.

{% hint style="info" %}
A note below **Account Page**'s **Layout Builder** tells you when the My Account page holds content of its own, which the layout shows in place of: *This page holds content of its own. The layout prints in its place, so that content does not show.*
{% endhint %}

***

### Login/Register Page

What a visitor who isn't logged in sees on the My Account page.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Login/Register Page**.
2. Make sure **Layout Builder** is on.
3. Click **Templates** and pick a template, or change **Login/Register Layout** in the builder.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the forms as a visitor does, though you're logged in.

| Template | Layout |
| --- | --- |
| **Standard** (default) | **Notices** and the **Login/Register Form** |
| **Image** | The same, with an **Image** beside the forms, about two thirds of the row wide, shown on desktops alone |

In the **Image** template, the **Image** shows Kalium's illustration until you pick a picture. To use your own:

1. Click the **Image** element.
2. Pick a picture from the Media Library.
3. Click **Publish**.

The image's column is visible on desktops alone, so the forms take the full width on tablets and phones. To show it there too, change the column's **Visible On**. See [Visibility per device](../../builder/element-settings.md#visibility-per-device).

<figure><img src="../../.gitbook/assets/my-account-login-image.png" alt="The Login/Register Page with the Image template in the Customizer preview: the login form on the left and an illustration on the right"><figcaption><p>Login/Register Page, Image template</p></figcaption></figure>

#### The elements

Besides the Core elements, such as **Group**, **Heading**, **Text**, **Image** and **Section**, the layout offers **Post Title**, **Notices** and one element of its own:

* **Login/Register Form**: WooCommerce's login form, and its register form on a store that allows **Account creation** **On "My account" page** in **WooCommerce** -> **Settings** -> **Accounts & Privacy**. It has no settings, and goes in a layout once.

What plugins add to the login and register forms shows inside the **Login/Register Form**, so this layout offers no **WooCommerce Hook**. It offers no **Free Shipping Bar** either.

The lost password and reset password forms show as WooCommerce lays them out, without the layout.

***

### Account Page

What a logged-in customer sees on the My Account page.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Account Page**.
2. Make sure **Layout Builder** is on.
3. Change **Account Layout** in the builder.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see your own account.

**Templates** has one layout, **Standard**: the **Account Navigation**, a fifth of the row wide, beside **Notices** and the **Account Content**. On tablets and phones they stack.

<figure><img src="../../.gitbook/assets/my-account-account-page.png" alt="The Account Page's Standard template in the Customizer preview: the profile and account links on the left, the dashboard on the right"><figcaption><p>Account Page, Standard template</p></figcaption></figure>

#### The elements

Besides the Core elements, the layout offers **Post Title**, **Notices**, **Free Shipping Bar** and two elements of its own, each going in a layout once:

* **Account Navigation**: the links to the account's pages, below the customer's profile: their picture, name and an *Edit account* link.
  * **User Profile**: shows the profile above the links. On by default.
* **Account Content**: the account page that's open, such as the dashboard, the orders, an address or the account details. It has no settings.

The layout also offers **Wishlist Products**, the products the customer saved. See [Wishlist](general-settings/wishlist.md#the-wishlist-products-element).

**Post Title** shows the page's title on the dashboard, and the name of the account page that's open elsewhere, such as *Orders* or *Addresses*.

What plugins add to the account's navigation or pages shows inside **Account Navigation** and **Account Content**, so this layout offers no **WooCommerce Hook**. Either element shows nothing where a plugin switches off the WooCommerce piece it stands for.

The Section template parts placed at the **WooCommerce - My Account** locations, such as **Account Content Before** or **Navigation After**, still show, inside the element they belong to.

***

### Thank You Page

The page that confirms an order once it's placed. It sits on the Checkout page, but its layout is in the **My Account** group.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Thank You Page**.
2. Make sure **Layout Builder** is on.
3. Change **Thank You Layout** in the builder.
4. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the confirmation of your own latest order, or the message alone if you haven't placed one.

**Templates** has one layout, **Standard**: **Order Received**, **Order Overview** and **Order Details**, one below the other, in a centered column two thirds of the row wide on desktops.

The layout shows only where WooCommerce shows the order's details. Where WooCommerce asks the customer to log in, or to confirm their email address before showing the order, its own message and form show instead.

<figure><img src="../../.gitbook/assets/my-account-thank-you-page.png" alt="The Thank You Page's Standard template in the Customizer preview: the order received message, the order overview and the order details"><figcaption><p>Thank You Page, Standard template</p></figcaption></figure>

#### The elements

Besides the Core elements, the layout offers **Post Title**, **Notices**, **Checkout Steps**, **WooCommerce Hook** and three elements of its own. Each goes in a layout once, and none has settings:

* **Order Received**: the message the confirmation opens with. For a failed order, WooCommerce's notice and the button to pay instead.
* **Order Overview**: the order's number, date, total and payment method, then what the payment method adds, such as bank details.
* **Order Details**: the order's products and totals, its downloads and the customer's addresses.

**Checkout Steps** shows the order as complete, and its steps carry no links here. See [Checkout Steps](general-settings/checkout-steps.md).

What plugins add to the confirmation stands beside the order's elements, wherever you move them, so the template holds no **WooCommerce Hook**. **Order Details** shows nothing where a plugin switches off WooCommerce's order details table. See [Plugins on Store Pages](plugins-on-store-pages.md).

The checkout itself is laid out in **Checkout Page**:

{% content-ref url="checkout.md" %}
[checkout.md](checkout.md)
{% endcontent-ref %}

***

### Adding your own content

Add a **Text** or **Heading** element to a layout, for example a welcome message or your support details on the **Account Page**. For content built in the editor, create a Section template part and place it with a **Section** element in the layout.

{% hint style="info" %}
On the Thank You Page, a Section template part placed by hand on WooCommerce's `woocommerce_thankyou` hook doesn't show while **Layout Builder** is on. Place it with a **Section** element in the layout instead.
{% endhint %}

{% content-ref url="../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md" %}
[placing-a-section-with-the-builder.md](../../template-parts/creating-template-parts/creating-a-section/placing-a-section-with-the-builder.md)
{% endcontent-ref %}

***

### Views

Each of the three pages takes views. **Duplicate** in the page's title bar makes the first. The page then lists its default view, each view with its switch, and its Add button:

| Page | Default view | Add button |
| --- | --- | --- |
| **Login/Register Page** | **Default Login/Register** | **Add Login/Register View** |
| **Account Page** | **Default Account** | **Add Account View** |
| **Thank You Page** | **Default Thank You** | **Add Thank You View** |

{% content-ref url="../../builder/views.md" %}
[views.md](../../builder/views.md)
{% endcontent-ref %}

***

### Common questions

<details>

<summary>Customers can't register.</summary>

That's WooCommerce's setting: **WooCommerce** -> **Settings** -> **Accounts & Privacy** -> **Account creation**, tick **On "My account" page**.

</details>

<details>

<summary>The image beside the login form doesn't show on my phone.</summary>

The **Image** template shows it on desktops alone. Change the column's **Visible On** to show it on other devices.

</details>

<details>

<summary>My child theme's <code>myaccount/my-account.php</code> no longer loads.</summary>

**Account Layout** prints in its place while **Layout Builder** is on. **Tools** -> **Site Health** -> **Info** lists such files under **Kalium Theme**, as **Child theme templates not used**. A child theme's `myaccount/form-login.php` still loads: the **Login/Register Form** shows it.

</details>

{% content-ref url="../../troubleshooting/shop-problems.md" %}
[shop-problems.md](../../troubleshooting/shop-problems.md)
{% endcontent-ref %}
