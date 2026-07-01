# How to Manage and Troubleshoot Multiple Register Sync (MRS)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `6803056` |
| Public URL | https://care.storehub.com/en/articles/6803056-how-to-manage-and-troubleshoot-multiple-register-sync-mrs |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-12-07 03:36 UTC |
| Last updated in Intercom | 2026-03-11 05:46 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **309** |
| Share of all FIN citations | 0.97% |
| Resolution rate (FIN resolved on own) | **59.9%** |
| Routing rate (FIN routed to human) | 26.5% |
| Abandon rate (customer abandoned) | 0.3% |
| Resolved count | 185 |
| Routed count | 82 |
| Abandoned count | 1 |
| Rated by customer | 37 convs |
| Average rating | 3.97 / 5 |
| Bad ratings (1-2) | 5 |
| Good ratings (4-5) | 30 |
| Avg FIN messages per conv | 14.3 |
| Avg customer messages per conv | 11.5 |
| First cited | 2025-11-23 09:14 UTC |
| Last cited | 2026-05-20 16:35 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants using Multiple Register Sync (MRS) who need to understand daily operations, monitor sync status, and resolve common issues.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_7467b480a5"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693503/74029c562dafe492036a9badf74a/asynccode?expires=1779472800&amp;signature=eb7114f12e13aced86168b089d77928003232a07d68488af35a3367e6e2544d4&amp;req=diAjEc93noRfWvMW3nq%2Bgb1ewTetTvfBwrIQA7E4%2BIRkSVC79e35%2Fo4Xxj1K%0AxgNckIdcd7djNQlpGvTVGQU%2B7LU%3D%0A" width="640" height="398" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This guide explains how to effectively use Multiple Register Sync (MRS) in your daily operations, including processing payments, managing existing orders, and understanding sync statuses. It also provides step-by-step solutions for common troubleshooting issues you might encounter with your MRS setup.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f9d284084f"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Multiple Register Sync (MRS) should already be set up in your BackOffice and on your POS devices. If not, please refer to this <a href="https://care.storehub.com/en/articles/8074257-how-to-understand-and-set-up-multiple-register-sync-mrs" target="_blank" class="intercom-content-link">article</a>.</p></li></ul><ul><li><p class="no-margin">You need access to your StoreHub POS app and BackOffice.</p></li></ul><ul><li><p class="no-margin">Ensure you have a stable internet connection.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_d40f6df42b"><b>Glossary</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin"><b>Local Server (Main Register)</b></p><p class="no-margin">Your primary POS device that acts as the central hub for syncing orders and typically handles checkouts.</p></li></ul><ul><li><p class="no-margin"><b>Client Register (Ordering Register)</b></p><p class="no-margin">Additional POS devices connected to your 'Local Server', primarily used for taking orders. They can also process payments if enabled and updated.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_a2a75fae7a"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_ce882cf2f5"><b>Process Payments with Multiple Register Sync (MRS)</b></h2><p class="no-margin"></p>
<p class="no-margin">How you process payments depends on the settings you chose in your BackOffice during MRS setup.</p><p class="no-margin"></p>
<p class="no-margin"><b>1. If set to 'Local Server Only':</b></p><ul><li><p class="no-margin">You can only complete payments on your main 'Local Server' register.</p></li></ul><ul><li><p class="no-margin">'Ordering Registers' (Client Registers) can create orders and save them as open orders, but the final payment must be handled at the 'Local Server'.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047699636/a2a8abb15a1c623aa61952978c0c/asynccode?expires=1779472800&amp;signature=2ecddcd0db53f7e66d491854c620c64397eea168bbbffd5e727e76430d521051&amp;req=diAjEc93lIdcX%2FMW3nq%2BgVqNJ7mBADQUB7ngKgRRiyqaMm4hWANiFRxUJqA%2F%0A4Q7hpvQD5o%2FCp091vQpiyHJGJbA%3D%0A" alt="Client Register showing an order saved, and the Local Server showing the same order ready for payment." width="1688" height="1252" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>2. If set to 'Local Server and Client Registers':</b></p><ul><li><p class="no-margin">Any connected register (Local Server or Client) with an up-to-date app can process payments, cancellations, and refunds.</p></li></ul><ul><li><p class="no-margin"><b>Create and Pay for New Orders</b></p><p class="no-margin">Take a customer's order and process the payment immediately, directly from any supported register.</p></li></ul><ul><li><p class="no-margin"><b>Checkout Existing Orders</b></p><p class="no-margin">Select a previously saved order (for example, a customer's bill for a table) and complete the payment from any supported register.</p></li></ul><ul><li><p class="no-margin"><b>Cancel or Refund Orders</b></p><p class="no-margin">Cancel or refund orders from any supported Client Register. An internet connection is required for these actions on a Client Register.</p></li></ul><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_024c08c53d"><b>Handle Orders Created Before Enabling MRS</b></h2><p class="no-margin"></p>
<p class="no-margin">When you first turn on MRS, any open orders that existed <i>before</i> MRS was activated will not automatically sync.</p><p class="no-margin"></p>
<p class="no-margin">1. It is recommended to enable Multiple Register Sync outside of your business hours to avoid issues with existing orders.</p><p class="no-margin"></p>
<p class="no-margin">2. If there are historical open orders when you set up a Local Server, these orders will be marked with a small 'red dot' next to them.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693515/b2a64f029ca0092da29f706c6c11/asynccode?expires=1779472800&amp;signature=d6b44ff7bac6783f44b9a0bd1e409b5eade7b73beaf10fad003074f2ff8a8b3a&amp;req=diAjEc93noReXPMW3nq%2BgY%2BBYQuhq0YOffXxFDefhHPHvLWX6UpYzzKD0x6E%0AnAf2EQTPVWz4B9TIoN4axBsMAAI%3D%0A" alt="StoreHub POS app " open orders page displaying an order with a red dot indicating it was created before mrs enabled. width="2376" height="622" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap on these open orders to complete the transaction.</p><p class="no-margin"></p>
<p class="no-margin">4. If any changes are made to these historical open orders, they will then sync to the Local Server, and the red dot will no longer appear.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_94bdd6b73c"><b>Understand Sync Statuses</b></h2><p class="no-margin"></p>
<p class="no-margin">Your registers use colored dots to show their sync status. Here's what each color means:</p><p class="no-margin"></p>
<p class="no-margin"><b>1. Grey dot</b></p><p class="no-margin"></p>
<p class="no-margin">This is the default status after you enable MRS in the BackOffice, but before you have set up a Local Server on any register.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693564/04f461c1c75c71c37c8e41548969/asynccode?expires=1779472800&amp;signature=848cc84efd8879fe4cb9efd53a45644a967c9048295fbb35644cf38825ac2669&amp;req=diAjEc93noRZXfMW3nq%2BgVnggDVJumwU0VniHO01AD%2FA1PfNcHCKf7P%2BG4Iz%0Avg3%2FJRdFKDVM8lexz6CqZMMEdzY%3D%0A" alt="StoreHub POS app displaying a grey sync status dot." width="2380" height="1266" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>2. Yellow/Orange dot</b></p><p class="no-margin"></p>
<p class="no-margin">This means a Client Register has lost its connection to the Local Server. Orders might not be syncing correctly.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693520/ac989b43b4e31d1c4094a520f1b7/asynccode?expires=1779472800&amp;signature=241f54c793459927db358b9333d28f8185c2b2bd71df3021f4574151e548e7e0&amp;req=diAjEc93noRdWfMW3nq%2BgarBroDPCUt%2FgeR6wgWE1p%2FcTpFYiuuji9aPPhvM%0ABk1b%2FiyLeDSmdyZjhQQOjHaA%2B%2FM%3D%0A" alt="StoreHub POS app displaying a yellow or orange sync status dot." width="2378" height="1262" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>3. Green dot</b></p><p class="no-margin"></p>
<p class="no-margin">Your register is connected successfully to the Local Server, and orders are syncing.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693563/9823f1c574d6b62703e5f186229f/asynccode?expires=1779472800&amp;signature=2811ca1af2aa6315190eac2eb3dd3daf9d01a87164b47e1ab0896025cacf4ee0&amp;req=diAjEc93noRZWvMW3nq%2BgSdbYH1%2FSe%2B4syWO7i12L5t2MXdtaD%2FCoDanyGZh%0AopL9DlQDcgAuLsbgVNIQPtDR0IE%3D%0A" alt="StoreHub POS app displaying a green sync status dot." width="2380" height="1270" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>4. Red dot</b></p><p class="no-margin"></p>
<p class="no-margin">Multiple Register Sync is facing a 'cluster error'. This means there's a serious issue with how your registers are communicating, and you'll likely need to troubleshoot.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693499/6d0ae1d9db4602a408b85d86b1a4/asynccode?expires=1779472800&amp;signature=ab944721818fe975410a98e5ebec1230498b7a870607088856eeff2f5a2c1f9c&amp;req=diAjEc93noVWUPMW3nq%2BgS9%2BxaEDkagMhUmdjmN4f4JhyV%2FzTKnQx3cqFaQl%0AlPSiVQFW%2BXLRwaGMvaGmISuS8zE%3D%0A" alt="StoreHub POS app displaying a red sync status dot." width="2380" height="1262" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_959c13310d"><b>Identify Your Registers</b></h2><p class="no-margin"></p>
<p class="no-margin">You can see details about your registers in different parts of the POS app.</p><p class="no-margin"></p>
<p class="no-margin">1. Register details will be displayed on the 'Product Layout/Take Order' page, 'Open Order' page, and 'Table Layout' page (e.g., 'Client - 1 (7)' means your Register ID is 1).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693527/765975d733124823765ef4b548cf/asynccode?expires=1779472800&amp;signature=963322d2e5f870b075b960008c82ffa42c23130e1cae5f24387c2b9e963ece43&amp;req=diAjEc93noRdXvMW3nq%2BgfrNnI9wMaUb0bhZtnV%2BSDg%2BZwGmno1eTmK2K7DB%0AlGZkhZklVS1UU8%2F%2F1Ct4luug4d4%3D%0A" alt="StoreHub POS app " product layout page showing the register identifier at top. width="2062" height="624" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. The 'Sync button' on the 'Open Order' and 'Table Layout' pages allows a Client Register to manually get the latest orders from the Local Server.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693525/72cf9ea9e2c5e29b97b430083531/asynccode?expires=1779472800&amp;signature=60a203a75c617df3b3c7f261284fcf16f531e8cacf3de21c777686c8e231fe35&amp;req=diAjEc93noRdXPMW3nq%2BgccQCkt4Nt9jSZrAJFVZ2Kh03U2aWY9LAjVsQF0m%0AZFRz7CEzHdRQ3luMhiyn3mLB5X0%3D%0A" alt="StoreHub POS app " open order page with the button highlighted. width="2382" height="502" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. In the 'Multiple Register Sync (MRS)' settings, each register will show its details:</p><p class="no-margin"></p>
<p class="no-margin">(1) Connectivity Status (e.g., Connected, Disconnected)</p><p class="no-margin"></p>
<p class="no-margin">(2) Register Name (as set in BackOffice)</p><p class="no-margin"></p>
<p class="no-margin">(3) Register ID (as set in BackOffice)</p><p class="no-margin"></p>
<p class="no-margin">(4) IP Address</p><p class="no-margin"></p>
<p class="no-margin">(5) Data Version</p><p class="no-margin"></p>
<p class="no-margin">(6) Last Updated Timestamp</p><p class="no-margin"></p>
<p class="no-margin">(7) The Local Server will be able to view its own identifiers as well as those of all connected Client Registers.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047709799/27ce561217792d42e6920992c1d3/asynccode?expires=1779472800&amp;signature=a008bbb1e930bc073d3bd2ab2010c4d80ea58aa6e0e01be1bfb1bbe32cec0ee5&amp;req=diAjEc5%2BlIZWUPMW3nq%2BgfVGrRZhNP04fuR%2BWkw1Dua0NoBo9erebN3ocsN0%0AT3cxbnzHYL%2BSU5oSY63jKx7BrD4%3D%0A" alt="StoreHub POS app " multiple register sync settings page displaying a list of registers with their connectivity status name id ip address data version and last updated timestamp. width="1952" height="1444" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_53343fc72f"><b>Manage Orders Edited on Multiple Registers</b></h2><p class="no-margin"></p>
<p class="no-margin">When multiple cashiers are working on orders, it's possible for two people to try and edit the same order at the same time. Here's how MRS handles this:</p><p class="no-margin"></p>
<p class="no-margin">1. If an order is being edited on multiple registers, you will receive a notification: 'This order was updated by another register.'</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693536/57d382412a529ce7738177646eee/asynccode?expires=1779472800&amp;signature=97ac17c44d39403ec323696f5b879a3079dac46445455d997443104e96342418&amp;req=diAjEc93noRcX%2FMW3nq%2BgUJY%2FXU7P%2BfwFIRvhvJT%2BpZWdP6Qydc21NAj0xVu%0AE9wlycpTjzUzfwARSon3czsBPnk%3D%0A" alt="StoreHub POS app displaying a pop-up notification: " this order was updated by another register. width="2378" height="1078" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Once an order is checked out (paid for), it can no longer be modified by any register.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693497/eb39067bc2b8f378771b69f6fcd8/asynccode?expires=1779472800&amp;signature=cdffe73f7619fef76940abcaaee0a4402d60c0bb0dc0309bb37667b820482364&amp;req=diAjEc93noVWXvMW3nq%2BgUeBHce3riuoo3wGO8emxXU%2BaJmSy0rLGUvnY84P%0ApeArrh4z8tfaaFKL8lvvCpacIH0%3D%0A" alt="StoreHub POS app showing a completed order that is now locked and cannot be edited." width="2376" height="974" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. If an order is deleted from a different register, the order will be removed from all registers and can’t be edited anymore.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047693538/2568ba515eff0d0b6478e644c0ca/asynccode?expires=1779472800&amp;signature=8d2d63fec52f9529dde293ea235b166f46871be83b680ec777e13f01c610b610&amp;req=diAjEc93noRcUfMW3nq%2BgS3Bv%2B9hyee91AIt9sVRcZNYqsftabHtFPmbCDOv%0Aww7Jbt4T9y6gwLClHJxI8BQWrPY%3D%0A" alt="StoreHub POS app displaying a notification that an order has been deleted." width="2376" height="1044" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. If an order is moved to a different table or section from one register, it will be moved successfully without any issues, and the change will sync across all registers.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_cc1004f1ff"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 241px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Client Register Shows 'Checkout Unsupported'</p><ul><li><p class="no-margin">The Client Register is running an older version of the StoreHub POS app that does not support processing payments.</p></li></ul></td><td><p class="no-margin">On the affected device, go to the 'App Store' (for iPad) or follow the in-app prompts (for Android) to update the StoreHub POS app to the latest version required. Once updated, the warning will disappear from the Local Server's display, and the Client Register will be able to process payments.</p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Order Information Not Synchronised Across iPads</p></td><td><p class="no-margin">Solution 1: Loss of Connection</p><ul><li><p class="no-margin">Ensure both Local and Client Server registers are connected to the same network. Tap on 'Sync' on the 'Open Orders/Table Layout' section.</p></li></ul><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725430/e5323f0843e607bdf6ae8c3e432d/asynccode?expires=1779472800&amp;signature=1f6fc74462bfea974142ffddecbfa026879b8e0d29f1f5bb78d93ea94154021f&amp;req=diAjEc58mIVcWfMW3nq%2BgSqlfcuUcM5KkNha8w6zMEGodtbvdlB8p1DVVdwg%0AUJttkQOizwapmgvXzpkO36WDWWI%3D%0A" alt="Tapping the Sync button on the Table Layout screen" width="1996" height="1470" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">Solution 2: Missing Orders</p><ul><li><p class="no-margin">Tap 'Sync' on the 'Open Orders' section, then force quit and reopen the app.</p></li></ul></td></tr><tr><td style="width: 241px;"><p class="no-margin">Local Network Not Detected</p></td><td><p class="no-margin">1. If you are not connecting your POS via an Ethernet cable, ensure WiFi is switched on.</p><p class="no-margin"></p>
<p class="no-margin"><b><i>Note: </i></b><i>If you are using StoreHub router, look up the StoreHub WiFi name or look for your own service provided.</i></p><p class="no-margin"></p>
<p class="no-margin">2. Check that the Local Server is connected to the correct network (either via an Ethernet cable or WiFi connection).</p><p class="no-margin"></p>
<p class="no-margin"><b><i>Note: </i></b><i>LAN connection is only available for Android Registers.</i></p><p class="no-margin"></p>
<p class="no-margin">3. Ensure the Cashier and Ordering Registers are on the same WiFi network and the StoreHub POS App remains open.</p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Switch Main Registers</p></td><td><p class="no-margin">Use this feature when you want to change which device acts as your primary Main Register.</p><p class="no-margin"></p>
<p class="no-margin">1. On an Ordering Register, go to the 'StoreHub POS App Settings' and tap 'Multiple Register Sync'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725495/afb0a99c5e14b74dedbe55710291/asynccode?expires=1779472800&amp;signature=17cd7472d35d0485e005e990aa70b0dfefc7384584edeb03d8cbbce664051633&amp;req=diAjEc58mIVWXPMW3nq%2Bgaf1UvkDk1VDza8qE7ay%2FzgGf%2B7zyJT81yOh%2BQFj%0Ak0tqhITLhLdF%2Bno7O7Bkq%2FW47EU%3D%0A" alt="StoreHub POS app Multiple Register Sync settings page on a Client Register" width="1950" height="1440" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Change This Register As Local Server'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725550/db21b3aa0d901b478f74a5e5ad8a/asynccode?expires=1779472800&amp;signature=c8660310e66f7c0a9b94ec6b54b221a5da13bdbfbef966d7b88557d3c70c67ef&amp;req=diAjEc58mIRaWfMW3nq%2BgXjoRGD0rBfvX%2B5QOjSbDtvt4Lof71H3RnPTTbu%2B%0Ag3vgDlLKGsS81KzpVQqF48lto60%3D%0A" alt="Tapping the Change This Register As Local Server button" width="1950" height="1440" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><b><i>Note: </i></b><i>Ensure that the Ordering Register is currently connected to the previous Main Register before you begin.</i></p><p class="no-margin"></p>
<p class="no-margin">3. A prompt will appear to confirm the Main Register switch; tap 'Set As Local Server' to confirm.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725592/cbbb72f9b426faad33b713a0f127/asynccode?expires=1779472800&amp;signature=e3517ef0d085528bf48756b63f83b5c02846cbd8764fcd8bb26ad2f80a2592e0&amp;req=diAjEc58mIRWW%2FMW3nq%2BgU54XSZ5DmdkVrQ9j5S5uJkDtVcW%2BIJZqV9cZ00Y%0AiaR83D1LVNocPuG8%2F3ue0Od5ouM%3D%0A" alt="Pop-up confirmation asking to Set As Local Server" width="1952" height="1440" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">4. Over on your original Main Register, a prompt will appear asking you to approve the switching process; tap 'Yes, Approve' to complete the switch.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725629/f87ffff26c563c85dd34875731bb/asynccode?expires=1779472800&amp;signature=37cb0bcf7ab6b5892a40240a63174b435c599e9c32947a0b3178eeae90faf368&amp;req=diAjEc58mIddUPMW3nq%2BgX4Anfyov1J8z2sHv4opFnbRVQvvEbCUQJwdx4aW%0APei%2F8xaylKrVb1N5Vej%2Be0yi34Y%3D%0A" alt="Original Main Register displaying a prompt to Yes, Approve the switch" width="1952" height="1442" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><b><i>Note: </i></b><i>If no action is taken on the original register, the authorisation will be automatically accepted after 3 minutes.</i></p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Multiple Local Servers Detected</p><ul><li><p class="no-margin">This error occurs when more than one register is set as the main server, causing a data conflict. To fix this without losing data, you must designate the register with the most recent information as the one true Local Server.</p></li></ul></td><td><p class="no-margin">Identify the register with the highest 'Data Version' number by navigating to the 'Multiple Register Sync (MRS)' settings page on each register. On the register with the highest number, tap 'Set This Register As Local Server'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725665/417bc6f91f8687413379f37e3667/asynccode?expires=1779472800&amp;signature=e507cc13516494f947f54be0b83f8cc4c64b6dc57f69a4fd2c7b44ee6d976832&amp;req=diAjEc58mIdZXPMW3nq%2BgSeg6SFGqm%2FtFXwYPD2qXBL%2FG%2ByHZ1GUbzoC3QBS%0AHR9BbIwqD1ivQOcWYDRHYPH9uog%3D%0A" alt="StoreHub POS app displaying a Multiple Local Servers Detected error message." width="2026" height="1008" style="height: auto;"></div></td></tr><tr><td style="width: 241px;"><p class="no-margin">Data Version Error</p></td><td><p class="no-margin">Look for the register that has the highest data version and tap 'Set as Local Server'. Ensure all other registers are connected to the Local Server and verify that all registers show the same data version.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725717/5b64280cdcbe075e744e06416900/asynccode?expires=1779472800&amp;signature=dac439f01a5bd156eb312b1e9b03d16af0bfd54afa3c97bde1acd1f9813ae561&amp;req=diAjEc58mIZeXvMW3nq%2BgV4jt4bO%2BztXklPnpdzcF9AvaAUIdhEt3%2FqSdOBI%0ATJKtEm9xl14RtAgLZ1yVwO%2FX1Nc%3D%0A" alt="StoreHub POS app displaying a Data Version Error message." width="930" height="532" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><b><i>Note</i></b><i>: If you've set the wrong register as the Local Server, you can tap 'Change As Local Server' on another register to make that the Local Server.</i></p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Error connecting to Local Server</p></td><td><p class="no-margin">Check network stability by visiting a website on your browser. If stable, go to the 'Multiple Register Settings' page and tap 'Reconnect'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725748/75548daa41879f8beb8566d56f3f/asynccode?expires=1779472800&amp;signature=420ec6388b6c204820bab2c49f4ca42cc6380142361c63636ac73f04ef048fa6&amp;req=diAjEc58mIZbUfMW3nq%2BgUF%2F6agrubvFT%2Fls%2B8eBGICZVKPN3ykg48avPPmT%0AqCMI5L1%2FQBy2wjGWHSlWqvocJZM%3D%0A" alt="StoreHub POS app Multiple Register Sync settings page with the Reconnect button." width="1254" height="784" style="height: auto;"></div></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_8bb87d64fa"><b>Advanced Connection Steps</b></h2><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 213px;"><p class="no-margin"><b>Solution</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Description</b></p></td></tr><tr><td style="width: 213px;"><p class="no-margin">Force Close App</p></td><td><p class="no-margin">Force close the StoreHub POS app and re-open the app. Go to the 'Multiple Register Sync' settings and tap on 'Reconnect'.</p></td></tr><tr><td style="width: 213px;"><p class="no-margin">Reset Network</p></td><td><p class="no-margin">For Android (OS 9 &amp; above):</p><ul><li><p class="no-margin">Go to 'Settings' and tap 'System'. </p></li></ul><ul><li><p class="no-margin">Select 'Advanced', 'Reset options', then tap on 'Reset network settings'.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">For iPad (iOS 15 &amp; above):</p><ul><li><p class="no-margin">Go to iPad 'Settings', select 'General', 'Transfer', click on 'Reset', then tap on 'Reset Network Settings'.</p></li></ul></td></tr><tr><td style="width: 213px;"><p class="no-margin">Restart POS Register</p></td><td><p class="no-margin">Hold down the power button on the POS register and tap 'Restart' or 'Reboot'. Once the device is back on and connected to the network, launch the POS app and tap 'Reconnect'.</p></td></tr><tr><td style="width: 213px;"><p class="no-margin">Local Server is down/discontinued</p></td><td><p class="no-margin">On the register you wish to designate as the new Local Server, tap the 'Force Set Now' button 3 times to make the change.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2047725797/7907d53b5acac26dc90a3aa478db/asynccode?expires=1779472800&amp;signature=cf36ec6557ecc15ad376210ffd41c3dc71a709b65d1294b80dfa2c56c5c0f0ec&amp;req=diAjEc58mIZWXvMW3nq%2Bgd97NS8yM1l9gNOM3RF0fWXa49mXnQOAK9RfYk42%0AV9sep4r2y%2F1OlhhnfHkN9301CVw%3D%0A" alt="Tapping the Force Set Now button three times in MRS settings" width="1742" height="890" style="height: auto;"></div></td></tr></tbody></table></div><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you are using a StoreHub router, look for the StoreHub WiFi name. LAN connections are only available for Android Registers.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_0152a814c9"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Why do I see a red dot on my register?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>A red dot indicates a 'cluster error' in your Multiple Register Sync setup. This means there's a significant issue with how your registers are communicating, and you'll need to follow the troubleshooting steps in this guide to resolve it.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I process refunds on a Client Register?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, if you have enabled the 'Local Server and Client Registers' option in your BackOffice settings and your Client Register's app is up-to-date, you can process refunds from it. An internet connection is required for this action.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. What should I do if my Main Register (Local Server) suddenly stops working?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>If your Main Register fails, you can switch another Client Register to become the new Local Server. Follow the 'Switch Your Main Register (Local Server)' steps in the troubleshooting section of this guide to quickly get your system back online.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email support@storehub.com.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or contact support for further assistance.</p><p class="no-margin"></p>
```
