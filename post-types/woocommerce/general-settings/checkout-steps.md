---
description: Show the steps from the cart to the completed order, set their look for the whole store, or give one layout a look of its own.
---

# Checkout Steps

Checkout Steps shows customers where they are on the way to a completed order: **Shopping cart**, **Checkout** and **Order complete**. This page covers adding the **Checkout Steps** element to a layout, its **Style**, and the **Step Numbers** and **Type** options in **General Settings** -> **Checkout**.

***

### Add the steps to a page

Checkout Steps is an element. These layouts offer it:

* **Cart** -> **Cart Page**
* **Checkout Page**
* **My Account** -> **Thank You Page**

The shipped templates don't place it, so you add it yourself:

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page** (or the Cart Page or Thank You Page).
2. In the dock, click the **+** at the top of a column.
3. Click **Checkout Steps**, in the **Shop** group.
4. Choose a **Style** (see below), or keep **Global**.
5. Click **Publish**.

<figure><img src="../../../.gitbook/assets/checkout-steps-element.png" alt="The Checkout Steps element's Content tab, with the Style choices Global, Classic, Stepper, Progress Bar and Pills, and Completed Icon"><figcaption><p>Checkout Steps element, Content tab</p></figcaption></figure>

A layout holds one Checkout Steps element. Add it to each page you want it on, since the cart, the checkout and the thank you page have layouts of their own. The element shares the settings every element has, such as **Visible On**. See [Element Settings](../../../builder/element-settings.md).

The Checkout Page layout's steps also show above WooCommerce's own pages on the checkout: the order payment page, and the order confirmation while the **Thank You Page**'s **Layout Builder** is off.

***

### The steps

| Step | Reached on |
| --- | --- |
| **Shopping cart** | The cart, the checkout and the order confirmation |
| **Checkout** | The checkout and the order confirmation |
| **Order complete** | The order confirmation |

The page's own step is the current one. The steps before it are marked completed, and so is **Order complete** once the order is placed. **Shopping cart** and **Checkout** link to their pages, except on the order confirmation, where no step links.

***

### Style

The element's **Style** sets its look:

* **Global**: the default. Takes the **Type** set in **General Settings** -> **Checkout**, so every element on Global looks the same.
* **Classic**: numbered steps joined by arrows.
* **Stepper**: markers on a line that fills as the steps are reached.
* **Progress Bar**: a bar under each step, filled once the step is reached. Numbers show as two digits, such as 01.
* **Pills**: the steps in one capsule, with the page's own step filled.

Choose Global to change the look of every page's steps in one place. Choose one of the four to give this layout a look of its own.

#### Completed Icon

**Completed Icon** marks the completed steps. It's a check by default, and shows for every style except **Classic**.

* In **Stepper** and **Pills**, the icon takes the completed step's number, while **Step Numbers** is on.
* In **Progress Bar**, the icon follows the step's title.

An element on **Global** whose **Type** is **Classic** shows no icon.

#### On phones

The steps show on phones unless the element's **Visible On** leaves them out. Each style fits a phone its own way:

* **Classic**: with numbers on, only the page's own step keeps its title.
* **Progress Bar**: the page's own step and its count, such as *Step 2 of 3*, show above the bars.
* **Pills**: the capsule spans the row, and the other steps fold to their number, or to a dot without numbers.

**Stepper** keeps the same look on every device.

***

### Step Numbers and Type

Two options in WooCommerce's Checkout section apply to every Checkout Steps element:

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Checkout**.
2. Find the **Checkout Steps** heading, at the top of the section.
3. Turn **Step Numbers** on or off.
4. Choose a **Type**: **Classic**, **Stepper**, **Progress Bar** or **Pills**.
5. Click **Publish**.

<figure><img src="../../../.gitbook/assets/checkout-steps-options.png" alt="The Checkout section's Checkout Steps heading, with Step Numbers turned on and the Type choices Classic, Stepper, Progress Bar and Pills"><figcaption><p>WooCommerce -> General Settings -> Checkout</p></figcaption></figure>

* **Step Numbers** numbers the steps of every element, whatever its Style. On by default.
* **Type** is the look of every element whose **Style** is **Global**. **Classic** by default. It shows while **Step Numbers** is on.

Without numbers, **Stepper** shows a dot where the number would be.

`TODO(verify): Type hides while Step Numbers is off (dependency in theme-options/woocommerce/checkout-steps.php), yet elements on Global still take the saved Type. Confirm this is intended.`
