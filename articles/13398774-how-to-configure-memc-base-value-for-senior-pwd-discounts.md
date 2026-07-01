# How to Configure MEMC Base Value for Senior/PWD Discounts

## Article metadata

| Field | Value |
|---|---|
| Article ID | `13398774` |
| Public URL | https://care.storehub.com/en/articles/13398774-how-to-configure-memc-base-value-for-senior-pwd-discounts |
| State | **published** |
| Locale | en |
| Created in Intercom | 2026-01-15 11:50 UTC |
| Last updated in Intercom | 2026-01-15 12:12 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **77** |
| Share of all FIN citations | 0.24% |
| Resolution rate (FIN resolved on own) | **57.1%** |
| Routing rate (FIN routed to human) | 23.4% |
| Abandon rate (customer abandoned) | 1.3% |
| Resolved count | 44 |
| Routed count | 18 |
| Abandoned count | 1 |
| Rated by customer | 8 convs |
| Average rating | 4.13 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 6 |
| Avg FIN messages per conv | 15.7 |
| Avg customer messages per conv | 11.0 |
| First cited | 2026-01-15 14:17 UTC |
| Last cited | 2026-05-20 02:37 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub F&amp;B merchants in the Philippines. You need this guide if you offer the "Most Expensive Meal Combo" (MEMC) discount to Senior Citizens (SC) and Persons With Disability (PWD).</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_dc2b6f8751"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099465/c014557dc4d4550d89bbe019bc3e/asynccode?expires=1779408000&amp;signature=04af6382736d4cbd7d1a6aaa6a71bf42ba01518195c4e6de9369fdb283fd4685&amp;req=dSkjEsl3lIVZXPMW3nq%2BgSza7AFUNbPFO9gzo%2F6GtDPKc4Eu0nB%2Fh%2F5FijJ%2F%0Aq63e6AaJQn%2B5Rx3azjDpqfco4g4%3D%0A" width="602" height="374" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">For F&amp;B businesses, BIR regulations often require calculating SC/PWD discounts based on the 'Most Expensive Meal Combo' rather than the whole bill. This guide shows you how to set the base price of your expensive combo in the BackOffice so the POS can calculate the discount correctly.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_263c550180"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Your StoreHub account must have BIR compliance enabled (refer to: 'How to Enable BIR Compliance and Configure Receipt Details').</p></li></ul><ul><li><p class="no-margin">Your StoreHub POS app must be updated to version '1.96.0' or newer for MEMC discounts.</p></li></ul><ul><li><p class="no-margin">For F&amp;B businesses, know the value of your 'Most Expensive Meal Combo' to set the base value.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f29d9846c5"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_e71f378d56"><b>Set Up the MEMC Base Value (for F&amp;B Businesses)</b></h2><p class="no-margin"></p>
<p class="no-margin">The 'Most Expensive Meal Combo' (MEMC) base value is used to calculate specific discounts for Senior Citizens and Persons With Disability in F&amp;B establishments. This is a one-time setup in your BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to '<a href="https://redirect.storehubhq.com/settings/account#general?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Settings</a>', then tap 'Stores'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099429/4d4fd04eaebc057b3fb4af1045b9/asynccode?expires=1779408000&amp;signature=e99cb4b50b04ef38ec2fb58616579fbf699cec4f6d638c34e2eeafd9c8664333&amp;req=dSkjEsl3lIVdUPMW3nq%2BgRaEt2QV63Ifs%2FrEmHmcoo5UYz2EhT4wUZBnGu2U%0AOdQ4oZFiEARxwTkoFxgZIbP7ZKA%3D%0A" alt="StoreHub BackOffice menu showing 'Settings' and 'Stores'." width="1882" height="1280" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. On the 'Edit Store' page, scroll down to the 'BIR Settings' section.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099538/7523aaf215f99af94439d330dcb6/asynccode?expires=1779408000&amp;signature=a3eec7dcb2bfd6763a11eee34d4258e1942a0a28fdd34639ee6938f480de19a8&amp;req=dSkjEsl3lIRcUfMW3nq%2BgccpmJMvwxXj8OUFZzZ1cr9q%2F4f79pAlMxduCOgX%0AzLxyTHytRAeaf1Per4PF5acNEJE%3D%0A" alt="'Edit Stores' page with the 'BIR Settings' section displayed" width="1874" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll down to find the 'Default MEMC Base Value' field. Enter the amount for your most expensive meal combo here. This value will apply to all your stores.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099542/f9f72c1e21f55ef1aa921a8b2bf4/asynccode?expires=1779408000&amp;signature=cbd35de4159760606646668448dd919f927510cf78156a2476f47b40e14be414&amp;req=dSkjEsl3lIRbW%2FMW3nq%2BgTP%2FkjhneSZpqrVfYOG8qIs523wob0FqmItger8k%0AXX0uzUN86rcH7%2FjmUtXG4fV%2FlOg%3D%0A" alt="BIR Settings tab showing the 'Default MEMC Base Value' field." width="1874" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save' to apply this setting.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099547/d626396788b4354897be7d175ec3/asynccode?expires=1779408000&amp;signature=e799643f4153b42c94c68c3abf01fe228047384de4448ff71ed02f7a4f598c21&amp;req=dSkjEsl3lIRbXvMW3nq%2BgXsCjgGMoEOJEXi9HZDg9o4kRkeuUI70Bgau4elb%0AEFzNijNr5k777zo%2FYtNO6cCzyag%3D%0A" alt="Save button to confirm the MEMC Base Value setting." width="1874" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_62bdc72497"><b>Set a Custom MEMC Value for a Specific Store</b></h2><p class="no-margin"></p>
<p class="no-margin">If one of your locations has a different pricing structure, you can override the global setting for that specific store.</p><p class="no-margin"></p>
<p class="no-margin">1. Go to 'Settings', then tap 'Stores'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944106796/f77714efe42f3811b7207389649f/asynccode?expires=1779408000&amp;signature=c4f88c25daa52d6951e56ee394cb9a83bc5752553ebac5776d0856c41fc2e37f&amp;req=dSkjEsh%2Bm4ZWX%2FMW3nq%2BgQAqML4O60WPotikRas9LwKRohb7bJm4X0Rzn%2F5H%0AoZlpNuTbBtdS0RXIHkJzz5WERQo%3D%0A" alt="BackOffice menu with Settings and Stores highlighted." width="1882" height="1280" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Select the store you want to modify, then scroll down to the 'BIR Settings' section.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944108074/1229b662010febf5c52198dfbede/asynccode?expires=1779408000&amp;signature=c7c4929610fd6eb7fd737a065456c9a08e030b60ed85c21df9bf9cfb7ec2977e&amp;req=dSkjEsh%2BlYFYXfMW3nq%2Bgd%2BuL9zPb7Kd8GL%2FLn26hRy5BuGsHWvSznH%2Frpsd%0Af2dUprdMp9inspuhQZel41eiA9Q%3D%0A" alt="Store details page showing the BIR Settings section." width="1874" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. In the 'MEMC Base Value' dropdown menu, select 'Custom'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944109279/be078519d8d87403cffb286cbb12/asynccode?expires=1779408000&amp;signature=e9f85e4a7080255eeeeaa4a6cc58fa3a37f2b963db342ae01f88f033da65dff2&amp;req=dSkjEsh%2BlINYUPMW3nq%2BgYC0yjKEBjThZsN9XhxBOnmL4jCY61SL1E2jpOL%2F%0A5tQzYtUVgfar3gVG%2Fka3w3GvZW8%3D%0A" alt="Dropdown menu showing Custom selected for MEMC Base Value." width="1814" height="1466" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Enter the new base value for that specific store and tap 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944110475/778ed4ad741ca178960e9d5a11d0/asynccode?expires=1779408000&amp;signature=cf38c0b76da31f4010aa90bbf70cc27f0d0ce4a9f5e89d017924ede58df3943a&amp;req=dSkjEsh%2FnYVYXPMW3nq%2BgdA3RLDmNn3ASrdfN5biAUmT28C9OVqTh0xecEPr%0AHVPfKtnMLvcnzdB8nXOWVlgtPOo%3D%0A" alt="Custom MEMC value entered for the specific store." width="1814" height="1466" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_41aa16a2c8"><b>Apply the MEMC Discount on Your POS Register</b></h2><p class="no-margin"></p>
<p class="no-margin">Once the setup is complete, you can start applying the discount on your POS register.</p><p class="no-margin"></p>
<p class="no-margin">1. Add items to the transaction cart as usual.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Special Discount', then choose 'Senior Citizens/Persons with Disability'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099479/a86640a8483136694386a1f93f80/asynccode?expires=1779408000&amp;signature=7599deb28814b57be8f1d727246aeaa2b89cbb9b8fcf49a4da725ac3a3d39af6&amp;req=dSkjEsl3lIVYUPMW3nq%2BgRcCyVK7NOta9rM1Q98MfStCod9Nhww9HdFkHjGD%0A7kWeD1eOKWnUWkCm%2FPL6K8nvKnM%3D%0A" alt="Special Discount menu showing Senior Citizens/Persons with Disability option." width="1894" height="1074" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap on 'MEMC' to select it. The default option is 'Standard'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099431/b430837633d5ec8f60673d329938/asynccode?expires=1779408000&amp;signature=d558cdf123a1ed873de6ded6480b27fd7c6ceb92d526f088fb65f3d0201e1f69&amp;req=dSkjEsl3lIVcWPMW3nq%2BgRswhB6zobsM2%2FC4rNLMdkv%2BI1cykkLvxmrxjYNa%0ArRRrdGHkUJXgBPyZXghq9YUb1q4%3D%0A" alt="Discount selection screen with MEMC option highlighted." width="1896" height="1076" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>The 'MEMC' option will be grayed out and cannot be selected if the total bill is lower than the required base value.</i></p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944113797/d444e75e964dcfa3fab0ecf1ccd6/asynccode?expires=1779408000&amp;signature=1dd69e3c8ac27109ec942205a80aa67f4a86bb464e506a2d079c25aec4f6219a&amp;req=dSkjEsh%2FnoZWXvMW3nq%2BgRz6WMTT3EB7JURKLr%2Fp4SeoB%2FyLjhylk1f%2FWyEr%0AQejzcxA9I0MnaNKEOKQ9kIEN8XU%3D%0A" width="1896" height="1078" style="height: auto;"></div></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Enter the number of Senior Citizens, Persons with Disability, and Regular Customers.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099435/a5a77d0f35f0c0acc7853169fa4a/asynccode?expires=1779408000&amp;signature=e1dab37e1127d6f35861c97dc7d1a5402ad962d4ae4df6a016f241bc9c5475ca&amp;req=dSkjEsl3lIVcXPMW3nq%2BgV3K0i6t3vPQrJ2%2FPdyE1QRvHO%2FzCHLNG5PSzpBz%0ArI9bfCfZ3knJaIRm30WjL%2Fx9RoI%3D%0A" alt="Input fields for number of Senior Citizens, PWDs, and Regular Customers." width="1894" height="1154" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Enter the required details for each eligible person: 'Name', 'SC ID / PWD ID', and 'Tax Identification Number (TIN)'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099424/46822f2805212619628c2034e6da/asynccode?expires=1779408000&amp;signature=abeaa025020d3bc67a5843a26e83ab5d236b41ed52a36537ae23d8f74fcead48&amp;req=dSkjEsl3lIVdXfMW3nq%2BgR3KR%2FzvXdvrIMiuuLLWhq37JtYIGgk09IMC0Y83%0AVFhogvi%2FW9CQKvZ6nieVhz%2Fm0%2BM%3D%0A" alt="Form for entering eligible customer details." width="1570" height="1466" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>The TIN field is mandatory. You cannot proceed if it is blank. If the customer does not have a TIN, you may enter 'NA' or '000' if permitted by current BIR guidelines.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">6. Tap 'Confirm' to apply the discount. The discount will now show in the cart as 'SC MEMC', 'PWD MEMC', or 'SC/PWD MEMC'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099949/301f95b99d68fa8eebab3269e4f1/asynccode?expires=1779408000&amp;signature=e6c69778de71b5606e409ba4d2135a1383cf63a69fd64f6fefbe2169b46df514&amp;req=dSkjEsl3lIhbUPMW3nq%2Bgb1UDYREn7liQiwD%2BpMCToWOQcto7mEAchZ%2Bojtz%0AsVxG1ycFCYBW3kCvxIzq%2B1uwUnk%3D%0A" alt="Transaction cart with the MEMC discount applied." width="1898" height="1078" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>If you remove items and the bill becomes too low, the MEMC discount will be removed automatically. A pop-up message titled 'Special Discount Removed' will appear to notify you.</i></p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944117334/184c7e1f7abbec701e14d193b231/asynccode?expires=1779408000&amp;signature=a4cdec7c60aaf948a4f2e5597df3712fbda0bdc4410778ff487b0cf9b4764619&amp;req=dSkjEsh%2FmoJcXfMW3nq%2BgVe6lkQn2GesWfJIEIWmjmq9Cb5lKq%2BHX0JO8V5B%0AF9f1JFxbEZUyL442mGSADnV%2Fs68%3D%0A" width="1896" height="1074" style="height: auto;"></div><ul><li><p class="no-margin"><i>If you try to add more eligible customers than the bill allows, a pop-up titled 'Maximum SC/PWD Reached' will appear. You will need to use the 'Standard' discount instead or add more items to the bill.</i></p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944117445/646d5352881fda6b92cb22fffdb8/asynccode?expires=1779408000&amp;signature=8026a56021062d5daf7efaab59660a9af56479540d1cd83e0e752641928914ef&amp;req=dSkjEsh%2FmoVbXPMW3nq%2BgQaG8uPMa8A0lqAWH3896hs3Jt9FYgRzxLveYaTa%0Au80JXF4l9m2I%2FiVeMOBnwibV2qo%3D%0A" width="1894" height="1074" style="height: auto;"></div></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_5fe67fefcb"><b>View the MEMC Discount on Receipts and in Reports</b></h2><p class="no-margin"></p>
<p class="no-margin">The MEMC discount is automatically recorded on your receipts and in your BackOffice reports for compliance.</p><p class="no-margin"></p>
<p class="no-margin">1. On your printed receipts, the discount will be clearly itemized with fields like 'LESS 12 % VAT', 'DISCOUNTABLE', 'SC MEMC', 'VATable sales', and 'VAT-Exempt Sales'. </p><p class="no-margin"></p>
<p class="no-margin">The header of the receipt will now display the Sequential Audit Counters (Beginning/Ending Void #, Refund #, and Sales Invoice #) to comply with the latest audit trail requirements.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1944099552/5a87228a355abb86e0c19807d13b/asynccode?expires=1779408000&amp;signature=2c73340305b85f19cced60781ef66683c91441bd76146b7f324803b98bc80088&amp;req=dSkjEsl3lIRaW%2FMW3nq%2BgdXgesv1NS%2BW5v0Xfhg4SVJua7Zo0%2BPPMqG4Pa3D%0AujMyQHRAopTLxnTquJd0%2Fwqwbvs%3D%0A" alt="Printed receipt showing specific line items for SC MEMC and VAT exemption." width="300" height="831" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. In your BackOffice, the discount is recorded in your financial reports, including the 'Z-Reading Report' and 'E-Journal Report'.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_a59bbea48c"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 244px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 244px;"><p class="no-margin">MEMC discount not calculating correctly on POS.</p></td><td><p class="no-margin">1. Verify that the 'Default MEMC Base Value' is correctly set in BackOffice ('Settings' &gt; 'StoresB' &gt; 'BIR Settings' tab).</p><p class="no-margin"></p>
<p class="no-margin">2. Ensure your POS app is updated to version '1.96.0' or newer.</p><p class="no-margin"></p>
<p class="no-margin">3. Confirm that the total bill meets the minimum requirement for MEMC (total bill must be equal to or greater than 'MEMC Base Value' multiplied by the number of eligible customers).</p></td></tr><tr><td style="width: 244px;"><p class="no-margin">Cashiers are applying discounts without manager approval, even when 'Require Manager Access' is set.</p></td><td><p class="no-margin">1. Double-check the 'Discount' setting under 'Cashier Access Control' for that specific store ('Settings' &gt; 'Stores' &gt; [Store Name] &gt; 'Cashier Access Control').</p><p class="no-margin"></p>
<p class="no-margin">2. Ensure the cashier's role is correctly set up and that they are not mistakenly assigned manager privileges.</p><p class="no-margin"></p>
<p class="no-margin">3. Perform a 'Sync' on the POS device to ensure the latest settings are applied.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_bdb8c93885"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Which merchants can use the MEMC discount feature?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The MEMC discount feature is specifically for BIR-accredited F&amp;B businesses in the Philippines to comply with regulations for Senior Citizen and PWD discounts.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. What happens if my total bill is too low for the MEMC discount?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The MEMC discount can only be applied if the total bill is equal to or greater than your 'MEMC Base Value' multiplied by the number of eligible customers. If the bill is too low, the system will not allow the MEMC discount to be applied.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. What are "special discounts" in the context of manager approval?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>In this context, "special discounts" refer to BIR-mandated discounts like Senior Citizen (SC), Persons With Disability (PWD), Solo Parent, National Athlete/Coach, Medal of Valor, and Diplomat discounts. The 'Discount' access control setting applies to all these types of discounts.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. How do I know who approved a special discount if a PIN was required?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>When a manager PIN is entered to approve a discount, the action is recorded in the 'Employees Activity Log' in your BackOffice. You can view this log to see which manager approved the discount and when.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">StoreHub Support</a> via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or contact support for further assistance.</p><p class="no-margin"></p>
```
