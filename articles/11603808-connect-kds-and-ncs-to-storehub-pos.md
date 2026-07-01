# Connect KDS and NCS to StoreHub POS

## Article metadata

| Field | Value |
|---|---|
| Article ID | `11603808` |
| Public URL | https://care.storehub.com/en/articles/11603808-connect-kds-and-ncs-to-storehub-pos |
| State | **published** |
| Locale | en |
| Created in Intercom | 2025-06-18 14:50 UTC |
| Last updated in Intercom | 2025-06-19 05:58 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Description

This guide explains how to set up and link your Kitchen Display System (KDS) and Number Calling System (NCS) to your StoreHub POS system.

## Body

```html
<h1 id="h_2fa7477884"></h1><div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><h2 id="h_1899e1270b"><b>Who is This Article For?</b></h2><ul><li><p class="no-margin">Merchants who have already installed the KDS and NCS hardware. </p></li></ul><ul><li><p class="no-margin">Store owners or managers with access to BackOffice and POS device settings.</p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_446d14e08a"><b>Before You Begin</b></h1><p class="no-margin"></p>
<p class="no-margin">Make sure you have the following:</p><p class="no-margin"></p>
<p class="no-margin">1. StoreHub KDS and NCS licenses.</p><p class="no-margin"></p>
<p class="no-margin">2. iMin Swan 1K for KDS.</p><p class="no-margin"></p>
<p class="no-margin">3. TV + Mi TV Stick for NCS (if applicable).</p><p class="no-margin"></p>
<p class="no-margin">4. StoreHub Android or iPad POS.</p><p class="no-margin"></p>
<p class="no-margin">5. Wi-Fi connection (all devices on the same network).</p><h2 id="h_76b6d5af1f"></h2><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_d3d5caf636"><b>Step 1: Install and Configure the KDS App</b></h1><p class="no-margin"></p>
<p class="no-margin">You can set up your KDS screens to show different types of orders or items.</p><p class="no-margin"></p>
<p class="no-margin">1. Download the 'StoreHub KDS App' from the iMin App Store on the iMin Swan 1K.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1577044473/e72e57eab42b8e16e96c75d6c797/asynccode?expires=1779408000&amp;signature=93ba09aac110b7bf4f251c772b488804fdead0ba084edf9db65242f19cc5e2e2&amp;req=dSUgEcl6mYVYWvMW3nq%2BgWtd7CZjD20IX%2F4cLWmofoN9l1767fea25Nf39ss%0AvptYvPEsKHNDEnuAd72uT0PzDZ8%3D%0A" width="238" height="238" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Launch the app and tap the 'Settings' icon.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1577044476/dd4290c77fe586d722e2a11ffeb4/asynccode?expires=1779408000&amp;signature=2e04ea8c4585d262751398c83eb5ca28eb70d44a8311c319ce1c94c97e764788&amp;req=dSUgEcl6mYVYX%2FMW3nq%2Bgbsj2DJk2j%2FWO8a5s1CWmCes8OzWW2VFNALQOUnr%0Aw%2BMZW9y72GvhnDWhk2AfSjLbN9U%3D%0A" width="821" height="473" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap 'Rename' to give the screen a name that matches its location (e.g., Kitchen, Drinks).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1577044463/23a6462b25d89151f56246a6edf4/asynccode?expires=1779408000&amp;signature=8e54532727fd515eccfbc8f240e9f1e685cf656462c8e1a06b859c1c3309f26a&amp;req=dSUgEcl6mYVZWvMW3nq%2BgeKzsu6fBmiSoe5OcDsdURCv94iZT4QzfSYBnxa%2F%0AJgqvgnqh1fNW8abxF0aMTU%2B14gM%3D%0A" width="821" height="472" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Display Settings' to choose the display type:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1577044465/078bc00f073a05945e93e0c804fa/asynccode?expires=1779408000&amp;signature=b3a93b6c9622f1175625a612af846b85047727ded919075a113bbdf21eff9fb1&amp;req=dSUgEcl6mYVZXPMW3nq%2BgXXHtKdTFnb7ReU80h6ondjgFPgb115Kvr0WhdLY%0ADFthvY6veMBrM8lwkBe2dFST1pg%3D%0A" width="820" height="470" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<details><summary><h3 id="h_99b9d5d847"><b>Expo Display</b></h3></summary><div class="collapsible-section-content"><p class="no-margin"></p>
<p class="no-margin">Shows entire orders, bumping here updates NCS.</p><ul><li><p class="no-margin">Recommended for Quick-Serve setups.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1577046376/3d765d484c94e16f8064ac42e08b/asynccode?expires=1779301800&amp;signature=2cfb7ed4a5b4caa022feffee97d75c219082f85d8093ccde43e7408483ba94fe&amp;req=dSUgEcl6m4JYX%2FMW1HO4zUy8nx8rUmTanpZl5vUUiyIbGq%2BBSphGie1NfTnW%0Aa%2Fu9%0A" width="491" height="446" style="height: auto;"></div><p class="no-margin"></p>
</div></details><p class="no-margin"></p>
<p class="no-margin"></p>
<details><summary><h3 id="h_45cdf175e1"><b>Prep Display</b></h3></summary><div class="collapsible-section-content"><p class="no-margin"></p>
<p class="no-margin">Shows only items assigned to this station. Best for Full-Service dining with multiple prep areas.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1578031393/ab9173850b064087b4171621fa44/asynccode?expires=1779301800&amp;signature=c64a0123aef73b6822ec7a9a5a33a3e640eb55f42d3d36a21a1aaa755957efa3&amp;req=dSUgHsl9nIJWWvMW1HO4zSJI%2FFYWr8saT1t098jqu4A3oewbUx7rhFJkQoxO%0AkXPg%0A" width="490" height="445" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">Choose the kitchen station(s) to show. This applies only to Prep Display.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: If no stations appear, add them via BackOffice and sync your POS.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
</div></details><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Select your preferred 'Order Ticket Layout'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1577049889/01cb04d94c8730ca92eb562fc8dc/asynccode?expires=1779408000&amp;signature=01211e73d55881b8aaf1f93907fafacf487385542705027c6c219c38a84a91cf&amp;req=dSUgEcl6lIlXUPMW3nq%2BgTPGA8ResItPE3TR58kPPlXHepzUGrLtA6BUQRkc%0AH0zM6s7Of5SRlCIR44Jfg6EXtFI%3D%0A" width="821" height="467" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_556be14f32"><b>Step 2: Configure the Number Calling System <i>(Optional)</i></b></h1><p class="no-margin"></p>
<p class="no-margin">Only follow this step if your business uses NCS.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_f7e62c7745"><b>Setup Video:</b></h3><p class="no-margin"></p>
<div class="intercom-h2b-video"><iframe src="https://www.loom.com/embed/68356bff74b24f0688e6cbb661e9ea24" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen allow="autoplay; fullscreen; picture-in-picture; encrypted-media"></iframe></div><h3 id="h_db5efa0ac5"><b>Setup Steps:</b></h3><p class="no-margin"></p>
<p class="no-margin">1. Turn on the TV and select the HDMI input with the Mi TV Stick.</p><p class="no-margin"></p>
<p class="no-margin">2. Complete the on-screen Mi TV Stick setup:</p><ul><li><p class="no-margin">Press and hold the button for a few seconds.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Select your language.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Select your region.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Skip connecting to Android with your phone.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Connect to your Wi-Fi network (make sure it's the same network as your POS).</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sign in to your Google account.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Accept the terms of service.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Choose whether to install extra apps.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Click on Agree with Mi Terms and conditions.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Click on Google Play Store</p><p class="no-margin"></p>
</li><li><p class="no-margin">Search for Number Calling System App.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Click on Install.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Click Open once installation completes.</p></li></ul><p class="no-margin"></p>
<h1 id="h_8474f99647"><b>Step 3: Activate Licenses in StoreHub BackOffice</b></h1><p class="no-margin"></p>
<p class="no-margin">1. Log in to StoreHub BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">2. Go to 'Settings', 'then Kitchen Display System'.</p><p class="no-margin"></p>
<p class="no-margin">3. Find your store and toggle ON the license.</p><p class="no-margin"></p>
<p class="no-margin">You’ll see how many licenses are available and how many are active.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"></p>
<p class="no-margin"><b><i>Example</i></b><i>: '1/1 activated'</i></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1578037196/83cab6b6d2bd0e3cb432b853c9a9/asynccode?expires=1779408000&amp;signature=bcd6e3d4777cd5e53eed69cba941965de1a19c4e4450c0e4edec5cc9e8d43cfa&amp;req=dSUgHsl9moBWX%2FMW3nq%2Bga8K6pOyXM5zAmtzgTCddNWMNDJcDjCPFTPT2h8F%0A1dG7l%2BHgn8%2FihrqJ1Y1h%2FoncFlU%3D%0A" width="2088" height="1378" style="height: auto;"></div></div><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes</i></b><i>:</i></p><ul><li><p class="no-margin"><i>KDS must be enabled for NCS to function.</i></p></li></ul><ul><li><p class="no-margin"><i>You can enable KDS alone without using NCS.</i></p></li></ul><ul><li><p class="no-margin"><i>If you want to deactivate or switch your KDS device to a different store, toggle OFF the current store, and confirm deactivation. This will free up the license for reassignment.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_699ca7caec"><b>Step 4: Pair KDS and NCS Devices to Your POS</b></h1><p class="no-margin"></p>
<h2 id="h_2cbf88f1f4"><b>Pair the KDS:</b></h2><p class="no-margin"></p>
<div class="intercom-h2b-video"><iframe src="https://www.loom.com/embed/44c925d3a0a54a88a06939a1cdee28e7" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen allow="autoplay; fullscreen; picture-in-picture; encrypted-media"></iframe></div><p class="no-margin">1. On your POS, go to 'Settings' then 'Kitchen Display System'.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Search for Kitchen Display System' and 'Pair' on your KDS device once it appears.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note: </i></b><i>Make sure KDS device is on the same Wi-Fi and running the KDS app.</i> </p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_d912a60afb"><b>Pair the NCS (Optional):</b></h2><p class="no-margin"></p>
<div class="intercom-h2b-video"><iframe src="https://www.loom.com/embed/fe8b8d5ae3664a27a87b043046a188bb" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen allow="autoplay; fullscreen; picture-in-picture; encrypted-media"></iframe></div><p class="no-margin">1. On your POS, go to 'Settings' then 'Number Calling System'.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Search for Number Calling System' and 'Pair' on your NCS device once it appears.</p><p class="no-margin"></p>
<p class="no-margin"><i><a href="https://intercom.help/storehub-q-testing/en/articles/11603808-connect-kds-and-ncs-to-storehub-pos#h_446d14e08a" target="_blank" class="intercom-content-link">(Back To Top)</a></i></p><p class="no-margin"></p>
```
