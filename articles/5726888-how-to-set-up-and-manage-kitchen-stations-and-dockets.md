# How to Set Up and Manage Kitchen Stations and Dockets

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726888` |
| Public URL | https://care.storehub.com/en/articles/5726888-how-to-set-up-and-manage-kitchen-stations-and-dockets |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:26 UTC |
| Last updated in Intercom | 2026-03-11 05:43 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **608** |
| Share of all FIN citations | 1.90% |
| Resolution rate (FIN resolved on own) | **60.9%** |
| Routing rate (FIN routed to human) | 19.1% |
| Abandon rate (customer abandoned) | 1.0% |
| Resolved count | 370 |
| Routed count | 116 |
| Abandoned count | 6 |
| Rated by customer | 84 convs |
| Average rating | 4.36 / 5 |
| Bad ratings (1-2) | 4 |
| Good ratings (4-5) | 72 |
| Avg FIN messages per conv | 12.9 |
| Avg customer messages per conv | 9.2 |
| First cited | 2025-11-20 03:10 UTC |
| Last cited | 2026-05-20 08:30 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants running an F&amp;B business who need to route orders to the right kitchen or bar printers and customise how kitchen dockets are printed.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_08f1e48085"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090096/d7b5a7060f2742a19959e816731c/asynccode?expires=1779472800&amp;signature=5a4674380354722f11a1cc713e302807a07fb3de5c0bbae7171dd97ae1655f1f&amp;req=diEkFcl3nYFWX%2FMW3nq%2BgUATMFUMEnHbd%2Byk3X1hH3YgBRJVzrB282MktiAl%0AQyluEhjtth57E9hmrBWe07YVr3Q%3D%0A" width="656" height="408" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">Kitchen stations let you send orders to different printers based on what was ordered. For example, food orders go to the kitchen printer and drink orders go to the bar printer. </p><p class="no-margin"></p>
<p class="no-margin">This article covers everything you need to set up and manage your kitchen printing: creating kitchen stations, assigning them to products, connecting printers on your POS register, customising docket format and layout, setting up order summary printing, and printing multiple dockets per product (e.g. beer tokens).</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_149b1c0897"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">You must have access to your StoreHub BackOffice.</p></li></ul><ul><li><p class="no-margin">Your kitchen and bar printers must be physically connected and powered on. See this <a href="https://care.storehub.com/en/articles/5727001-how-to-set-up-your-storehub-printer" target="_blank" class="intercom-content-link">article</a> for more details.</p></li></ul><ul><li><p class="no-margin">Your products must already be created in BackOffice. See this <a href="https://care.storehub.com/en/articles/5726791-how-to-manage-your-products" target="_blank" class="intercom-content-link">article</a> for more details.</p></li></ul><ul><li><p class="no-margin">For multiple docket printing (tokens), your POS app must be version 1.43.0 or above.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5405cf0834"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_9e439b30d3"><b>Add a Kitchen Station</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Settings</a>', then tap the '<a href="https://redirect.storehubhq.com/settings/account#f-and-b-general" target="_blank" class="intercom-content-link">F&amp;B tab</a>'.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll down to the '<a href="https://redirect.storehubhq.com/settings/account#kitchen-stations" target="_blank" class="intercom-content-link">Kitchen Stations</a>' section.</p><p class="no-margin"></p>
<p class="no-margin">3. Enter the name of your printer station in the corresponding column.</p><p class="no-margin"></p>
<p class="no-margin">4. In the 'Default Kitchen Station' section, select the station that should be automatically assigned to all your products.</p><p class="no-margin"></p>
<p class="no-margin">5. Tap 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090047/a6d5d68c67361dc28e01f1b8787b/asynccode?expires=1779472800&amp;signature=438e9fde2e8bcec92c995c141cc2b53b032ae78631a3d67fada69af62d155d85&amp;req=diEkFcl3nYFbXvMW3nq%2BgSaxwa8LT3RP8M%2FKqCnBF3j2FOmyeSYv8PB%2FbHci%0A50dHvc7ocYpor2Hm0GLzAKPBMWU%3D%0A" alt="F&amp;B settings page showing the Kitchen Stations section with station name fields, Default Kitchen Station dropdown, and Save button" width="1840" height="1142" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>Avoid using special characters in station names.</i></p></li></ul><ul><li><p class="no-margin"><i>Do not name a kitchen station 'Receipt', as this will affect your receipt printer settings.</i></p></li></ul><ul><li><p class="no-margin"><i>Use a name that matches the station's purpose, e.g. 'Kitchen', 'Bar', 'Drinks', 'Grill'.</i></p></li></ul><ul><li><p class="no-margin"><i>To add a new station, type the station name in the field and press Enter.</i></p></li></ul><ul><li><p class="no-margin"><i>To remove a station, click the 'x' next to the station name.</i></p></li></ul><ul><li><p class="no-margin"><i>After removing a station, reassign any products that were using it to another station, then sync your POS.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_b1c62c0ccd"><b>Assign a Kitchen Station to a Product</b></h2><p class="no-margin"></p>
<p class="no-margin">If you have multiple kitchen stations (e.g. Kitchen and Bar), you can assign specific products to different stations so their orders print on the correct printer.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products' and select the product you want to assign.</p><p class="no-margin"></p>
<p class="no-margin">2. On the product page, scroll to the 'Kitchen Station' section.</p><p class="no-margin"></p>
<p class="no-margin">3. Tap the current station name and select the correct station for this product.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090054/06a83535f26260374f3a467927e9/asynccode?expires=1779472800&amp;signature=f3b2210331b0899c67f2dab71190d6f99878eeae71ff5d9a3623e9e50626947c&amp;req=diEkFcl3nYFaXfMW3nq%2BgT2fxuQVXNqoiGCo2R3wmHzoVGczkQMUYDn3Cd5w%0A%2F0ipmq6aJZ%2FLzR7SZBfcuM1FnCo%3D%0A" alt="Product edit page showing the Kitchen Station dropdown with available stations and the Save button." width="1796" height="680" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save'.</p><p class="no-margin"></p>
<p class="no-margin">5. Sync your POS to apply the changes.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you set a default kitchen station, all products automatically use that station. You only need to change the station here for products that should go to a different printer.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_3e721e9c95"><b>Connect Kitchen Printers to Your POS Register</b></h2><p class="no-margin"></p>
<p class="no-margin">After setting up kitchen stations in BackOffice, you need to connect the printers on your POS register so orders print correctly.</p><p class="no-margin"></p>
<p class="no-margin">1. On your POS register, sync your settings to pull the latest changes from BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">2. Go to 'Settings', then tap 'Printer'.</p><p class="no-margin"></p>
<p class="no-margin">3. Tap 'Search Printers' to find available printers.</p><p class="no-margin"></p>
<p class="no-margin">4. Tap on the printer you want to configure. Toggle on the kitchen station tasks you want this printer to handle.</p><p class="no-margin"></p>
<p class="no-margin">5. Go back to the previous page and toggle on 'Always Print Receipt'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090123/493ba13262adab184ecc8bc936b8/asynccode?expires=1779472800&amp;signature=d59fc14842497742727d4ff420d3b2830dc48df31ac11cbc7d4669b81e593e2c&amp;req=diEkFcl3nYBdWvMW3nq%2BgW6gZF8n%2BRZh9NjHgVulnngCf7zZbvNYuEJ6vg9w%0APo0hmA9m7w6K9vWDY1U%2B1atpPfw%3D%0A" alt="GIF of POS register showing the process of syncing settings, searching for printers, toggling kitchen station tasks, and enabling Always Print Receipt." width="800" height="602" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><ul><li><p class="no-margin"><i>Toggle on 'Receipt' and 'Kitchen' on your first printer to print receipts and food orders.</i></p></li></ul><ul><li><p class="no-margin"><i>Toggle on 'Bar' on your second printer to print drink orders.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">6. To test, create a new transaction by adding products that have kitchen stations assigned. The kitchen dockets should print on the correct printers.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_33f13823db"><b>Set Up Order Summary Printing</b></h2><p class="no-margin"></p>
<p class="no-margin">The order summary feature prints a consolidated list of all items in an order for kitchen preparation stations or receipt printers.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Settings</a>', then tap the '<a href="https://redirect.storehubhq.com/settings/account#f-and-b-general" target="_blank" class="intercom-content-link">F&amp;B tab</a>'.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll down to the '<a href="https://redirect.storehubhq.com/settings/account#kitchen-stations" target="_blank" class="intercom-content-link">Kitchen Stations</a>' section.</p><p class="no-margin"></p>
<p class="no-margin">3. Under 'Print Order Summary To', select the printer you want to send the order summary to (e.g. 'Receipt Printer', 'Kitchen', or 'Drinks'). To disable order summaries, select 'None'.</p><p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save'.</p><p class="no-margin"></p>
<p class="no-margin">5. Sync your POS to apply the changes.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090109/5037614478a5881196809c20f711/asynccode?expires=1779472800&amp;signature=076638fa5112d025fd64e870103901ac1b8cac7ea70373e722beac82359c7ec5&amp;req=diEkFcl3nYBfUPMW3nq%2BgbLISSy1tQKkNy4wbqPF8Ol8IypKc5FxBBUt1eJl%0Av71yYh1VFaP2qcmMyTKJu0rQbQ8%3D%0A" alt="F&amp;B settings showing the Print Order Summary To dropdown in the Kitchen Stations section and the Save button." width="1844" height="1158" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_4b13c83408"><b>Customise Kitchen Docket Format</b></h2><p class="no-margin"></p>
<p class="no-margin">You can change how orders appear on your kitchen dockets to match how your kitchen works.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_157977f4c9"><b>Choose the Kitchen Order Format</b></h3><p class="no-margin"></p>
<p class="no-margin">This controls whether all items print on one docket or each item prints on its own docket.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Settings</a>', then tap the '<a href="https://redirect.storehubhq.com/settings/account#f-and-b-general" target="_blank" class="intercom-content-link">F&amp;B tab</a>'.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll down to the '<a href="https://redirect.storehubhq.com/settings/account#kitchen-stations" target="_blank" class="intercom-content-link">Kitchen Stations</a>' section. Under 'Kitchen Order Format', select one of the following:</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Options</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>What it means</b></p></td></tr><tr><td><p class="no-margin">All items in one sheet</p></td><td><p class="no-margin">All items from the order are printed on a single docket.</p></td></tr><tr><td><p class="no-margin">One item per sheet</p></td><td><p class="no-margin">Each item prints on its own separate docket.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin">3. Tap 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090052/44a679b82ec6313f078c59ef6e7e/asynccode?expires=1779472800&amp;signature=e125b9d6f481c60d34dfc939991e7029d47b772fd97e7e48b4b6be4a693b76f1&amp;req=diEkFcl3nYFaW%2FMW3nq%2Bgd0wGKsNjRrTGJjST76%2Be20lKpy8YzUh4Xgft%2Fhl%0Aejd7Gj1JuX%2Bx03YhboQGzEOtWsI%3D%0A" alt="F&amp;B settings showing the Kitchen Order Format setting with the two format options and Save button." width="1842" height="1158" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Printing one item per sheet is useful if your kitchen separates orders by cooking station or method, so each station gets only the items they need to prepare.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_7449f0cd24"><b>Set the Variant Layout</b></h3><p class="no-margin"></p>
<p class="no-margin">This controls how product variants (e.g. size, add-ons) appear on the kitchen docket.</p><p class="no-margin"></p>
<p class="no-margin">1. On your POS register, go to 'Settings', then tap 'Printer'.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Kitchen Docket Variant Layout' and select one of the following:</p><p class="no-margin"></p>
<p class="no-margin">i. Single Line: variants appear on the same line as the item.</p><p class="no-margin"></p>
<p class="no-margin">ii. Multiple Lines: each variant appears on its own line.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090081/e1a163bf13765aa171bc5671c14b/asynccode?expires=1779472800&amp;signature=c92fad0c2ac51540db70cdef76d533f43be54a7ca8224d24e0fd9d5445c67535&amp;req=diEkFcl3nYFXWPMW3nq%2BgV8ANnqXpHsXDRn1HOuz57QbRJj434OZfqWadDWb%0AfxC1zgOPlti8dLoJ%2F0VT23zZVGk%3D%0A" alt="POS Printer settings showing the Kitchen Docket Variant Layout setting with Single Line and Multiple Lines options." width="1946" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Multiple Lines is useful for complex menus with many variants, making it easier for kitchen staff to read each modifier clearly.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_a536b0bcfc"><b>Group or Ungroup Multiple Items</b></h3><p class="no-margin"></p>
<p class="no-margin">This controls whether multiple orders of the same item are grouped on one line or printed separately.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Settings</a>', then tap the '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">General tab</a>'.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll down to the 'Group Multiples of The Same Item' section. Select one of the following:</p><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 177px;"><p class="no-margin"><b>Option</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>What it means</b></p></td></tr><tr><td style="width: 177px;"><p class="no-margin">Group</p></td><td><p class="no-margin">Multiple orders of the same item are combined into one line (e.g. "3x Nasi Lemak").</p></td></tr><tr><td style="width: 177px;"><p class="no-margin">Ungroup</p></td><td><p class="no-margin">Each order prints as a separate entry (e.g. "Nasi Lemak" appears three times).</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin">3. Tap 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090077/8a124e1821cb22b2f70d2c13d912/asynccode?expires=1779472800&amp;signature=eef4f8dcbae95902ebd52faf7b61a5a63df311c12e68ab30a270d790f7d2ddc6&amp;req=diEkFcl3nYFYXvMW3nq%2BgUBRmwOqHoiirMCAXLWS4b55YYtwWh89unpg9vWJ%0AFo2H5CUaHnFnDtIar7t8r7BnD%2Fc%3D%0A" alt="General settings showing the Group Multiples of The Same Item setting with Group and Ungroup options and Save button." width="2314" height="1478" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_0f8cff33b8"><b>Set Up Multiple Docket Printing (Tokens)</b></h2><p class="no-margin"></p>
<p class="no-margin">You can print multiple dockets for a single product. This is useful for items like beer sets, where each docket acts as a token for the customer to redeem one portion at a time.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>This feature requires POS version 1.43.0 or above.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products' and select the product you want to set up (or tap 'Add Product' to create a new one).</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll down to the 'Kitchen Printer' section. Select the printer that will print the dockets for this product.</p><p class="no-margin"></p>
<p class="no-margin">3. Tick the 'Print Additional Kitchen Docket' checkbox.</p><p class="no-margin"></p>
<p class="no-margin">4. Enter the number of dockets to print for this product. The minimum value is 1.</p><p class="no-margin"></p>
<p class="no-margin">5. Select a 'Docket Expiry' option:</p><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 210px;"><p class="no-margin"><b>Option</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>What it means</b></p></td></tr><tr><td style="width: 210px;"><p class="no-margin">No Expiry</p></td><td><p class="no-margin">The customer can redeem the docket at any time.</p></td></tr><tr><td style="width: 210px;"><p class="no-margin">Same as printed date</p></td><td><p class="no-margin">The docket expires on the same day it was printed.</p></td></tr><tr><td style="width: 210px;"><p class="no-margin">Customised period</p></td><td><p class="no-margin">The docket expires after a set number of days (e.g. if set to 10 days and printed on 1 June, it expires on 11 June).</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin">6. Scroll to the bottom and tap 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090079/f36b3f22a03e55eac83ff5498d97/asynccode?expires=1779472800&amp;signature=f64b77b5f005e7ff00bfd6e83d3325a8bebd6c31e385ba448267150bbc86d7d0&amp;req=diEkFcl3nYFYUPMW3nq%2BgXSWd1azu5yspnnbHOXUWpQxSB%2FByxL0Nqq2NAnp%0AC1nM%2B6NuwN%2Broh2%2FHtW%2FsG1JMvk%3D%0A" alt="GIF of Product page showing the Kitchen Printer section with Print Additional Kitchen Docket enabled, number of dockets entered, Docket Expiry options, and Save button." width="800" height="503" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you are using the XPrinter CP-Q3 receipt printer, do not print 40 or more dockets at one time. Print 20 dockets separately twice to avoid errors.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_e091a02f51"><b>What the Dockets Look Like</b></h3><p class="no-margin"></p>
<p class="no-margin">When an order is placed, the kitchen receives the standard kitchen docket, and the additional dockets are printed for the customer. Each docket includes:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090055/32ddf722428305bfc93b6408d053/asynccode?expires=1779472800&amp;signature=066a7fcbd650d58cd4d9f9629900070aaa4b175326ce0e307ba674f4606bbc48&amp;req=diEkFcl3nYFaXPMW3nq%2BgQq1O26KN4Gd6ZEVd3Z8BCLw69%2FY7au7skHIMnAL%0AHsbz3%2F4zy%2Fijsgg0ZFurQNNYKwA%3D%0A" alt="An example of what the printed docket looks like." width="400" height="291" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">Table number</p></li></ul><ul><li><p class="no-margin">Docket number in sequence (e.g. 1/5, 2/5, 3/5, 4/5, 5/5)</p></li></ul><ul><li><p class="no-margin">Date and time of the order</p></li></ul><ul><li><p class="no-margin">Employee or waiter's name</p></li></ul><ul><li><p class="no-margin">Product name</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If the customer orders via QR Order and Pay, a QR code will also be printed on the docket.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_7b6813dfb2"><b>Print the Same Docket on Multiple Printers</b></h2><p class="no-margin"></p>
<p class="no-margin">You can print the same kitchen docket on more than one printer at the same time. This is useful if you want both the kitchen and bar to receive a copy of the same order.</p><p class="no-margin"></p>
<p class="no-margin">1. On your POS register, go to 'Settings', then tap 'Printer'.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap on the first printer and toggle on the kitchen station you want it to print (e.g. 'Kitchen').</p><p class="no-margin"></p>
<p class="no-margin">3. Tap on the second printer and toggle on the same kitchen station (e.g. 'Kitchen').</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2133090132/129727373978b59dc60f798df475/asynccode?expires=1779472800&amp;signature=5422808aa3d96bd39d5000faf3d2efb7ae0fdf793a0efa7136e004ff8c782dfd&amp;req=diEkFcl3nYBcW%2FMW3nq%2Bgd9Qh7HBU8J0WwulZOfu9UJmQM%2FTM6Tk6W0VbLxK%0A75%2F%2Fi1baHYPR8UvZCYT3hiZW%2Bs4%3D%0A" alt="POS Printer settings showing two printers both with the Kitchen station toggle switched on." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. When a kitchen order comes in, the same docket will print on both printers.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_aa65a6c37c"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 228px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Order summary is not printing correctly</p></td><td><p class="no-margin">Check that 'Print Order Summary To' is assigned to the correct printer in BackOffice under 'Settings', 'F&amp;B' tab, 'Kitchen Stations' section. Tap 'Save' and sync your POS.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Duplicate order summaries are printing</p></td><td><p class="no-margin">Go to 'Settings', tap the 'F&amp;B' tab, scroll to the 'Kitchen Stations' section, and set 'Print Order Summary To' to a single designated printer or select 'None'. Tap 'Save' and sync your POS.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Some products are missing from kitchen dockets</p></td><td><p class="no-margin">The product may not be assigned to a kitchen station. In BackOffice, go to 'Products', edit the product, scroll to the 'Kitchen Station' section, and assign it to the correct station. Make sure 'Print Kitchen Docket' is enabled. Tap 'Save' and sync your POS.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Kitchen dockets are printing on the wrong printer</p></td><td><p class="no-margin">Check that the correct kitchen station is assigned to the product in BackOffice, and that the correct station is toggled on for the right printer in POS printer settings. Sync your POS after making changes.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Printer not found when searching on POS</p></td><td><p class="no-margin">Make sure the printer is powered on and connected to the same network as your POS device. See this <a href="https://care.storehub.com/en/articles/8001073-how-to-troubleshoot-common-storehub-printer-issues" target="_blank" class="intercom-content-link">article</a> for more help.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_8f036c4433"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. How many kitchen stations can I create?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>You can create multiple kitchen stations in BackOffice. The number of stations you need depends on how many printer areas you have in your store (e.g. Kitchen, Bar, Grill).</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Why are some products missing from my kitchen dockets?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>This usually happens when a product is not assigned to a kitchen station. In BackOffice, go to 'Products', edit the product, and assign it to the correct kitchen station. Tap 'Save' and sync your POS.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. How do I print a set menu across multiple kitchen and drink stations?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Create a new kitchen station (e.g. 'SET') in BackOffice under 'Settings', 'F&amp;B' tab, 'Kitchen Stations'. Assign this station to the set menu products, tap 'Save', and sync your POS. Then on your POS, go to printer settings and toggle on the 'SET' station for both your Kitchen and Drinks printers.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. What is the difference between "All items in one sheet" and "One item per sheet"?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>"All items in one sheet" prints every item from the order on a single docket. "One item per sheet" prints each item on its own separate docket. Use one item per sheet if your kitchen separates orders by cooking station or method.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Can I group multiple orders of the same item on one docket?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. In BackOffice, go to 'Settings', tap the 'General' tab, and set 'Group Multiples of The Same Item' to 'Group'. For example, 3 orders of Nasi Lemak will appear as "3x Nasi Lemak" on one line instead of three separate entries.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. What is the multiple docket (token) feature used for?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>It prints extra dockets for a single product, which act as tokens for customers. For example, if a customer orders a 5-mug beer set, 5 individual dockets are printed so they can redeem one mug at a time.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. What POS version do I need for multiple docket printing?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>You need POS version 1.43.0 or above.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>8. Can I print the same kitchen docket on two printers at the same time?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. On your POS register, go to printer settings and toggle on the same kitchen station for both printers. When an order comes in, the docket will print on both.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via live chat in your StoreHub app or email support@storehub.com.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b></p><p class="no-margin"><i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
