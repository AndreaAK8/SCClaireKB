# How to Understand and Set Up Multiple Register Sync (MRS)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `8074257` |
| Public URL | https://care.storehub.com/en/articles/8074257-how-to-understand-and-set-up-multiple-register-sync-mrs |
| State | **published** |
| Locale | en |
| Created in Intercom | 2023-07-03 07:41 UTC |
| Last updated in Intercom | 2026-03-11 05:49 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **458** |
| Share of all FIN citations | 1.43% |
| Resolution rate (FIN resolved on own) | **59.4%** |
| Routing rate (FIN routed to human) | 25.1% |
| Abandon rate (customer abandoned) | 0.4% |
| Resolved count | 272 |
| Routed count | 115 |
| Abandoned count | 2 |
| Rated by customer | 61 convs |
| Average rating | 4.00 / 5 |
| Bad ratings (1-2) | 7 |
| Good ratings (4-5) | 48 |
| Avg FIN messages per conv | 13.2 |
| Avg customer messages per conv | 10.6 |
| First cited | 2025-11-20 01:57 UTC |
| Last cited | 2026-05-20 07:31 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants in F&amp;B businesses who want to use multiple POS devices to take orders and process payments more efficiently.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_9d78ceb0f5"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664484/3da928c25c8f0a0f4c714f1f3426/asynccode?expires=1779472800&amp;signature=ca6f1f8f2ae88b0dfe4b2ad554f32ff2af4fa7ad6d0f1bfa784dc7721b88819c&amp;req=diAjEc94mYVXXfMW3nq%2BgfsgO9I8lLx5CWHChEj6jO2sfINkWssCUK1DTV9l%0AWf2r9lIxAcFDIkFB6o%2FWuItV740%3D%0A" width="602" height="374" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This guide will help you understand what Multiple Register Sync (MRS) is, why it's useful for your business, and what you need to get started. You'll learn about the requirements for MRS and how to set it up in your BackOffice and on your StoreHub POS devices.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b9b279de56"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Your StoreHub POS app must be updated to the latest version.</p></li></ul><ul><li><p class="no-margin">You need a stable internet connection at your store.</p></li></ul><ul><li><p class="no-margin">You must have access to your StoreHub BackOffice.</p></li></ul><ul><li><p class="no-margin">This feature is currently only available for F&amp;B (Food &amp; Beverage) businesses.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_7f392c0e0f"><b>Glossary</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin"><b>Local Server (Main Register)</b></p><p class="no-margin">This is your primary POS device. It handles all checkouts by default and acts as the central hub for syncing orders. Only one 'Local Server' can be set up per store.</p></li></ul><ul><li><p class="no-margin"><b>Client Register (Ordering Register)</b></p><p class="no-margin">These are additional POS devices that connect to your 'Local Server'. They are mainly used for taking customer orders. Depending on your settings, they can also process payments, cancellations, and refunds.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_c1a8faf93c"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_3723372497"><b>What is Multiple Register Sync (MRS)?</b></h2><p class="no-margin"></p>
<p class="no-margin">Multiple Register Sync (MRS) is a feature that lets you connect several StoreHub POS devices in your store. You'll have one 'Main Register' (called the 'Local Server') and several 'Ordering Registers' (called 'Client Registers').</p><p class="no-margin"></p>
<p class="no-margin">This setup allows all connected registers to share and sync customer orders instantly. For example, a cashier can take an order on a Client Register, and another cashier can see and complete that order on the Main Register or another Client Register. This helps you serve customers faster and manage orders smoothly across your entire store.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_e3de1be7ff"><b>Requirements for Multiple Register Sync (MRS)</b></h2><p class="no-margin"></p>
<p class="no-margin">To ensure MRS works well, your devices and network need to meet certain requirements.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_452a7c43e8"><b>Software Requirements</b></h3><p class="no-margin"></p>
<p class="no-margin">You must update your StoreHub POS app to the latest version.</p><p class="no-margin"></p>
<p class="no-margin"><b>1. For iPad:</b></p><ul><li><p class="no-margin">On your iPad, go to the 'App Store'.</p></li></ul><ul><li><p class="no-margin">Search for 'StoreHub POS'.</p></li></ul><ul><li><p class="no-margin">Tap on the app and then tap 'Update' if an update is available.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047669314/ca315550bc110f7ab0f2f753a286/asynccode?expires=1779472800&amp;signature=cb41e5442ef22a4043fc4a67402c9af266229038cb154281ce7ea0ecf928fa57&amp;req=diAjEc94lIJeXfMW3nq%2BgTEUFlRtfwfokhnPb5a0iL8ioR9ZvvxGrpoPI67%2B%0AODist0kNNW5zsxx9O2jtlSDZZ5k%3D%0A" width="1150" height="970" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>2. For Android:</b></p><ul><li><p class="no-margin">Make sure all your sales data has been synced to the cloud.</p></li></ul><ul><li><p class="no-margin">When you open the StoreHub POS app, you should see a pop-up asking you to download and install the update.</p></li></ul><ul><li><p class="no-margin">After installation, close and re-open the app.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you encounter issues when updating your StoreHub App, contact us via <a href="https://care.storehub.com/en/articles/5727105-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> or send us an email at <a href="mailto:care@storehub.com" target="_blank" class="intercom-content-link">care@storehub.com</a>.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_652c33ccbc"><b>Network Requirements</b></h3><p class="no-margin"></p>
<p class="no-margin">A strong and stable network connection is crucial for MRS.</p><p class="no-margin"></p>
<p class="no-margin">1. If you are using Android Registers, connecting them with a 'LAN cable' (Ethernet cable) directly to your router is the most reliable option.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664556/d0cb4667b55b465c944fb1343043/asynccode?expires=1779472800&amp;signature=00f8c88ecaf547277218d8f9e021900842e045fd3987ef9a95ccae6f271286e0&amp;req=diAjEc94mYRaX%2FMW3nq%2BgU8BOMdmcNJTQ9pYnCNpYr2uYO8V3hm0HwvM5p9A%0AR8I%2FAPUE2TPTsMOmECHHV2pvWfw%3D%0A" alt="Rear view of an Android POS device with a LAN cable plugged into the Ethernet port." width="1298" height="978" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. For WiFi connections, we recommend connecting to your 'StoreHub router' for the best performance.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you're uncertain about the Wi-Fi password, please don't hesitate to contact our customer care team via <a href="https://care.storehub.com/en/articles/5727105-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a>.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">3. You need a minimum internet speed of '30 Mbps' (megabits per second) and a latency of less than '50ms' (milliseconds). Higher speed and lower latency are always better for smooth operation.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you're unsure about your network's readiness, please contact StoreHub Support for a '<a href="https://care.storehub.com/en/articles/6151574" target="_blank" class="intercom-content-link">Network Assessment</a>. This will help check if your shop's internet setup supports MRS.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_a940fbe600"><b>Hardware Requirements</b></h3><p class="no-margin"></p>
<p class="no-margin">MRS works with specific POS devices.</p><p class="no-margin"></p>
<p class="no-margin">1. The following POS Registers support Multiple Register Sync (MRS):</p><ul><li><p class="no-margin">iPad (running iOS 13.1 or newer)</p></li></ul><ul><li><p class="no-margin">Sunmi T2 (running Android 7)</p></li></ul><ul><li><p class="no-margin">iMin D4 (running Android 11)</p></li></ul><ul><li><p class="no-margin">iMin D1 (running Android 11)</p></li></ul><ul><li><p class="no-margin">iMin Falcon (running Android 11)</p></li></ul><ul><li><p class="no-margin">iMin Swan 1 (running Android 11)</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047673640/2ed581709afa3699d7c4712585f5/asynccode?expires=1779472800&amp;signature=b640ecbd1945e971c189ff4943100c10c2cfb82b285c2936c2d3907c8cb46453&amp;req=diAjEc95nodbWfMW3nq%2BgZh4H9uarIHsOWwqEPxGzh%2FTFW4KCpYqpZdAbi3H%0A0py%2BjvEYC2sXyoK1JQKlGYOX%2FwM%3D%0A" alt="Examples of supported StoreHub POS hardware: iPad, Sunmi T2, and iMin D4 devices." width="1145" height="794" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>When using iPads, you should use the same models for both the Cashier Register and the Ordering Register.</i></p></li></ul><ul><li><p class="no-margin"><i>If the Main Register is an Android device, its built-in printer can't be used by the Ordering register. Unlike network printers like CPQ6+, these are internal USB printers and work differently.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">2. You can set up a maximum of '5 ordering registers' (Client Registers) to connect to your Main Register (Local Server).</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>If more than 5 ordering registers are required for your store, please contact us for a <a href="https://care.storehub.com/en/articles/6151574" target="_blank" class="intercom-content-link">Network Assessment</a>.</i></p></li></ul><ul><li><p class="no-margin"><i>You can sync an iPad and an Android Register with each other.</i></p></li></ul></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><ul><li><p class="no-margin"><i>An iPad Pro can be synced with a Sunmi T2 and vice versa.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_708370e358"><b>Enable Multiple Register Sync (MRS) in BackOffice</b></h2><p class="no-margin"></p>
<p class="no-margin">The first step is to turn on MRS in your StoreHub BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">1. In your 'BackOffice', go to 'Settings'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664492/f6a88acec661343c167d44537a42/asynccode?expires=1779472800&amp;signature=2ab54d11c35ce8c3ee70364e298835f0532010e5777e6e23e4d29d2b26305380&amp;req=diAjEc94mYVWW%2FMW3nq%2BgXk20pyRDUq2aUNMUlsafgmRH1SzAIXAF1H6QUyd%0AdC%2BhirFDQQSjCDWxblZYxNkwW9o%3D%0A" alt="StoreHub BackOffice main menu showing the " settings option. width="2364" height="1472" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Under the 'F&amp;B' tab, scroll down to the 'General' section and enable 'Multiple POS Register Sync'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664481/0f9be1928d19eadacfc7a6c13769/asynccode?expires=1779472800&amp;signature=684c9cd0ced88a41c4715c372c22776c69a57de1c8482c1084c62e07bcdd3b20&amp;req=diAjEc94mYVXWPMW3nq%2BgTQpsZIN0XTus0qay4eIJXUfxIW%2F7JwXH1OIl9mt%0AmlVFjpv1E0y1y%2BcFVVfVYTdiTeU%3D%0A" alt="BackOffice F&amp;B settings page with the " multiple pos register sync toggle turned on. width="2366" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. A new section called 'Checkout Registers' will appear. Choose one of the two options:</p><ul><li><p class="no-margin"><b>'Local Server Only'</b></p><p class="no-margin">(This is the default setting) Only your main 'Local Server' register can process payments, cancellations, and refunds. All other 'Client Registers' can only take orders and save them.</p></li></ul><ul><li><p class="no-margin"><b>'Local Server and Client Registers'</b></p><p class="no-margin">This option allows <i>all</i> connected registers (both the 'Local Server' and 'Client Registers') to process payments, cancel orders, and issue refunds. Choose this if you want more flexibility for your cashiers.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664495/fa8252415e48c22c152ecdd1e202/asynccode?expires=1779472800&amp;signature=4897cb387359729f354e7865a767d2014f0cdb995f263e9ae00ad2609536631f&amp;req=diAjEc94mYVWXPMW3nq%2Bgfi0hCNc3YlRWwQ1FyhvpuYpKhR1WjtR%2FWQEWpFI%0AwUNhUoo08dptfoscqXZkaNiLs6g%3D%0A" alt="BackOffice " main registers section displaying two options: server only and client width="2364" height="1472" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. If you select 'Local Server and Client Registers', an 'Apply to Stores' dropdown will appear. Choose 'All Stores' or select specific stores where you want to enable this feature.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664593/b7feb3a5eb75c855c2ae8934b553/asynccode?expires=1779472800&amp;signature=d83130878a2fef72dc0231165af212ad31c8916c1638fb83ed3534022027ac58&amp;req=diAjEc94mYRWWvMW3nq%2BgaH9OJ6EaSCNpQ1Ix%2F4Fnv5NSQ5Nsayl97RsID90%0Au8DbEhjTrgKUZ1c64HIi9gaHDhQ%3D%0A" alt="BackOffice " apply to stores dropdown menu showing options settings or specific locations. width="2366" height="1478" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Click 'Save' to apply your changes.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note</i></b><i>:</i></p><ul><li><p class="no-margin"><i>To process payments, Client Registers must be updated to the latest POS app version. An internet connection is also required for Client Registers to cancel or refund orders.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_d0da67cc94"><b>Set Up Your Main Register (Local Server)</b></h2><p class="no-margin"></p>
<p class="no-margin">After enabling MRS in the BackOffice, you need to designate one of your POS devices as the 'Local Server'.</p><p class="no-margin"></p>
<p class="no-margin">1. On your chosen Main Register device, open the 'StoreHub POS App'.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap the three-line menu (≡) button on the top left side, then select 'Settings'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664490/38dcc381e6a1b305c1caa597431d/asynccode?expires=1779472800&amp;signature=c4159d70f597288c5c4a0f7e9d5ce45c34d6b1e48fe1e32c5211179f6e889a72&amp;req=diAjEc94mYVWWfMW3nq%2Bgfcec%2Baf0i139lo%2B%2BH%2FH8T1fmiUJWxPDzEEOdIiY%0AzdHUDDg9KUeAlg%2FcUMKlNS%2FHYbk%3D%0A" alt="StoreHub POS app side menu showing the " settings option. width="658" height="483" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap 'Multiple Register Sync (MRS)', then select 'Set this Register As Local Server'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664558/17663b6b7f38bcd6a835ed012214/asynccode?expires=1779472800&amp;signature=7992a98b9f911b21ea74eb9fee060b2b66ffecd2912a1c87ac5df1b8ef477d8c&amp;req=diAjEc94mYRaUfMW3nq%2BgcBXm9B6jf56XOxz%2BeyxJ4HXIRZqp2y1XQ2AulNo%0AzReD3IrPW6sqrGUb0lt5xa0hHQU%3D%0A" alt="StoreHub POS app " multiple register sync settings page with the this as local server button. width="1954" height="1444" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Once successfully activated, the page will show the name of your Main Register as the 'Local Server' and display its IP address.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664499/f07259d05693dd44afc225fd3e03/asynccode?expires=1779472800&amp;signature=3d22378ee03cc31f34f2c09d42b091df1bc6ea4bcc22331ad4e32faadaff49ca&amp;req=diAjEc94mYVWUPMW3nq%2Bgac4UlqtKUyGFNxrq5NbcBHlia6wbEtFczy4ISlm%0AujKttWpdmfSBvp7loREuvWqPd7I%3D%0A" alt="StoreHub POS app " multiple register sync settings page confirming the device is set as server with its name and ip address. width="1954" height="1446" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes</i></b><i>:</i></p><ul><li><p class="no-margin"><i>Ensure that 'Multiple Register Sync (MRS)' in the BackOffice is enabled for the option to appear on your Register.</i></p></li></ul><ul><li><p class="no-margin"><i>It is recommended that your Main Register has the best hardware.</i></p></li></ul><ul><li><p class="no-margin"><i>(Example: If you own an iPad 10th Gen and 9th Gen, use the former as the Main Register and the latter as the Ordering Register).</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_a4db3ed86c"><b>Connect Your Ordering Registers (Client Registers)</b></h2><p class="no-margin"></p>
<p class="no-margin">Now, connect your other POS devices as 'Client Registers' to the 'Local Server'.</p><p class="no-margin"></p>
<p class="no-margin">1. On your Ordering Registers, make sure they are connected to the <i>same network</i> (WiFi or LAN) as your Main Register (Local Server).</p><p class="no-margin"></p>
<p class="no-margin">2. Open the 'StoreHub POS App', tap 'Settings', and then select 'Multiple Register Sync (MRS)'. The screen should automatically indicate that it is connected to the local server.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664550/bb9f38a333330af56cae99a0bdc1/asynccode?expires=1779472800&amp;signature=2b687c31e6bb4c355e64ee343c12e9c716b27305d4157c0ee21dd79b4d714516&amp;req=diAjEc94mYRaWfMW3nq%2BgdwLoE9dPcOMbw0RW8pQWS7X2%2B8cQ07rUW0Y0kqY%0AnoO63UAkkz5N%2FMQoNJXWFRgOZUI%3D%0A" alt="StoreHub POS app " multiple register sync settings page on a client indicating successful connection to the local server. width="1954" height="1446" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. On your Local Server (Main Register), navigate back to the 'Multiple Register Sync (MRS)' settings page. You will see a list of all connected Client Registers.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664551/66efded6717eb3f8e7437045c411/asynccode?expires=1779472800&amp;signature=0f47634689b07e559d9a3c2f002488c2d74b9aa3ece36b85c3d0200021e7d905&amp;req=diAjEc94mYRaWPMW3nq%2BgVYigGVGSARdPDnmXGqtJezEW4i35QHOOzTBUI6H%0A5RzbvUdlcKTMOFpD58flkis4FAQ%3D%0A" alt="Main Register's " multiple register sync settings page displaying a list of connected client registers. width="1952" height="1444" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Check the status of each Client Register to confirm its checkout capability. This is only relevant if you enabled 'Local Server and Client Registers' in the BackOffice.</p><ul><li><p class="no-margin"><b>Ready for Checkout</b></p><p class="no-margin">If the register’s app is up-to-date, you will see no special indicator in the status column. It is ready to process payments.</p></li></ul><ul><li><p class="no-margin"><b>Unsupported</b></p><p class="no-margin">If you see '❗️Checkout Unsupported' with a sub-text like “Version 1.96.0+ required,” it means that register’s app is outdated. It can still sync orders but cannot be used for checkout until you update the app on that specific device.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2047664496/6faa9a3766bca4edbe4a3dcd1c57/asynccode?expires=1779472800&amp;signature=f224da1f654fb18479f022b87aa582252d7a3529822d9cd52d885d46786d22f6&amp;req=diAjEc94mYVWX%2FMW3nq%2BgVMmMznqyaxrxRYjmnQLn26Pj%2F381roYd4eqNfuo%0AC6zJwKvbCufQAU7%2BEdcqkZmsYLw%3D%0A" alt="Main Register's MRS settings page showing Client Register statuses, including " ready for checkout and unsupported warnings. width="1950" height="1438" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Once connected, test the system by creating a new order on one register and checking if it appears on all other connected registers.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>The Local Server has to be awake at all times.</i></p></li></ul><ul><li><p class="no-margin"><i>The Local Server must be connected to the network/WiFi at all times.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_958ffae6e5"><b>Prevent Syncing Issues</b></h2><p class="no-margin"></p>
<p class="no-margin">To keep your MRS system running smoothly, follow these tips:</p><p class="no-margin"></p>
<p class="no-margin"><b>1. Ensure Your Main Register is Always Awake</b></p><p class="no-margin"></p>
<p class="no-margin">Your Main Register (Local Server) must stay powered on and have the StoreHub POS App open throughout your business hours. If it goes to sleep or the app closes, orders may not sync correctly.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>2. Ensure Registers are Always Connected to the Correct Network</b></p><p class="no-margin"></p>
<p class="no-margin">All your registers (Local Server and Client Registers) must be connected to the <i>same</i> and <i>correct</i> network to avoid syncing errors.</p><p class="no-margin"></p>
<p class="no-margin">Learn how to set a default network connection <a href="https://care.storehub.com/en/articles/5765293-how-to-manage-network-settings-for-your-storehub-pos-and-printer" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_4e902f2c66"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 220px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 220px;"><p class="no-margin">Encountering Syncing Issues</p></td><td><p class="no-margin">Please reach out to our Care team via <a href="https://care.storehub.com/en/articles/5727105-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">Live Chat</a> and provide the following:</p><p class="no-margin"></p>
<p class="no-margin">1. Floor plan of your restaurant.</p><p class="no-margin"></p>
<p class="no-margin">2. A video showing the location of your router, POS Register and areas where your ordering registers will be carried.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_57b47805a7"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Can I use MRS if I only have one POS device?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No, MRS is designed for businesses with multiple POS devices to sync orders across them. If you only have one device, you don't need MRS.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. What happens if my internet connection goes down while using MRS?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>MRS relies on your local network to sync orders between registers. If your internet connection is unstable or goes down, syncing might be affected. It's crucial to have a stable network as outlined in the requirements.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Is there a limit to how many Client Registers I can connect?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, you can connect a maximum of 5 Ordering Registers (Client Registers) to your Main Register (Local Server).</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email support@storehub.com.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or contact support for further assistance.</p><p class="no-margin"></p>
```
