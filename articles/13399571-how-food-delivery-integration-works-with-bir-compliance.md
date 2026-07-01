# How Food Delivery Integration Works with BIR Compliance

## Article metadata

| Field | Value |
|---|---|
| Article ID | `13399571` |
| Public URL | https://care.storehub.com/en/articles/13399571-how-food-delivery-integration-works-with-bir-compliance |
| State | **published** |
| Locale | en |
| Created in Intercom | 2026-01-15 14:16 UTC |
| Last updated in Intercom | 2026-01-15 14:22 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **51** |
| Share of all FIN citations | 0.16% |
| Resolution rate (FIN resolved on own) | **51.0%** |
| Routing rate (FIN routed to human) | 35.3% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 26 |
| Routed count | 18 |
| Abandoned count | 0 |
| Rated by customer | 7 convs |
| Average rating | 4.57 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 6 |
| Avg FIN messages per conv | 13.0 |
| Avg customer messages per conv | 9.8 |
| First cited | 2026-01-16 03:51 UTC |
| Last cited | 2026-05-15 05:20 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants in the Philippines who use food delivery platforms and need to understand how these integrated orders are handled for BIR compliance on their StoreHub POS and BackOffice.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_4e7e39369a"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944584595/2f8b8e50af6fe0026810c445b44d/asynccode?expires=1779472800&amp;signature=46b484656049197a6c3f30c2ac45e3c1d0026d8fddbe351f9c22637d7c1822bf&amp;req=dSkjEsx2mYRWXPMW3nq%2BgVBWQjJ2Pkpq4LtVotztaca2liVsYcMyCJjwlqGK%0AtKeFdVz3eNi05uthmzRE1xHbpAU%3D%0A" width="602" height="378" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This guide explains how your integrated food delivery orders (from platforms like Foodpanda, GrabFood, etc.) are processed and recorded within your StoreHub system to ensure compliance with Bureau of Internal Revenue (BIR) regulations. </p><p class="no-margin"></p>
<p class="no-margin">You'll learn how these orders appear on your Point-of-Sale (POS) system, how they are reflected on printed receipts, and where to view their detailed transactions in your BackOffice.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e4f1fede22"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Your StoreHub account must have BIR compliance enabled (refer to: 'How to Enable BIR Compliance and Configure Receipt Details').</p></li></ul><ul><li><p class="no-margin">You must have already enabled and set up 'Food Delivery Integration' in your StoreHub BackOffice (refer to: 'Food Delivery Integration: Enable Add-ons' article for setup instructions).</p></li></ul><ul><li><p class="no-margin">Your StoreHub POS device must be powered on and connected to the internet.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_fea2f66ba9"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_42d5b97846"><b>Food Delivery Orders on Your POS</b></h2><p class="no-margin"></p>
<p class="no-margin">When an order comes in from a food delivery platform, your StoreHub POS system will clearly display it.</p><p class="no-margin"></p>
<p class="no-margin">1. Whenever an incoming order is received from an integrated food delivery platform, the platform's logo will appear on your POS system. This helps you easily distinguish it from other orders.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944584658/3de3003a8423d27ba09988121600/asynccode?expires=1779472800&amp;signature=6025554571b299ec7a1e24337e7b8bc4beacf2f82b6e92d595aae8d61609c0cb&amp;req=dSkjEsx2mYdaUfMW3nq%2BgeI0T26dAwHctNOiXVthE5aXQ7hVCbUk29kldWk%2F%0AzLBhLRRMtHFti04zzmJG6MZt8pA%3D%0A" alt="StoreHub POS screen displaying an incoming food delivery order with the platform's logo." width="1866" height="1412" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. When the receipt for a food delivery order is printed, the order number will include an abbreviation of the Food Delivery Platform. For example, if the order is from Foodpanda, it might show 'FP' followed by the order number. This helps in tracking and reconciliation.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944584616/dfa25529402dac3116c161a128c9/asynccode?expires=1779472800&amp;signature=6c2c2f386e5ec3860d2a521fcf9819cd418adb84539b7de700693519cc681f87&amp;req=dSkjEsx2mYdeX%2FMW3nq%2BgcPU5KlE1no%2BFLRZRPZTG68enHXIoHqKsWov2YJk%0Ank3rpaPrurhKSl3oRXkohc4V76w%3D%0A" alt="Printed receipt for a food delivery order, showing the platform abbreviation (e.g., FP) in the order number." width="980" height="554" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_0b0a4ffcfa"><b>View Food Delivery Transactions in BackOffice</b></h2><p class="no-margin"></p>
<p class="no-margin">You can view a detailed breakdown of all your food delivery transactions in your StoreHub BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Offline Transactions'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944584575/ce7b3042c4cdfe411e05a85c54c1/asynccode?expires=1779472800&amp;signature=f9972dd4d369e7b48fd9fde8338d5291cad0b58ce69afba5ac7c85fe05748d01&amp;req=dSkjEsx2mYRYXPMW3nq%2BgRDsGxNzL92T5jTj3vkJ5ggzvs561bDU54%2Bu1KK%2F%0AVHmOeJZhxbA96ER9Pj4JGSrmlpg%3D%0A" alt="StoreHub BackOffice menu showing 'Offline Transactions'." width="1856" height="1082" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Locate and tap on the specific food delivery order you wish to review. You can often identify these by the order number format or by filtering for specific transaction types if available.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944584636/8e5214e9f7fb34026cf7df8bfcbe/asynccode?expires=1779472800&amp;signature=d9977ad2bcf7dba1df75ac24668ec002a9c3c20cd3afa1a03980b7b76d4894de&amp;req=dSkjEsx2mYdcX%2FMW3nq%2BgSWnCFJefpbGYtZpzpS5t4a4uorRu15QsI7TqT5V%0AkI7iDUb0WurrgxSu%2F3HDo4C52ik%3D%0A" alt="List of transactions in BackOffice, with a food delivery order selected." width="1856" height="1082" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. A detailed view of the selected transaction will be displayed, showing all items, discounts, payments, and other relevant information for that food delivery order. This ensures all sales are properly recorded for BIR compliance.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944584598/c0a5d85ea0c93030041a3c6b5985/asynccode?expires=1779472800&amp;signature=13b4346a5bd0585f5ea2bee45486231b070969d95fecde778de2d8683ed9305d&amp;req=dSkjEsx2mYRWUfMW3nq%2BgYGCWBX4%2FofZitSIpellPumCnR9BZSq2uOCv%2FYNA%0Ak1TDh%2FSzlAFRe7WYRFZKqqq55Cg%3D%0A" alt="Detailed view of a food delivery transaction in BackOffice, showing order details." width="1868" height="1078" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_ccc6f9c1a6"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 218px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Food delivery orders not appearing on POS.</p></td><td><ol><li><p class="no-margin">Ensure your POS device has a stable internet connection.</p></li><li><p class="no-margin">Verify that 'Food Delivery Integration' is correctly enabled and configured in your BackOffice ('Food Delivery Integration: Enable Add-ons').</p></li><li><p class="no-margin">Check the integration status with the specific food delivery platform.</p></li><li><p class="no-margin">Restart your POS app.</p></li></ol></td></tr><tr><td style="width: 218px;"><p class="no-margin">Food delivery platform abbreviation not showing on receipts.</p></td><td><ol><li><p class="no-margin">Ensure your POS app is updated to the latest version.</p></li><li><p class="no-margin">Verify that your printer is correctly configured and functioning.</p></li><li><p class="no-margin">Perform a 'Sync' on your POS device after checking BackOffice settings.</p></li></ol></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e0ec8a5353"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. How does food delivery integration help with BIR compliance?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The integration ensures that all sales from food delivery platforms are automatically recorded in your StoreHub POS and BackOffice, generating BIR-compliant reports (like Z-Readings and E-Journals) that accurately reflect all your business's revenue.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I apply special BIR discounts to food delivery orders?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Generally, special BIR discounts (like SC/PWD) are applied at the point of sale for dine-in or walk-in customers. Food delivery platforms usually have their own discount mechanisms. Always check with the specific food delivery platform and BIR guidelines regarding the applicability of special discounts to delivery orders.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Where can I see the total sales from food delivery platforms in my BIR reports?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Sales from integrated delivery platforms are included in your overall sales figures in reports like POS Daily/Monthly Reports, Sales Summary Reports, and Z-Readings.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">StoreHub Support</a> via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or contact support for further assistance.</p><p class="no-margin"></p>
```
