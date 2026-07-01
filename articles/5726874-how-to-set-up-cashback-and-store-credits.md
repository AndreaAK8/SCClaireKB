# How to Set Up Cashback and Store Credits

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726874` |
| Public URL | https://care.storehub.com/en/articles/5726874-how-to-set-up-cashback-and-store-credits |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:26 UTC |
| Last updated in Intercom | 2026-04-10 09:01 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **352** |
| Share of all FIN citations | 1.10% |
| Resolution rate (FIN resolved on own) | **73.3%** |
| Routing rate (FIN routed to human) | 12.2% |
| Abandon rate (customer abandoned) | 0.6% |
| Resolved count | 258 |
| Routed count | 43 |
| Abandoned count | 2 |
| Rated by customer | 26 convs |
| Average rating | 4.62 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 23 |
| Avg FIN messages per conv | 13.8 |
| Avg customer messages per conv | 7.8 |
| First cited | 2025-11-20 05:07 UTC |
| Last cited | 2026-05-20 17:16 UTC |

## Description

How to enable, configure, and use Cashback or Store Credits to reward your customers.

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"><br>StoreHub merchants who want to set up a loyalty reward system for their customers using Cashback or Store Credits.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_f661b55caf"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2251764405/4eddc1b4bc8fc6f91f1a91ffd30a/image.png?expires=1779408000&amp;signature=4cfbb06b4b5b7b7512899786af561593c97c151d548e1f00a0023f5c2913606a&amp;req=diIiF854mYVfXPMW3nq%2BgQfOda8re5tToAP6M8ec1Oz%2BtnWGJrZ2JmTxcdf4%0A0ruyY3g%2FOaZ55EZatiSnxCLg3kE%3D%0A" width="666"></div><p class="no-margin"></p>
<p class="no-margin">StoreHub offers two ways to reward your customers: Cashback and Store Credits. Both let customers earn rewards on purchases and redeem them later, but they work differently and are designed for different business types.</p><p class="no-margin"></p>
<p class="no-margin">This article compares the two options and covers full Store Credits setup and use. You can only use one reward type at a time.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>To enable Cashback and configure cashback settings (per-tier rates, daily limits, expiry, and disable), see this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a>.</i></p></li></ul></div><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 150px;"><p class="no-margin"></p>
</td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Cashback</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Store Credits</b></p></td></tr><tr><td style="width: 150px;"><p class="no-margin">Business type</p></td><td><p class="no-margin">F&amp;B and Retail</p></td><td><p class="no-margin">Retail only</p></td></tr><tr><td style="width: 150px;"><p class="no-margin">Prerequisite</p></td><td><p class="no-margin">Membership must be activated</p></td><td><p class="no-margin">Cashback must be disabled</p></td></tr><tr><td style="width: 150px;"><p class="no-margin">How customers earn</p></td><td><ul><li><p class="no-margin">Receipts</p></li></ul><ul><li><p class="no-margin">Through Beep delivery</p></li></ul><ul><li><p class="no-margin">Through QR Order and Pay</p></li></ul></td><td><p class="no-margin">Automatically earned, assigned per product, or purchased as a product</p></td></tr><tr><td style="width: 150px;"><p class="no-margin">Where redeemable</p></td><td><p class="no-margin">POS and QR orders (with limitations)</p></td><td><p class="no-margin">POS only (physical store)</p></td></tr><tr><td style="width: 150px;"><p class="no-margin">Can be used together?</p></td><td><p class="no-margin">No. Enabling one disables the other.</p></td><td><p class="no-margin">No. Enabling one disables the other.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin">For managing customer profiles (add, edit, delete, tags), see <a href="https://care.storehub.com/en/articles/5726811-customer-how-to-add-customer-information-in-backoffice" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5ec52df91c">Before You Begin</h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Access to BackOffice.</p></li></ul><ul><li><p class="no-margin">A stable internet connection.</p></li></ul><ul><li><p class="no-margin">For Cashback: Membership must be enabled and cashback configured in BackOffice. Read this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a> for enable/disable Cashback and all cashback settings. For the full go-live checklist, see <a href="https://care.storehub.com/en/articles/10071190-how-to-set-up-and-launch-your-membership-program" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><ul><li><p class="no-margin">For Store Credits: your business must be a retail store.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>Cashback and Store Credits cannot be used at the same time. Enabling one will convert or disable the other.</i></p></li></ul><ul><li><p class="no-margin"><i>Store Credits are only supported for direct POS-created orders. They do not work with QR Order and Pay, including Pay at Counter QR orders settled at POS.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_711b323d39"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<h2 id="h_806494fa47"><b>Set up Cashback in BackOffice</b></h2><p class="no-margin"></p>
<p class="no-margin">Follow the steps in this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a> for everything related to turning Cashback on or off and configuring cashback: enable from BackOffice (including Danger Zone), cashback percentage by membership tier, how often customers can claim per day, expiry rules, and disabling the program when needed.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>If Store Credits are enabled when you turn on Cashback, existing balances convert to cashback (typically 1:1). Store Credits and Cashback cannot run at the same time.</i></p></li></ul><ul><li><p class="no-margin"><i>After you change cashback settings, update StoreHub POS to the latest version and sync so registers pick up the changes.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_b2f61ec1ee"><b>Enable Store Credits (Retail Only)</b></h2><p class="no-margin"></p>
<p class="no-margin">Store Credits are only available for retail businesses. If Cashback is currently active, you must disable it first (see the disable steps in this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a>).</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click on the 'Store Credit' tab.</p><p class="no-margin"></p>
<p class="no-margin">3. In the 'Enable Store Credit' field, select 'Yes'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252092487/5b5ce92d0f216ff297426efee689/CleanShot+2026-04-09+at+15_02_44%402x.png?expires=1779408000&amp;signature=8648a6f977729e3bf4f0261110dce59d394814d25a89bb0a88b9fe35ce0379b0&amp;req=diIiFMl3n4VXXvMW3nq%2BgVx7KVDlKjMaPHzQrDvIjKAYTRXRwxk%2Bfec2C4yV%0A6WAiEJQfcypWqBhFC6ge4SDjKOI%3D%0A" alt="Store Credit settings page with Enable Store Credit set to Yes."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_c5ff6cf0f8"><b>Reward or Sell Store Credits</b></h2><p class="no-margin"></p>
<p class="no-margin">There are three ways customers can earn or purchase store credits.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_61f6940ca5"><b>Option A: Set a Default Earning Rate</b></h3><p class="no-margin"></p>
<p class="no-margin">Set a rate so customers automatically earn credits with every purchase.</p><p class="no-margin"></p>
<p class="no-margin">1. On the 'Store Credit' tab in 'Settings', set the default earning rate.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252097007/d9524a30821dd3d02edb66b89d17/CleanShot+2026-04-09+at+15_02_44%402x.png?expires=1779408000&amp;signature=0005b73fbb6403641ecf1f9ea7dd2ae1c13308c1865e2e6464a13b32049523f8&amp;req=diIiFMl3moFfXvMW3nq%2BgVj%2BYjkZ8Km%2F8FmL0jeC%2BX0c7rpxVWWZpDr99l8N%0A3qaDhNxAO8It7h7aqfBjKQJgrhc%3D%0A" alt="Store Credit settings showing the default earning rate field."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b><i> </i></p><ul><li><p class="no-margin"><i>RM 1.00 spent = RM 1.00 store credit earned, or RM 2.00 spent = RM 1.00 store credit earned.</i></p></li></ul></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Store credits earned are based on the subtotal of a transaction. Service charges, tax, and discounts do not count towards earning credits.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_9288773c60"><b>Option B: Assign Store Credits to Specific Products</b></h3><p class="no-margin"></p>
<p class="no-margin">You can set individual products to reward a specific amount of store credits when purchased.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products' and select a product.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252116100/6b85daeb252f00c3f4a9554a34b6/CleanShot+2026-04-09+at+15_08_17%402x.png?expires=1779408000&amp;signature=c91bcb7a2e88393e9959b055d7e9f6e6605923294c04aa52c12551810bd93a2e&amp;req=diIiFMh%2Fm4BfWfMW3nq%2BgV%2BeTANuo9as4kWANJtaLKAsr5n6swb64wKs7FDl%0Ap9lljdDncnTaGEZP9TGStOyF%2BXE%3D%0A" alt="Products page with a product selected for editing."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Scroll to the 'Store Credit' section and enter the amount of store credits this product rewards.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252125422/6b790dbacb9cf4bfb72fdb60a813/CleanShot+2026-04-09+at+15_11_11%402x.png?expires=1779408000&amp;signature=1fc312e7db50bc7dd661a2c440ce7b8cbe03f1fcb3ab284c7de5ab8524cc570c&amp;req=diIiFMh8mIVdW%2FMW3nq%2BgZbdx1eX6tb6OCy3QWLTswPa7RKML0jelMJUKHOc%0ACgAQtVrvMFy9Tb31RXY1La52cTo%3D%0A" alt="Product page showing the Store Credit section with a credit amount entered."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Click 'Save'.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_086f92cdd3"><b>Option C: Create a Purchasable Store Credit Product</b></h3><p class="no-margin"></p>
<p class="no-margin">You can create a product that customers buy to load credits onto their account.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products' and click '+ Add Product'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252127491/7b9f803d019a20ba3ec1b106c053/CleanShot+2026-04-09+at+15_08_17%402x.png?expires=1779408000&amp;signature=719df0fd94e3a8746a54353bfe7da7507f784a4213f35ae0ada975fb52485903&amp;req=diIiFMh8moVWWPMW3nq%2BgTCssdu54lx9k2CaS04PGGl%2FwVFnTQHs54GLyznx%0AUy%2Fs9rIWA46nYriu9UBXeAZr%2BRo%3D%0A" alt="Products page with the Add Product button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Name the product (e.g. '50 Credits'), set the price (e.g. RM 50), and make sure it is not taxed.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252138835/894f534cdfb53cf4499624e9d99f/CleanShot+2026-04-09+at+15_15_00%402x.png?expires=1779408000&amp;signature=239e85140c88c9eb19ef664c2afb7f3402aa1d04baaeaf64c8df34792c5e73a6&amp;req=diIiFMh9lYlcXPMW3nq%2BgWrok9LKJYq3nASR5qRuZIkFFVUCm933jAmT1WdC%0A2zo6fYuydwHiSd6HHlhr3TIRL4Q%3D%0A" alt="New product page with name set to 50 Credits, price set to RM 50, and tax disabled."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll to the 'Store Credit' section and enter the amount of credits this product rewards (e.g. 50).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252140024/6cc2864ef3f32684180aad70de35/CleanShot+2026-04-09+at+15_15_00%402x.png?expires=1779408000&amp;signature=275fc02050ce4b397974f90d740ed0ad44616af71033593e4ff89a3d370772c3&amp;req=diIiFMh6nYFdXfMW3nq%2BgQVwqJcRsJERgannTZDP1u%2BFwmUqDKYVz6OFs7X7%0ABN8wSneGNpSeel%2BHMmrPkn95vkM%3D%0A" alt="Store Credit section with 50 credits entered."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>To sell credits by the unit (so customers choose how many to buy), set the pricing type to 'By Unit' and the price to 1 per credit. Each time the product is selected on POS, the cashier can specify the amount.</i></p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252152429/62a627af714040d5bb61f1bd4663/CleanShot%2B2026-04-09%2Bat%2B15_20_01-402x.png?expires=1779408000&amp;signature=2cdff63e4aa3ccc374f2b04c2cfbed98e58471a9795c8999a49831f70639a808&amp;req=diIiFMh7n4VdUPMW3nq%2BgajtP90wZH0K22APFAqU1EWsihyCn3Rhgv%2BtGbbQ%0ANqUfDbbyX%2FHiQA6O%2B1yYAlvF80w%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin"><i>To give store credits for free (as a gift or compensation), set the price to RM 0.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_9a1a0c1e2a"><b>Check Store Credit Balance</b></h2><p class="no-margin"></p>
<p class="no-margin">There are three ways to check a customer's store credit balance.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_ff9970433b"><b>Option A: On the POS Register</b></h3><p class="no-margin"></p>
<p class="no-margin">1. On your POS register, tap 'Add Customer' above the item cart.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252158310/93f4395e81b2ab598c9406694b0f/asynccode?expires=1779408000&amp;signature=0bc1655b5a603046ab3a25b89f7d25343006549335ff07b063f62421fd5907ee&amp;req=diIiFMh7lYJeWfMW3nq%2BgQoWYz2uUNS9JO4s7xy4Rmuwy4pADqyEgIZRGzDT%0A18WPnLKNmEFYU%2FTtwVqt4%2B7DF48%3D%0A" alt="POS register screen with the Add Customer button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Search for the customer by name or have them scan their QR code.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252160601/70bd29ae92cd1c71d999e1808a51/asynccode?expires=1779408000&amp;signature=e2a2077a69e415a5279763e8826461d1bb866676ccc6e150d43be2f81c0d7f11&amp;req=diIiFMh4nYdfWPMW3nq%2BgaxDOnl6oywbxaPhbh77fJLtjoGELwyiQAlSfS11%0ASbX3oCJuNTW9QisdVltTYk3MYq4%3D%0A" alt="Customer search screen with search bar and matching results."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap the customer's name to open their profile. The store credit balance is displayed.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252180160/8dc0d0382558ceac9abd015f0387/Screenshot+2026-04-09+at+12_34_37%E2%80%AFAM+Large.jpeg?expires=1779408000&amp;signature=5b5d0b1ae50429c8866ded07669fefeaf1acd7813f09bc9d0c5d3b10f0914f01&amp;req=diIiFMh2nYBZWfMW3nq%2BgbTIMMANf6C0NUa8romzMJoo6mXCh6BvcY4m1PYJ%0Awv6AsUSiz%2BCCrggAzpp7UH3Tb3U%3D%0A" alt="Customer profile on POS showing the store credit balance."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_28ee4c515f"><b>Option B: In BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Customers' and click on a customer's name.</p><p class="no-margin"></p>
<p class="no-margin">2. The store credit balance is displayed in the 'Loyalty' section.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252185427/574ca529bbe1d126e2cbbc9a2a9b/CleanShot+2026-04-09+at+15_37_45%402x.png?expires=1779408000&amp;signature=395ff58cc200c53ab57ba496400ef747bcc8180ba338b4eb709cf1846a5015d7&amp;req=diIiFMh2mIVdXvMW3nq%2BgXRIS8PJbhQK%2FZXALbhSSa8njz0RPjCKpFqNJKO2%0AdNtbtRCWHCXuW7EnSOixSt8IY4g%3D%0A" alt="Customer profile showing the store credit balance in the Loyalty section."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Click the 'Store Credit' tab at the bottom to see the full credit earning and spending history.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252188335/1482c7f3fe0656641e32a10dc316/CleanShot+2026-04-09+at+15_39_50%402x.png?expires=1779408000&amp;signature=95596a2089455856edfc78236f983dcf69a43b7ade159688fe0d2eebe02493e7&amp;req=diIiFMh2lYJcXPMW3nq%2BgWacdLoidqzBXcFrUZLzHhLTzoyoyreZEvZYwpX%2B%0ATgwZKjR5GD%2BB1xIgfyZGmEm91tk%3D%0A" alt="Store Credit tab showing credit earning and spending history."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_9ca79507eb"><b>Option C: SMS Notifications</b></h3><p class="no-margin"></p>
<p class="no-margin">You can send automatic SMS notifications to customers when their store credit balance changes.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings' and click the 'Store Credit' tab.</p><p class="no-margin"></p>
<p class="no-margin">2. Under 'SMS Notifications upon Changes', toggle the switch to ON.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252190132/200b8161dc07eea6533c27ede3fd/CleanShot+2026-04-09+at+15_02_44%402x.png?expires=1779408000&amp;signature=7d1f0855f76c495b77b21c6afa119e43d429f7e806df0ab2c7442f6817600422&amp;req=diIiFMh3nYBcW%2FMW3nq%2Bgaw0pqM%2B%2FR1%2B3XBcQpV2m7OZpD%2FBuB5sQIhKgVNE%0AazqXVKEnKLNuFm7ZSgn4V60UuHQ%3D%0A" alt="Store Credit settings with the SMS Notifications toggle switched on."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Click the 'Store Name' link and write down the store name you want to appear on the SMS. Click 'Done'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252196445/6ac28f56f65b694b35513031c933/CleanShot+2026-04-09+at+15_43_13%402x.png?expires=1779408000&amp;signature=79b3fc166e7c29b3b52a491d2219c2ca8b5bcf9bac75bf052c3ecc45c1f5a157&amp;req=diIiFMh3m4VbXPMW3nq%2Bgc8O3bbhQ3sB90tikYALUtFUOcdznAtw0Jjd55Aj%0AkXxorHgcTigqTAlL36gCeFefjSI%3D%0A" alt="Edit Store Name pop-up for writing the store name merchant wants to appear on the store credit SMS notifications."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_b13c84fddb"><b>Redeem Store Credits on POS</b></h2><p class="no-margin"></p>
<p class="no-margin">1. On your POS register, tap 'Add Customer' above the item cart and add the customer to the transaction.</p><p class="no-margin"></p>
<p class="no-margin">2. Add products to the cart, then tap 'Store Credit' above the bill total.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252224954/6f1bfd7c4c6d27660ab86d60d505/IMG_0038+Large.jpeg?expires=1779408000&amp;signature=4db8ba13ca715477ae3b56279619eb8bbda0582b5960fd90650a6a49dfd3a8ac&amp;req=diIiFMt8mYhaXfMW3nq%2Bga69Y9dZXq2pf9iKJz2%2FsVkpuuF2%2BrGq930QrhDa%0AaUVYVbKpUyorYQ4wpGuh4%2F2j3UI%3D%0A" alt="POS register showing the Store Credit button above the bill total."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Toggle 'Use Store Credit' to redeem credits for this transaction.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252228117/f7a23cdbbcf2ea2bf9890c7b6ad8/IMG_0036+Large.jpeg?expires=1779408000&amp;signature=7f3f36442c75b3102ffa66b8a8c33957439e4d5ef429afb23c9c06f226114678&amp;req=diIiFMt8lYBeXvMW3nq%2BgTm8IyzOvCU1VwH3n47p8Ui%2FxcIpstNaLSu%2BZsGx%0A4olF8Z6jfoCQCnxqBjxtjLO%2FQU0%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap the bill total to go to the checkout page and complete the transaction.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2252230507/fee42bbc2ed6e678c34572130196/IMG_0037+Large.jpeg?expires=1779408000&amp;signature=e7ed023d496b20860dad35439b4aa5ce6884158de21c2db6316cc87a369a7121&amp;req=diIiFMt9nYRfXvMW3nq%2BgapbnMP7BLkAsI%2FZxmd4iv9y%2Fkst7NUfYCOGhpSz%0AWnMGOnE8NPr5SkJX5CA0uBtty3Q%3D%0A" alt="POS checkout page showing payment with store credits applied."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5d0e6b6b69"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 207px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 207px;"><p class="no-margin">Cannot enable Cashback</p></td><td><p class="no-margin">Make sure Membership is enabled and Cashback is turned on in BackOffice. See this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a> to learn more.</p></td></tr><tr><td style="width: 207px;"><p class="no-margin">Store Credits option not visible in Settings</p></td><td><p class="no-margin">If Cashback is enabled, the Store Credits option will not appear. Disable Cashback first (Settings, then Account, then Danger Zone, then Disable Cashback).</p></td></tr><tr><td style="width: 207px;"><p class="no-margin">Customer is not earning store credits</p></td><td><p class="no-margin">Check that the default earning rate is set (Settings, then Store Credit tab) or that the specific product has a store credit amount assigned.</p></td></tr><tr><td style="width: 207px;"><p class="no-margin">Store credit balance not updating</p></td><td><p class="no-margin">Make sure the transaction was completed (not cancelled). Credits are only earned or deducted when a transaction is finalized.</p></td></tr><tr><td style="width: 207px;"><p class="no-margin">Store credits not working with QR orders</p></td><td><p class="no-margin">Store credits are only supported for direct POS-created orders. They do not work with QR Order and Pay, including Pay at Counter QR orders.</p></td></tr><tr><td style="width: 207px;"><p class="no-margin">Total sales inflated when using store credits</p></td><td><p class="no-margin">Store credit payments are still recorded as sales. Use the Payment Methods report (BackOffice, then Reports, then Sales, then Payment Methods) to see the breakdown. You can also export the All Transactions report and subtract the Store Credits column from total sales.</p></td></tr><tr><td style="width: 207px;"><p class="no-margin">QR code not appearing on receipts (Cashback)</p></td><td><p class="no-margin">Make sure Cashback is enabled and your POS app is updated to the latest version. Sync your POS app after making changes in BackOffice.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_6facbee447"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Can I use both Cashback and Store Credits at the same time?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. You can only use one at a time. Enabling Cashback will convert any existing Store Credits to cashback. Enabling Store Credits requires disabling Cashback first.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Which plans support Store Credits?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Store Credits are supported for retail businesses only. If you do not see Store Credits in BackOffice settings, contact StoreHub Support.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Do I need to activate Membership before using Cashback?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Membership must be enabled, and Cashback is configured in BackOffice. Follow this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a> for the setup steps.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can customers check their own cashback or store credit balance?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>For store credits, you can enable SMS notifications so customers are informed each time their balance changes. For Cashback, customers can check their balance by scanning the QR code on any receipt. You can also check any customer's balance from the POS register or BackOffice.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Can I give store credits for free?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Create a store credit product and set the price to RM 0. This is useful for gifts or customer compensation.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. Do store credits work with QR Order and Pay?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Store credits are only supported for direct POS-created orders. They do not work with QR Order and Pay, including Pay at Counter QR orders settled at POS.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. What happens to my customers' cashback or store credits if I switch between the two?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>When you enable Cashback, any existing Store Credit settings are carried over and converted to cashback. When switching back to Store Credits, you will need to disable Cashback first. Existing balances are preserved during the conversion.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>8. Why are my sales reports showing higher totals when customers pay with store credits?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Store credit payments are still counted as sales in the Sales Report. To get the accurate figure, use the Payment Methods report (BackOffice, then Reports, then Sales, then Payment Methods) to see the breakdown by payment type, or export the All Transactions report and subtract the Store Credits column from total sales.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?<br>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b><br>​<i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
