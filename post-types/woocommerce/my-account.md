---
description: Lay out the login and register forms, the customer's account and the order confirmation in the builder.
---

# My Account

The **My Account** group holds three layouts: one for visitors who log in or register, one for logged-in customers, and one for the page that confirms an order.

<figure><img src="../../.gitbook/assets/my-account-sections.png" alt="The Customizer's My Account group listing Login/Register Page, Account Page and Thank You Page"><figcaption><p>Appearance -> Customize -> WooCommerce -> My Account</p></figcaption></figure>

| Page | Lays out | With Layout Builder off |
| --- | --- | --- |
| **Login/Register Page** | The My Account page as a visitor who isn't logged in sees it | WooCommerce's login and register forms, without an image |
| **Account Page** | The My Account page as a logged-in customer sees it: the dashboard, orders, addresses and account details | The page's own content, with the account's links beside the page on show, and no profile above the links |
| **Thank You Page** | The page that confirms an order once it's placed, on the Checkout page | WooCommerce's confirmation |

The first two lay out the page set in **WooCommerce** -> **Settings** -> **Advanced** -> **Page setup** -> **My account page**. Whether customers can register is WooCommerce's setting, in **WooCommerce** -> **Settings** -> **Accounts & Privacy**.

Each page opens with a **Layout Builder** switch, on by default. The switch, adding your own content and views work the same on every store page: see [How the store's pages are laid out](README.md#how-the-stores-pages-are-laid-out).

### Login/Register Page

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Login/Register Page**.
2. Click **Templates** and pick a template, or change **Login/Register Layout** in the dock.
3. Click **Publish**.

Click **Show Page in Preview**, the eye icon in the section's title bar, to see the forms as a visitor does, though you're logged in.

| Template | Layout |
| --- | --- |
| **Standard** (default) | **Notices** and the **Login/Register Form** |
| **Image** | The same, with an **Image** beside the forms, about two thirds of the row wide, shown on desktops alone |

<figure><img src="../../.gitbook/assets/my-account-login-image.png" alt="The Login/Register Page with the Image template in the Customizer preview: the login form on the left and an illustration on the right"><figcaption><p>Login/Register Page, Image template</p></figcaption></figure>

The **Image** shows Kalium's illustration until you click it and pick a picture from the Media Library. To show it on tablets and phones too, change its column's **Visible On**.

Besides the Core elements, the layout offers **Post Title**, **Notices** and the **Login/Register Form**: WooCommerce's login form, and its register form on a store that allows **Account creation** **On "My account" page**. What plugins add to the forms shows inside it.

The lost password and reset password forms show as WooCommerce lays them out.

### Account Page

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Account Page**.
2. Change **Account Layout** in the dock.
3. Click **Publish**.

**Show Page in Preview** shows your own account.

The one template, **Standard**, puts the **Account Navigation**, a fifth of the row wide, beside **Notices** and the **Account Content**. On tablets and phones they stack.

<figure><img src="../../.gitbook/assets/my-account-account-page.png" alt="The Account Page's Standard template in the Customizer preview: the profile and account links on the left, the dashboard on the right"><figcaption><p>Account Page, Standard template</p></figcaption></figure>

Besides the Core elements, the layout offers:

| Element | What it shows |
| --- | --- |
| **Account Navigation** | The links to the account's pages, below the customer's profile: their picture, name and an *Edit account* link. **User Profile**, on by default, shows the profile |
| **Account Content** | The account page that's open, such as the dashboard, the orders, an address or the account details |
| **Post Title** | The page's title on the dashboard, and the name of the account page that's open elsewhere, such as *Orders* or *Addresses* |
| **Notices** | WooCommerce's messages |
| **Free Shipping Bar** | How far the cart is from free shipping. See [Free Shipping Bar](general-settings/free-shipping-bar.md) |
| **Wishlist Products** | The products the customer saved. See [Wishlist](general-settings/wishlist.md) |

What plugins add to the account's navigation or pages shows inside **Account Navigation** and **Account Content**. So do the Section template parts placed at the **WooCommerce - My Account** locations, such as **Account Content Before**.

### Thank You Page

The page that confirms an order sits on the Checkout page, but its layout is here.

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **My Account** -> **Thank You Page**.
2. Change **Thank You Layout** in the dock.
3. Click **Publish**.

**Show Page in Preview** shows the confirmation of your own latest order, or the message alone if you haven't placed one.

The one template, **Standard**, holds **Order Received**, **Order Overview** and **Order Details**, one below the other, in a centered column two thirds of the row wide on desktops.

<figure><img src="../../.gitbook/assets/my-account-thank-you-page.png" alt="The Thank You Page's Standard template in the Customizer preview: the order received message, the order overview and the order details"><figcaption><p>Thank You Page, Standard template</p></figcaption></figure>

Besides the Core elements, the layout offers **Post Title**, **Notices**, **Checkout Steps**, **WooCommerce Hook** and three elements of its own, none with settings:

| Element | What it shows |
| --- | --- |
| **Order Received** | The message the confirmation opens with. For a failed order, WooCommerce's notice and the button to pay |
| **Order Overview** | The order's number, date, total and payment method, then what the payment method adds, such as bank details |
| **Order Details** | The order's products and totals, its downloads and the customer's addresses |

**Checkout Steps** shows the order as complete here. See [Checkout Steps](general-settings/checkout-steps.md).

Where WooCommerce asks the customer to log in, or to confirm their email address before showing the order, its own message and form show in place of the layout.

### Views

| Page | Default view | Add button |
| --- | --- | --- |
| **Login/Register Page** | **Default Login/Register** | **Add Login/Register View** |
| **Account Page** | **Default Account** | **Add Account View** |
| **Thank You Page** | **Default Thank You** | **Add Thank You View** |

See [Views](../../builder/views.md).

If a plugin's output is missing from any of these pages:

{% content-ref url="plugins-on-store-pages.md" %}
[plugins-on-store-pages.md](plugins-on-store-pages.md)
{% endcontent-ref %}
