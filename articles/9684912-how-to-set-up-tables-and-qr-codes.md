# How to Set Up Tables and QR Codes

## Article metadata

| Field | Value |
|---|---|
| Article ID | `9684912` |
| Public URL | https://care.storehub.com/en/articles/9684912-how-to-set-up-tables-and-qr-codes |
| State | **published** |
| Locale | en |
| Created in Intercom | 2024-08-01 07:33 UTC |
| Last updated in Intercom | 2026-05-06 04:03 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **303** |
| Share of all FIN citations | 0.95% |
| Resolution rate (FIN resolved on own) | **69.3%** |
| Routing rate (FIN routed to human) | 16.5% |
| Abandon rate (customer abandoned) | 0.3% |
| Resolved count | 210 |
| Routed count | 50 |
| Abandoned count | 1 |
| Rated by customer | 38 convs |
| Average rating | 4.08 / 5 |
| Bad ratings (1-2) | 4 |
| Good ratings (4-5) | 31 |
| Avg FIN messages per conv | 13.9 |
| Avg customer messages per conv | 8.9 |
| First cited | 2025-11-22 07:54 UTC |
| Last cited | 2026-05-20 09:25 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">F&amp;B merchants who use QR Order and Pay for 'Dine In' and need to set up tables, generate the QR codes that customers scan, and (optionally) collect a pax count when customers start ordering.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_fdcbb155e6"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207723/32f36330f13f874d80296b2dd2fc/image.png?expires=1779472800&amp;signature=1a7d3ff23e20a6566476ed543d9f2bd5a6107181ef5270895bab669a4b71962d&amp;req=diMiE8t%2BmoZdWvMW3nq%2BgV1qtYxwSPXfKXXG6TFLu8Y%2BjnhmwNEeFHJwY%2Fpb%0AY%2B5hrGS0qeAXCHGsKWXC3b0rzVk%3D%0A" alt="Overview of static versus dynamic QR code options for QR Order and Pay." width="668"></div><p class="no-margin"></p>
<p class="no-margin">Every Dine In QR order must map to a table. You can use fixed stickers (static) or time limited slips from the receipt printer (dynamic).</p><p class="no-margin"></p>
<ul><li><p class="no-margin">'Static QR' uses one sticker or standee per table from StoreHub.</p></li></ul><ul><li><p class="no-margin">'Dynamic QR' prints from the POS when guests sit down; you control how long the code stays valid.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">Below you will find a comparison table, then steps for static stickers, dynamic printing, and optional pax count.</p><p class="no-margin"></p>
<p class="no-margin">For Takeaway-only operations, you do not need tables. A single takeaway QR (provided in your QR Order and Pay welcome kit or printable on demand) is enough.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>You can run both Static and Dynamic QR on the same table. The customer can scan either; the order goes to the same place without duplication.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_55ce6cdf71"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">QR Order and Pay must be enabled and configured in BackOffice. See <a href="https://care.storehub.com/en/articles/9680177-qr-order-pay-2-how-to-set-up-storehub-store" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><ul><li><p class="no-margin">Your POS Table Layout must be set up before printing dynamic QR codes (and is also recommended before requesting static stickers). See <a href="https://care.storehub.com/en/articles/5726857-how-to-set-up-and-use-table-layout-on-pos" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><ul><li><p class="no-margin">For Dynamic QR: a connected receipt printer.</p></li></ul><ul><li><p class="no-margin">For Pax Count: the 'New iOS POS' with Table Layout enabled.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_2bb555611d"><b>Which QR setup should you use?</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa; width: 137px;"><p class="no-margin"></p>
</td><td style="background-color: #e3e7fa;"><p class="no-margin"><b>Static QR</b></p></td><td style="background-color: #e3e7fa;"><p class="no-margin"><b>Dynamic QR</b></p></td></tr><tr><td style="width: 137px;"><p class="no-margin">What it is</p></td><td><p class="no-margin">Fixed QR sticker or standee provided by StoreHub</p></td><td><p class="no-margin">QR printed on demand from your POS receipt printer</p></td></tr><tr><td style="width: 137px;"><p class="no-margin">Tied to a specific table</p></td><td><p class="no-margin">Yes, one QR per table</p></td><td><p class="no-margin">Yes, printed for the table the cashier selects</p></td></tr><tr><td style="width: 137px;"><p class="no-margin">Validity</p></td><td><p class="no-margin">Permanent</p></td><td><p class="no-margin">Customizable (default 2 hours, minimum 1 hour, no maximum)</p></td></tr><tr><td style="width: 137px;"><p class="no-margin">Setup effort</p></td><td><p class="no-margin">Create tables in BackOffice, then submit a request to StoreHub for stickers/standees</p></td><td><p class="no-margin">None beyond Table Layout on POS, just print when needed</p></td></tr><tr><td style="width: 137px;"><p class="no-margin">Best for</p></td><td><p class="no-margin">High-traffic dine-in restaurants, fixed seating, low staff turnover</p></td><td><p class="no-margin">Restaurants with changing layouts, walk-in seating, or who want validity control to reduce prank orders</p></td></tr><tr><td style="width: 137px;"><p class="no-margin">Risk of prank orders</p></td><td><p class="no-margin">Higher, anyone with the QR can order</p></td><td><p class="no-margin">Lower, QR expires</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_1fab11664b"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_e15b940e3c"><b>Option 1: Set Up Static QR Codes</b></h2><p class="no-margin"></p>
<p class="no-margin">Static QR is a sticker or standee that StoreHub prints and ships to you, one per table. To order them, first create your tables in BackOffice and then submit a request.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_4c75378f0b"><b>Step 1: Create Tables in BackOffice</b></h3><p class="no-margin"></p>
<div class="intercom-h2b-video"><iframe src="https://www.loom.com/embed/178349a427de40fead95a3fb0acbc62d" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen allow="autoplay; fullscreen; picture-in-picture; encrypted-media"></iframe></div><p class="no-margin">1. In BackOffice, go to '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Settings</a>', then open '<a href="https://redirect.storehubhq.com/settings/stores?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Stores</a>' and click your store.</p><p class="no-margin"></p>
<p class="no-margin">2. Open the 'Tables' tab and click 'Add Table'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207724/658d649cb61eea4dbad1a9707b5e/CleanShot%2B2026-04-23%2Bat%2B12_59_34-402x.png?expires=1779472800&amp;signature=ed1dc3c9b97334a79a4e0a0cd3d65baaa2366e0dd8395f8a041685e403350b49&amp;req=diMiE8t%2BmoZdXfMW3nq%2BgY9qF0u5o8Z3LwP9VKz7I6genCXNEck6Jr3YfmVA%0A3lLeYNlIwp4%2BRlTclpvGhmm32hg%3D%0A" alt="BackOffice Stores Tables tab with the Add Table button highlighted."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Enter the 'Table Name' (e.g., "A1") and 'Seating Capacity' (e.g., 4). Click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207720/1fcdb20f912a3bbd37db8ec133fc/CleanShot%2B2026-04-23%2Bat%2B13_01_09-402x.png?expires=1779472800&amp;signature=42063c73a0eee10576959bd97696583ec0ad549e8b423769adc62fd249ba1428&amp;req=diMiE8t%2BmoZdWfMW3nq%2BgWY%2BdtSsCwHbEKKK4Tg2cHgTBeRO%2FwE2Af7a4Q8h%0Apuusr%2F0r4do5Dz98PNxfxQ2KIMU%3D%0A" alt="Add Table dialog showing fields for table name and seating capacity."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Repeat for every table. New tables sync automatically to QR Order and Pay.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>The BackOffice table list does not auto-sync to your POS Table Layout. You still need to design the visual layout on your POS. See <a href="https://care.storehub.com/en/articles/5726857-how-to-set-up-and-use-table-layout-on-pos" target="_blank" class="intercom-content-link">here</a>.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_99fb0f4ca3"><b>Step 2: Request Your Static QR Stickers / Standees</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to '<a href="https://redirect.storehubhq.com/onlineStore/orders?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Online Orders</a>', then open '<a href="https://redirect.storehubhq.com/onlineStore/beep-qr#general-settings?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">QR Order and Pay</a>', then open the '<a href="https://redirect.storehubhq.com/onlineStore/beep-qr#store-settings" target="_blank" class="intercom-content-link">Store Settings</a>' tab and select your store.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll to 'QR Code Request' and click 'New Request'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207721/566dd4fd9c314f11a3460347da57/CleanShot%2B2026-04-23%2Bat%2B12_53_53-402x.png?expires=1779472800&amp;signature=814d5c1ed4f61d4f41cedcc789756a5c581f4a2b1480b0fa6b4894e7747f27e6&amp;req=diMiE8t%2BmoZdWPMW3nq%2BgeLvSH%2FUkl852VZuEOuD8NSOwQO3DVv%2Ba4fQwSdA%0AubhFBU9MVlp9%2BnukwrHDtJvRvtU%3D%0A" alt="Store Settings tab in QR Order and Pay with the New Request button highlighted."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. In 'Table Numbering', choose 'Import from Table Layout' (this pulls the tables you created in Step 1).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207718/4b0a8236db0b54d3dc236053b43e/CleanShot%2B2026-04-23%2Bat%2B13_05_34-402x.png?expires=1779472800&amp;signature=e5b5e503f5359c12828806ebd29199ab11880d1fc4c72e72d1b8221669244a26&amp;req=diMiE8t%2BmoZeUfMW3nq%2BgVLvoWCRqa6sit1yrcocb1GzDBWCk%2BG%2BgA%2Fq4vyi%0Ag5plUvBfd2zl73UyHcTjpVvGPX0%3D%0A" alt="New Request dialog with Table Numbering set to Import from Table Layout."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Or you can pick the option you want:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">'Automatic': StoreHub generates and ships table stickers based on your table list.</p></li></ul><ul><li><p class="no-margin">'Counter Service': Only counter-service stickers (no per-table QR).</p></li></ul><p class="no-margin"></p>
<p class="no-margin">5. Click 'Submit Request'. The relevant team will contact you for delivery and any artwork preferences.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>If you do not hear back within a few business days, contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a>.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_cc5ad89258"><b>Step 3: Apply the Stickers / Set Up the Standees</b></h3><p class="no-margin"></p>
<p class="no-margin">When the kit arrives, attach each QR to the matching table. Make sure the table number is visible to both the customer and your staff so order delivery is unambiguous.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_0e12f40356"><b>Option 2: Print Dynamic QR Codes</b></h2><p class="no-margin"></p>
<p class="no-margin">Dynamic QR is printed on demand from the POS receipt printer. Use this when a customer arrives, then re-print on expiry or for a new party.</p><p class="no-margin"></p>
<p class="no-margin">1. On your POS, tap 'Register' to open the table layout.</p><p class="no-margin"></p>
<p class="no-margin">2. 'Tap and hold' the table you want a QR for until a pop-up appears.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207722/6dbd5025b5f6e5f3ebe1277ff933/Untitled%2Bdesign%2B-2839-29.gif?expires=1779472800&amp;signature=709731459216a0b7bee360ba2d65ae48e8b03764e68677afad244f6ea6c16c16&amp;req=diMiE8t%2BmoZdW%2FMW3nq%2BgY8DeJn2827ylFz%2BylN0R3igrjj7ZYTvW4czCBJL%0AeyviXr%2FMVkW1yMiJqlSFgC1TPso%3D%0A" alt="POS Register Table Layout screen with multiple tables visible."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. (Optional) Adjust the validity period. The default is 2 hours, the minimum is 1 hour, and there is no maximum. Shorter periods reduce the risk of prank or duplicate orders.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207731/d56fd12f87ef7404161a2a11614a/CleanShot%2B2026-04-23%2Bat%2B13_09_49-402x.png?expires=1779472800&amp;signature=15c3d958d63ac60f3e524bbc1436be0b058d3596417362ccd0547aef4e61b2af&amp;req=diMiE8t%2BmoZcWPMW3nq%2BgeusmBRockSJCKMLIiFHzo%2Bq%2B59AKjDmytmin2Mc%0AGbZUqcGFo9JXUjFuRXAA0%2BaXc%2FQ%3D%0A" alt="Dynamic QR pop-up on POS with validity period selector and Print Ordering QR button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Print Ordering QR'. The QR prints from your main receipt printer and is ready to hand to the customer.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207729/beee3a9385ab5932d0d26bce90e6/CleanShot%2B2026-04-23%2Bat%2B13_13_16-402x.png?expires=1779472800&amp;signature=2f4b5649a0d9b826183acf9dd22c8b2e9595d5d438db1fef8379eab037882aaa&amp;req=diMiE8t%2BmoZdUPMW3nq%2BgWSS2wZnd7jFUWQZc4shFVmysZjyjvvenrJb%2F9Xx%0AJVGKbJddawu2VgGE%2F1PPL1O3AGg%3D%0A" alt="Receipt printer printing a dynamic QR Order and Pay code with table information." width="350"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Dynamic QR supports both Pay Now and Pay Later flows.</i></p></li></ul><ul><li><p class="no-margin"><i>If the QR expires while the customer is still ordering, just print a new QR. Existing items in the cart are preserved.</i></p></li></ul><ul><li><p class="no-margin"><i>Dynamic QR codes cannot be cancelled before they expire. If the table is no longer in use, simply let it expire.</i></p></li></ul><ul><li><p class="no-margin"><i>If a customer wants to 'change tables' or 'split a table' mid-meal, change/split the table on POS first to retain the existing orders, then print a new QR for the new (or other) table.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_8a3d1320c5"><b>Optional: Enable Pax Count for Dine In</b></h2><p class="no-margin"></p>
<p class="no-margin">Pax count lets customers enter the 'number of diners' before they start adding items. This data flows into your POS table view and reports.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>This feature is only available on the 'New iOS POS'. See <a href="https://care.storehub.com/en/articles/6651494-how-to-migrate-to-the-new-ios-storehub-app" target="_blank" class="intercom-content-link">here</a> if you are still on the legacy iOS POS.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_5348ab4fba"><b>Confirm the Setting in BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Settings', then open 'Account', then open the 'F&amp;B' tab.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll to the 'General' section. The setting 'Enable Input Number of Pax in POS and QR Order and Pay' is auto-enabled when all the requirements (New iOS POS, QR Order and Pay enabled, Table Layout enabled) are met.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207730/b740696b142d9f4720a25d77f036/CleanShot-2B2025-04-17-2Bat-2B16_45_18-402x.png?expires=1779472800&amp;signature=5690071e76aa221c82ffab07be300679c45128db60a2fbb9a4877139da0c468e&amp;req=diMiE8t%2BmoZcWfMW3nq%2BgVw2JggSdyYOkwJPbEBr9erzwURUJBFEQQrv%2Fx8U%0A4OqJ4EMY0Zj3YHqQysEa3NM4XRs%3D%0A" alt="F&amp;B settings General section with Enable Input Number of Pax in POS and QR Order and Pay enabled."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Untick the box if you do not want customers to enter pax themselves. Your cashier can still enter pax via Table Layout on the POS.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_675fc61b8f"><b>Customer Flow with Pax Count</b></h3><p class="no-margin"></p>
<p class="no-margin">1. Customer scans the table QR.</p><p class="no-margin"></p>
<p class="no-margin">2. The Beep app prompts the customer to enter the 'number of pax'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355207732/1c149a7d980e4914e90bbef604df/CleanShot-2B2025-04-17-2Bat-2B16_41_08-402x.png?expires=1779472800&amp;signature=805932f61ee1cc0feec4693c93ae5bbbb6a18945b77dadc74039580113b24e73&amp;req=diMiE8t%2BmoZcW%2FMW3nq%2Bgc9C3AVOczFiIGR%2FHM%2BL7lJBDHUczthXnUJAGejt%0AS8Gz7NPcabXj5nxS6nP1%2FAghOWQ%3D%0A" alt="Beep app prompting the customer to enter the number of pax after scanning a table QR." width="350"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Customer taps 'Start Ordering' and proceeds normally.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Pax count entered by customers is self-reported, so it can vary. For audit-grade pax data, use POS-side entry instead.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_28759dbe1f"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa; width: 227px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa;"><p class="no-margin"><b>What to do</b></p></td></tr><tr><td style="width: 227px;"><p class="no-margin">I added a table in BackOffice, but it does not show in the POS Table Layout.</p></td><td><p class="no-margin">BackOffice Tables and POS Table Layout are managed separately. Update the POS Table Layout by referring to this <a href="https://care.storehub.com/en/articles/5726857-how-to-set-up-and-use-table-layout-on-pos" target="_blank" class="intercom-content-link">article</a>.</p></td></tr><tr><td style="width: 227px;"><p class="no-margin">I cannot print a dynamic QR.</p></td><td><p class="no-margin">Check the receipt printer is connected and powered on. The Print Ordering QR button is only visible when Table Layout is enabled on the POS.</p></td></tr><tr><td style="width: 227px;"><p class="no-margin">Customer scanned a static QR after the order was already paid - what happens?</p></td><td><p class="no-margin">They will see a fresh menu and can place a 'new' order on the same table. Existing closed orders are not affected.</p></td></tr><tr><td style="width: 227px;"><p class="no-margin">Pax count prompt does not appear for the customer.</p></td><td><p class="no-margin">Confirm: New iOS POS is in use, QR Order and Pay is enabled, Table Layout is enabled, and the 'Enable Input Number of Pax' box is ticked in 'F&amp;B General'.</p></td></tr><tr><td style="width: 227px;"><p class="no-margin">I want to find a customer's QR order URL (for refund or support).</p></td><td><p class="no-margin">In the BackOffice 'Online Orders' page, open the order and copy the order detail link from the address bar. Share this with the customer or StoreHub Support.</p></td></tr><tr><td style="width: 227px;"><p class="no-margin">Static QR sticker is damaged or missing.</p></td><td><p class="no-margin">Submit a new request via ''Store Settings', then 'New Request'', or contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> for a replacement.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_85583f6c6a"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. What is the difference between Static and Dynamic QR codes?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Static codes stay on the table; dynamic codes expire after the window you set. See the comparison table in this article for a full side by side list.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I use both Static and Dynamic QR on the same table?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. This is also covered in the pink Note near the top of the article.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. What is the minimum and maximum validity for a dynamic QR?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Minimum 1 hour, no maximum. We recommend keeping it short (2-4 hours) to reduce prank or unauthorized orders.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can I cancel a printed dynamic QR before it expires?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Dynamic QRs run their full validity. If the table is no longer in use, simply let it expire.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Do I need to set up tables for Takeaway?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Takeaway uses a single shared QR. Tables are only needed for Dine In.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. What happens if a customer wants to change tables mid-meal?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Change the table on the POS (Table Layout) first to preserve the existing order, then print a new dynamic QR for the new table. The same applies to splitting a table.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">contact support</a> for further assistance.</p><p class="no-margin"></p>
```
