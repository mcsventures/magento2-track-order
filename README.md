# Track Order for Magento 2

Track Order gives your store a page where customers check an order with the order ID and the email address used at checkout. They do not need to sign in or create an account. The page shows the order status, items, invoices, shipments and tracking numbers, and a printable copy of the order.

This repository holds the documentation and screenshots only. The extension is a commercial product from M-Connect Media and its code is not published here.

- Product page: https://www.mconnectmedia.com/track-order-magento-2.html
- User guide blog post: https://www.mconnectmedia.com/blog/magento-2-track-order-extension/
- Package name: `mconnectsolutions/trackorder`
- Module name: `Mconnect_Trackorder`
- Current version: 2.3.1

![Order result on the Track Order page](docs/05-order-result.png)

## What it does

- Adds a Track Order page at `/trackorder/` with two fields: Order Id and Email Address.
- Shows the result on the same page without a reload: order ID, date and time, item count, status, total, billing and shipping address, payment method and shipping method.
- Three tabs under the summary: Items Ordered, Invoices and Order Shipments. The shipments tab lists each shipment with its carrier titles, tracking numbers and the items in that shipment.
- A Print Order link that opens a clean printable page of the order.
- Optional "Track Order" link in the header links and in the top menu.
- A "Track Order" widget you can place on CMS pages, blocks or any layout container.
- Optional "Track Order" link in the shipment email. The link opens the page with the order ID and email already filled in.
- A message of your own for customers whose order cannot be found.

An order is shown only when the email address matches the order (upper or lower case does not matter) and the order belongs to the store view the customer is on. The print page opens only for an order that was found through the form in the same browser session, so nobody can read another customer's order by guessing order numbers.

The extension adds no database tables, makes no outside calls and has no license key step.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.4 to 2.4.9.
- PHP 7.4, 8.1, 8.2, 8.3 or 8.4, as supported by your Magento version.
- A Luma or Blank based storefront theme. The page uses RequireJS and jQuery like the Luma theme.

## Installation

Take a backup of your code and database first.

### Option 1: Adobe Commerce Marketplace (Composer)

1. Buy the extension on the Adobe Commerce Marketplace with the account that holds your store's access keys.
2. Make sure `auth.json` in your Magento root has those Marketplace keys for `repo.magento.com`.
3. In the Magento root, run:

```
bin/magento maintenance:enable
composer require mconnectsolutions/trackorder
bin/magento module:enable Mconnect_Trackorder
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy -f
bin/magento cache:flush
bin/magento maintenance:disable
```

Skip `setup:di:compile` and `setup:static-content:deploy` if the store runs in developer mode.

### Option 2: Zip file from mconnectmedia.com

1. Buy the extension on the [product page](https://www.mconnectmedia.com/track-order-magento-2.html) and download the zip from My Account > My Downloadable Products.
2. Create the folder `app/code/Mconnect/Trackorder` in your Magento root.
3. Unzip the file into that folder, so that `registration.php` and `composer.json` sit directly in `app/code/Mconnect/Trackorder`.
4. In the Magento root, run:

```
bin/magento maintenance:enable
bin/magento module:enable Mconnect_Trackorder
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy -f
bin/magento cache:flush
bin/magento maintenance:disable
```

### Check the install

```
bin/magento module:status Mconnect_Trackorder
```

The answer should be "Module is enabled".

### Upgrading from an older version

Older versions had Licence Key and Serial Key fields. Version 2.3.0 and later have no license check, and the old values in the database are ignored. If the old version was copied into `app/code/Mconnect/Trackorder` by hand, replace that folder with the new files (zip) or remove it before you run `composer require` (Marketplace).

If the old version had turned its own output off, version 2.3.1 turns it back on: `setup:upgrade` deletes the `advanced/modules_disable_output/Mconnect_Trackorder` row from `core_config_data`. There is no extra command to run. Flush the cache after the upgrade.

## Configuration

Go to **Stores > Configuration > M-Connect Media > Track Order** and open **Track Order Setting**. Every field can be set for the default scope, a website or a store view.

![Track Order settings](docs/01-admin-settings.png)

| Field | Default | What it does |
|---|---|---|
| Enable | No | Turns the extension on for the scope. When No, `/trackorder/` and the print page return the 404 page, and the header link, menu item, widget and email link are hidden. |
| Allow For Top Link | No | Shows "Track Order" in the header links. Needs Enable = Yes. |
| Allow For Top Menu | No | Shows "Track Order" as the last item of the category menu. Needs Enable = Yes. |
| Send Track Order Link | No | Adds a "Track Order" link to the shipment email. Needs Enable = Yes. |
| Custom Message | We could not find an order with this order ID and email address. | Shown when no order matches. If you leave it empty, customers see "Cannot get order information." |

Click **Save Config**, then flush the cache under **System > Cache Management** so the header and menu update.

### Admin permissions

To let a limited admin user change these settings, go to **System > Permissions > User Roles**, open the role, click **Role Resources** and tick **Stores > Settings > Configuration > Track Order**.

![Role resource for Track Order](docs/02-admin-role.png)

## How to use

### 1. Open the Track Order page

The page is at `https://your-store.com/trackorder/`. Customers reach it from the header link, the menu item, the widget, the shipment email or any link you add yourself.

![Header link and menu item](docs/03-header-link-menu.png)

### 2. Look up an order

1. Type the order ID, for example `000000123`, in **Order Id**.
2. Type the email address used for the order in **Email Address**.
3. Click **Track Order**.

![Track Order form](docs/04-track-form.png)

Both fields are required and the email address must be valid. The result appears under the form without a page reload.

### 3. Read the result

The result has:

- A tracking message at the top when there is no tracking yet.
- A **Print Order** link.
- **Order Summary**: item count, order ID, date and time, shipping method, total and status.
- **Billing Address** and **Shipping Address**.
- **Payment Method** and **Shipping Method**.
- Three tabs:
  - **Items Ordered**: product name, SKU, price, quantity ordered and shipped, row subtotal, and the order subtotal, shipping, discount, tax and grand total.
  - **Invoices**: invoice numbers, invoiced quantities and totals. If the order has no invoice yet, the tab says so.
  - **Order Shipments**: shipment numbers, carrier titles, tracking numbers and the items in each shipment.

![Shipments tab](docs/06-shipments-tab.png)

### 4. When the order is not found

The customer sees your Custom Message when:

- the order ID does not exist,
- the email address does not match the order,
- the order was placed on another store view.

![Order not found message](docs/07-not-found.png)

### 5. Print the order

Click **Print Order**. A new tab opens with the items, totals, status, addresses, payment method and shipping method. Use the browser print command to print it or save it as PDF.

![Print page](docs/08-print-page.png)

Opening the print address directly in another browser sends the visitor back to the Track Order page.

### 6. Add the Track Order widget

1. Go to **Content > Widgets** and click **Add Widget**.
2. Set **Type** to **Track Order** and **Design Theme** to your theme. Click **Continue**.
3. On **Storefront Properties**, enter a **Widget Title**, choose the **Assign to Store Views**, and add a **Layout Update** with the pages and container where the widget should show.
4. On **Widget Options**, fill in **Track widget** with the heading, for example "Where is my order?".
5. Click **Save** and flush the cache.

![Widget options](docs/09-widget-options.png)

The widget shows the heading and a "Track Order" link. It shows nothing if Track widget is empty or Enable is No. You can also insert the widget in a CMS page or block with **Insert Widget** in the editor.

### 7. Send the Track Order link in the shipment email

1. Set **Send Track Order Link** to **Yes** for the store view and save.
2. Open an order, click **Ship**, add a tracking number if you have one, tick **Email Copy of Shipment** and click **Submit Shipment**.

The shipment email now has a **Track Order** link below the tracking details. The link opens the Track Order page with the order ID and email address filled in, and the customer clicks **Track Order** to see the result.

![Shipment email with the Track Order link](docs/10-shipment-email.png)

The link is added to the new shipment email and the guest shipment email, and also when you resend the shipment email from the shipment page. The setting is read from the store view the order was placed on. Custom shipment email templates show the link as long as they keep this line from the default template:

```
{{layout handle="sales_email_order_shipment_track" shipment_id=$shipment_id order_id=$order_id}}
```

## FAQ

**Do customers need an account?**
No. Guests and registered customers both use the order ID and email address.

**Can someone see another customer's order by guessing order numbers?**
No. The email address must match the order, and the print page only opens for an order that was found through the form in the same session.

**The header link or menu item does not show.**
It needs both Enable and the matching setting (Allow For Top Link or Allow For Top Menu) set to Yes. Save, then flush the cache.

**A customer says the order cannot be found.**
Check that they use the email address on the order and that they are on the store view where the order was placed. The message they see is the Custom Message you set.

**Clicking Track Order does nothing.**
Open the browser console. A JavaScript error from another extension can stop the form. In production mode, run `bin/magento setup:static-content:deploy -f`.

**There is no link in the shipment email.**
Check that Enable and Send Track Order Link are Yes for the store view of the order, and that a custom email template still has the `sales_email_order_shipment_track` layout handle.

**Does it work with Hyva themes?**
The storefront page is built for Luma and Blank based themes. Contact us before buying if your store runs a Hyva theme.

**Do I need a license key?**
No. There is no license key or activation step, and the extension does not send data to any outside server.

## Uninstall

Marketplace (Composer) install:

```
bin/magento module:disable Mconnect_Trackorder
composer remove mconnectsolutions/trackorder
bin/magento setup:upgrade
bin/magento cache:flush
```

Zip install:

```
bin/magento module:disable Mconnect_Trackorder
```

Then delete the folder `app/code/Mconnect/Trackorder` and run:

```
bin/magento setup:upgrade
bin/magento cache:flush
```

The settings stay in the `core_config_data` table under paths that start with `mconnect_trackorder/`. You can delete those rows if you do not plan to install the extension again.

## Support

Email info@mconnectsolutions.com with your Magento version, PHP version, the extension version and the steps that lead to the problem. Screenshots help.

Our team also offers [Magento module development](https://www.mconnectmedia.com/magento-module-development), [Magento security audits](https://www.mconnectmedia.com/magento-security-audit) and [Magento support](https://www.mconnectmedia.com/magento-support-services).

## License

Track Order is a commercial extension by M-Connect Media. Buyers get it from the Adobe Commerce Marketplace or from mconnectmedia.com and can use it on their store without a license key. This repository contains documentation and screenshots only, no source code. Copyright (c) M-Connect Media.
