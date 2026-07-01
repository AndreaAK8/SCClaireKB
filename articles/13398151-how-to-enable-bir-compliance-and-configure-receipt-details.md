# How to Enable BIR Compliance and Configure Receipt Details

## Article metadata

| Field | Value |
|---|---|
| Article ID | `13398151` |
| Public URL | https://care.storehub.com/en/articles/13398151-how-to-enable-bir-compliance-and-configure-receipt-details |
| State | **published** |
| Locale | en |
| Created in Intercom | 2026-01-15 11:29 UTC |
| Last updated in Intercom | 2026-01-15 11:39 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **336** |
| Share of all FIN citations | 1.05% |
| Resolution rate (FIN resolved on own) | **58.9%** |
| Routing rate (FIN routed to human) | 27.1% |
| Abandon rate (customer abandoned) | 0.3% |
| Resolved count | 198 |
| Routed count | 91 |
| Abandoned count | 1 |
| Rated by customer | 27 convs |
| Average rating | 4.26 / 5 |
| Bad ratings (1-2) | 3 |
| Good ratings (4-5) | 23 |
| Avg FIN messages per conv | 13.6 |
| Avg customer messages per conv | 10.5 |
| First cited | 2026-01-14 02:55 UTC |
| Last cited | 2026-05-20 15:28 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants in the Philippines who need to set up their Point-of-Sale (POS) system and BackOffice to comply with Bureau of Internal Revenue (BIR) regulations.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_ef222bdf28"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953238/5efd4ae6e876bfb8ce65da259af7/asynccode?expires=1779472800&amp;signature=6c0659cc9d6092a2e7875909e12266c960506306d199c9460d64d96527aa7576&amp;req=dSkjFcB7noNcUfMW3nq%2BgZZYbCc6C%2B5P73In53TNPeg5G1hjNnEWL52f4Xdh%0AZYYdld5TYJYLmyBYXOlRmKSg6oI%3D%0A" width="602" height="374" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This guide shows you how to enable BIR-compliant settings for your StoreHub account and individual stores. You'll also learn how to configure essential receipt information like your Company Name, Tax Identification Number (TIN), Machine Identification Number (MIN), and Serial Number, which are required by BIR. This ensures your sales records meet legal requirements, including the latest BIR accreditation standards.</p><p class="no-margin"></p>
<p class="no-margin"><b>What changes when you enable BIR Compliance?</b></p><ul><li><p class="no-margin">Audit Trail: Your system will start tracking unique sequential numbers for Sales (SI#), Voids (VOID#), and Refunds (REFUND#).</p></li></ul><ul><li><p class="no-margin">Data Reset: Enabling this setting will permanently remove historical data that is not BIR-compliant. Only your product list will remain.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Please Note:</i></b></p><ul><li><p class="no-margin"><i>Enabling BIR Compliant Settings may take up to 1 hour to complete.</i></p></li></ul><ul><li><p class="no-margin"><i>StoreHub POS cannot issue e-VAT documents nor integrate directly with the e-VAT system. Businesses requiring e-VAT functionalities may need third-party solutions.</i></p></li></ul><ul><li><p class="no-margin"><i>Once a Z-Reading is closed, transactions included in that report cannot be cancelled.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_a561f32b8b"><b>Before You Begin</b></h1><p class="no-margin"></p>
<p class="no-margin">Make sure you have:</p><ul><li><p class="no-margin">Access to your BackOffice.</p></li></ul><ul><li><p class="no-margin">Your official Company Name and Tax Identification Number (TIN).</p></li></ul><ul><li><p class="no-margin">Your BIR-issued Machine Identification Number (MIN), Serial Number, and Permit to Use (PTU) for each POS register.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Important Note:</i></b></p><ul><li><p class="no-margin"><i>It is highly recommended that you download all your existing reports and transaction data from your BackOffice before enabling BIR settings. Enabling BIR will permanently remove historical transaction data from your BackOffice to ensure a clean "audit start" for sequential numbering. Only your product list will remain.</i></p></li></ul><ul><li><p class="no-margin"><i>If you are enabling BIR settings for a store that is already active, you must deactivate your POS register before proceeding. Learn how to in this <a href="https://care.storehub.com/en/articles/5726666-how-to-set-up-your-storehub-pos-register-download-activate-deactivate#h_1e28be1dcc:~:text=up%20to%20date.-,Deactivate%20Your%20POS%20Register,-Deactivating%20a%20register" target="_blank" class="intercom-content-link">article</a>.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_720bb5910c"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_76ae2b1c7c"><b>Enable BIR Compliant Settings for Your Account</b></h2><p class="no-margin"></p>
<p class="no-margin">This is the first step to activate BIR compliance across your StoreHub account.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953219/425c85541002fca32a7592e89a50/asynccode?expires=1779472800&amp;signature=d0189630c434604819487b09d76c899329dd06ed82f0513a073e9397140b95e2&amp;req=dSkjFcB7noNeUPMW3nq%2BgYzbRGSwl%2FHd6JVKiv2RBSVSuZ4YtaOAuBbrXJAF%0AiAom6aa7BJSlw2aK54KbOrNclkM%3D%0A" alt="StoreHub BackOffice main menu with 'Settings' selected." width="1880" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. On the 'Account Settings' page, scroll down to the 'Danger Zone' section.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953247/d7359275b51f71b4254017650838/asynccode?expires=1779472800&amp;signature=82c89422650df6294e47e0423997669763374b62d8d47f0347948ca2b352a132&amp;req=dSkjFcB7noNbXvMW3nq%2BgRa5km4QznIJLmwfi9P9TlRzwWvL831G%2B9Z4b5ES%0AkYzjw%2Bd28fq77tf6vT6WIbuOcuQ%3D%0A" alt="Account Settings page with the 'Danger Zone' section visible." width="1454" height="904" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Find 'Enable BIR Compliant Settings' and tap 'Enable'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953217/078273727dd32a11706d68b6368e/asynccode?expires=1779472800&amp;signature=dd699dea23ae1c6c3fcd566be1ba8dc38c79f12bdefc3b78419548236d839d72&amp;req=dSkjFcB7noNeXvMW3nq%2BgddD4hAgnJT74SPmmTymfA6PSbxXPWEpMsSyaDKj%0AdxdJt%2F8N19sYp53BDlKauoj3nZQ%3D%0A" alt="Enable BIR Compliant Settings button in the Danger Zone section." width="1454" height="904" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. After tapping 'Enable', a confirmation email will be sent to your registered email address. Follow the instructions in this email to complete the activation.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953244/3ca3e4369e9958d5d10413cde8a6/asynccode?expires=1779472800&amp;signature=1c0c04a004e1d1cec7a656fd9cf74a8a447a6786f600ff48a34da3fdac8ded1d&amp;req=dSkjFcB7noNbXfMW3nq%2BgfWdXMZBWhqIoQvc9fnmUUtAPLccsXRiMYL9E7uQ%0AcaZisJdpS0btE%2FLlWjVHxyIwt2w%3D%0A" alt="Confirmation message indicating an email has been sent to complete BIR setup." width="854" height="718" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you have multiple stores and all are already BIR-compliant, the option to 'Select a store to enable BIR Compliant Setting' will be disabled.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_a2f39853e9"><b>Enable BIR Settings for Multiple Stores</b></h2><p class="no-margin"></p>
<p class="no-margin">If you manage multiple stores and need to enable BIR compliance for them individually:</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings', then tap 'Stores'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953239/653e9a514b66db03e164e7e67702/asynccode?expires=1779472800&amp;signature=818326cffadf4cbe25650e3e73385d4b3169b375e0d7dc16c3de095153bb3c2c&amp;req=dSkjFcB7noNcUPMW3nq%2BgV3kS7ycei2cRUY6twMjgbnrLB197x%2BpP3i04SW0%0ADootOi%2F7%2BrZJ0HGokqGzsrMis2w%3D%0A" alt="StoreHub BackOffice menu showing 'Settings' and 'Stores'." width="1882" height="1438" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. You will see a list of your stores. Tap on the name of the store you want to modify.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953245/37fcf9d015aaa965e2db94f8622e/asynccode?expires=1779472800&amp;signature=78acac69fbdd6d1f8fd904e3a0134cb856a2aed62e699bb6cae155dff2bae5ac&amp;req=dSkjFcB7noNbXPMW3nq%2BgZ7p4RqX5Rh2I3MRbiu6p3vIqafmnTgZMIuLDxmc%0A4soXlWAeZlA9asBL1nDcYHikFKE%3D%0A" alt="List of stores in BackOffice, with a specific store selected." width="1882" height="1438" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll down to find the 'BIR Settings' section.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953218/8cc98ce068ccf02186256d9c43d1/asynccode?expires=1779472800&amp;signature=94f78fa088c45ccf307e17b703798bffdb689b3a832faf0538c8a66145617066&amp;req=dSkjFcB7noNeUfMW3nq%2BgTvKwJoxVQVdyZ3gNenLzr3VnLyCHWUhumNswDaf%0A9fEfmuwL1Z0zC9lmmOkA4iqBf0g%3D%0A" alt="Store details page showing the 'BIR Settings' section." width="1312" height="718" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Set 'BIR Accredited' to 'Yes' under the appropriate 'Industry Type' (e.g., 'Retail' or 'F&amp;B'). This ensures the correct BIR rules are applied to your store's operations.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953236/d27b00cfb284b823596aa44b54d5/asynccode?expires=1779472800&amp;signature=b1c35879e2c40d2cd64a17645b99c7bfb9b8df4a8b1bd75e8cc63d5268d7e236&amp;req=dSkjFcB7noNcX%2FMW3nq%2BgVEs8jDqKyXrgYhBDPCsZDNQaEI8T3uIqoA6hYzs%0AH4DzbkR3zCyR64ESTAA61EJ%2FHfA%3D%0A" alt="BIR Settings tab showing 'BIR Accredited' set to Yes and industry type selection." width="1312" height="718" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Repeat steps 1 through 4 for each of your other stores.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_1ad2fbd1fa"><b>Configure Receipt Information for BIR Compliance</b></h2><p class="no-margin"></p>
<p class="no-margin">To ensure your printed receipts display the required BIR details:</p><p class="no-margin"></p>
<p class="no-margin">1. From your BackOffice, go to 'Settings', then tap 'Stores'. Select your store, and then go to the 'General' tab.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953281/9131bf387139de2477bdb57e0c5d/asynccode?expires=1779472800&amp;signature=005c76a77cd1358c49960cdbb5793fabe4d959dce17608b7dcc7ebde503d2f89&amp;req=dSkjFcB7noNXWPMW3nq%2BgdrVSXAJ1n7EK2e%2FdXN4JLksHJjPpFeL7%2FkBWyka%0AnHvkvyraC6hLYJKysXuYNusU8sY%3D%0A" alt="Store settings page with the 'General' tab active." width="1880" height="1452" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Enter your 'Company Name' and 'TIN' (Tax Identification Number). If your business is VAT-registered, make sure to select 'Yes' in the 'VAT Registered' field.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953215/86c706ef68cee8a06520cdd639fc/asynccode?expires=1779472800&amp;signature=21c9926bc8279b1a3981267cb3b72cc16f81246beafbbc6c782648d09592d2e8&amp;req=dSkjFcB7noNeXPMW3nq%2BgQw99wSWAWb5fWqcggaLnsTy5j8WCo46gOKJgdg%2F%0AAX7BIpuh4hS8y85nr6YI%2Bm1iFxg%3D%0A" alt="General tab with Company Name, TIN, and VAT Registered fields filled." width="641" height="406" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Next, go to 'Settings', then tap 'POS Registers'. Select each register you use and enter its 'Machine Identification Number' (MIN), 'Serial Number', and 'Permit to Use' (PTU).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953287/79bbf2d0699515ef008c5888a688/asynccode?expires=1779472800&amp;signature=f491b2933e2b734492b7ef5dd75043c486a90a2096cd6d296da64073fe50a612&amp;req=dSkjFcB7noNXXvMW3nq%2BgTPYaBVr1aViOZeLmhdXoEhtGFnorhh%2BLwUWvVmV%0AN6nDIBtE6CVxVX6HOVN47DxGWik%3D%0A" alt="POS Register settings page showing fields for Machine Identification Number, Serial Number, and Permit to Use." width="1882" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>What are these?</i><br>​</p><ul><li><p class="no-margin"><b><i>MIN (Machine Identification Number):</i></b><i> A unique 12-digit number issued by the BIR to identify your specific POS machine.</i></p></li><li><p class="no-margin"><b><i>Serial Number (SN):</i></b><i> The manufacturer's unique ID found on the back or bottom of your physical POS device.</i></p></li><li><p class="no-margin"><b><i>Permit to Use (PTU):</i></b><i> The official authorization document/number from the BIR allowing you to use this POS for sales.</i><br>​</p></li></ul></li><li><p class="no-margin"><i>Where to find them?</i><br>​</p><ul><li><p class="no-margin"><i>You can find all three of these details on the BIR Sticker/Decal attached to your POS machine or on your official Permit to Use document displayed in your store.</i></p></li></ul></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Once these details are saved, your printed receipts will automatically display this BIR-required information. Always ensure your store and register information is accurate and up-to-date.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1943953249/4d711553e119fb6404c6e124ab55/asynccode?expires=1779472800&amp;signature=55ea580a0c84b678187c035c14d13d503c8fe0527b11f32975028b976e9e58eb&amp;req=dSkjFcB7noNbUPMW3nq%2BgZAUS5C28VYd7JSZO17B5UtJdn3BK4NuV%2FwcVpls%0A4buVv%2BeltDYXKnQ375JiQkuUctU%3D%0A" alt="Example of a printed BIR-compliant receipt with company and register details." width="300" height="817" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>The Accreditation Number on your receipt is dynamic. The system will automatically update and display the correct StoreHub accreditation number based on the 'Date Issued' of your Permit to Use (PTU).</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_6cddb7bab1"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 238px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 238px;"><p class="no-margin">Confirmation email for BIR settings not received.</p></td><td><p class="no-margin">1. Check your email's spam or junk folder.</p><p class="no-margin"></p>
<p class="no-margin">2. In BackOffice, go to 'Settings' &gt; 'Stores', select your store, and tap 'Resend Confirmation Email' in the 'BIR Settings' section.</p><p class="no-margin"></p>
<p class="no-margin">3. If it still doesn't arrive, disable and then re-enable the BIR compliance setting to trigger a new email.</p></td></tr><tr><td style="width: 238px;"><p class="no-margin">Incorrect BIR details appear on receipts.</p></td><td><p class="no-margin">1. In BackOffice, go to 'Settings' &gt; 'Stores' &gt; [Your Store Name] &gt; 'General' tab to verify 'Company Name' and 'TIN'.</p><p class="no-margin"></p>
<p class="no-margin">2. Go to 'Settings' &gt; 'POS Registers' &gt; [Your Register Name] to verify 'Machine Identification Number', 'Serial Number', and 'Permit to Use'.</p><p class="no-margin"></p>
<p class="no-margin">3. Make any necessary corrections and save. Sync your POS devices to apply changes.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_6f18b3517a"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Why do I need to download my reports before enabling BIR settings?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>To ensure you retain a copy of your historical sales data. Enabling BIR compliance will reformat your reporting system, and non-BIR compliant historical data may be permanently removed or become inaccessible in its original format.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. What is a TIN, MIN, and Serial Number?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>These are unique identification numbers required by the BIR for tax and compliance purposes. 'TIN' is your business's Tax Identification Number, 'MIN' is the Machine Identification Number for your POS device, and 'Serial Number' is the unique serial number of your POS device.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Can I enable BIR settings for only some of my stores?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, you can enable BIR compliance for individual stores through the 'Store Settings' section in your BackOffice.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Why is my register showing a different accreditation number (Accr.#) on the receipt?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>StoreHub has a new accreditation number. The system automatically displays the correct number on your receipts based on the 'Date Issued' on your Permit to Use (PTU) to ensure compliance with the latest BIR rules.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">StoreHub Support</a> via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or contact support for further assistance.</p><p class="no-margin"></p>
```
