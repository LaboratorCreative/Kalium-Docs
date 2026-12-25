---
description: Show the steps from the cart to the completed order, set their look for the whole store, or give one layout a look of its own.
---

# Checkout Steps

Checkout Steps shows customers where they are on the way to a completed order: **Shopping cart**, **Checkout** and **Order complete**. It's an element you add to the cart, checkout and thank you layouts, with a look you set once for the whole store.

{% hint style="warning" %}
Screenshot needed: add the Checkout Steps element to the Checkout Page layout and open the checkout four times, with Type set to Classic, Stepper, Progress Bar and Pills, Step Numbers on. Show: only the row of steps, the four crops stacked in one image, each with Checkout as the current step. Caption: "Classic, Stepper, Progress Bar and Pills on the checkout".
{% endhint %}

### Add the steps to a page

These layouts offer the element, and no shipped template places it:

* **Cart** -> **Cart Page**
* **Checkout Page**
* **My Account** -> **Thank You Page**

1. Go to **Appearance** -> **Customize** -> **WooCommerce** -> **Checkout Page** (or the Cart Page or Thank You Page).
2. In the dock, click the **+** at the top of a column.
3. Click **Checkout Steps**, in the **Shop** group.
4. Choose a **Style**, or keep **Global**.
5. Click **Publish**.

<figure><img src="../../../.gitbook/assets/checkout-steps-element.png" alt="The Checkout Steps element's Content tab, with the Style choices Global, Classic, Stepper, Progress Bar and Pills, and Completed Icon"><figcaption><p>Checkout Steps element, Content tab</p></figcaption></figure>

A layout holds one Checkout Steps element, and each of the three pages has a layout of its own, so add it to every page you want it on. It has the [settings every element has](../../../builder/element-settings.md), such as **Visible On**.

The Checkout Page layout's steps also show above two of WooCommerce's own pages: the order payment page, and the order confirmation while the **Thank You Page**'s **Layout Builder** is off.

### The steps

| Step | Reached on |
| --- | --- |
| **Shopping cart** | The cart, the checkout and the order confirmation |
| **Checkout** | The checkout and the order confirmation |
| **Order complete** | The order confirmation |

The page's own step is the current one, and the steps before it are marked completed. So is **Order complete** once the order is placed. **Shopping cart** and **Checkout** link to their pages, except on the order confirmation, where no step links.

### Style

The element's **Style** sets its look:

* **Global** (the default): takes the **Type** set in the Customizer, so every element on Global looks the same.
* **Classic**: numbered steps joined by arrows.
* **Stepper**: markers on a line that fills as the steps are reached.
* **Progress Bar**: a bar under each step, filled once the step is reached. Numbers show as two digits, such as 01.
* **Pills**: the steps in one capsule, with the page's own step filled.

**Completed Icon** marks the completed steps in every style but **Classic**. It's a check by default. In **Stepper** and **Pills** it takes the place of the step's number, and in **Progress Bar** it follows the step's title.

#### On phones

* **Classic**: with numbers on, only the page's own step keeps its title.
* **Stepper**: the same as on a desktop.
* **Progress Bar**: the page's own step and its count, such as *Step 2 of 3*, show above the bars.
* **Pills**: the capsule spans the row, and the other steps fold to their number, or to a dot without numbers.

{% hint style="warning" %}
Screenshot needed: open the checkout at a phone width with the Checkout Steps element's Style set to Progress Bar and Step Numbers on. Show: the top of the page with "Step 2 of 3" and the current step above the three bars. Caption: "Progress Bar on a phone".
{% endhint %}

### Step Numbers and Type

Two options apply to every Checkout Steps element. They're in **Appearance** -> **Customize** -> **WooCommerce** -> **General Settings** -> **Checkout**, under the **Checkout Steps** heading at the top.

<figure><img src="../../../.gitbook/assets/checkout-steps-options.png" alt="The Checkout section's Checkout Steps heading, with Step Numbers turned on and the Type choices Classic, Stepper, Progress Bar and Pills"><figcaption><p>WooCommerce -> General Settings -> Checkout</p></figcaption></figure>

* **Step Numbers**: numbers the steps of every element, whatever its **Style**. On by default. Without numbers, **Stepper** shows a dot where the number would be.
* **Type**: the look of every element whose **Style** is **Global**: **Classic** (the default), **Stepper**, **Progress Bar** or **Pills**.

**Type** hides while **Step Numbers** is off. Elements on **Global** keep the type you picked last, so to change it, turn **Step Numbers** on, pick the type, then turn the numbers off again.

The rest of that section is WooCommerce's own. See [Checkout](../checkout.md).
