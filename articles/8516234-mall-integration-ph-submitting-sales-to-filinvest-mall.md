# Mall Integration: [PH] Submitting Sales to Filinvest Mall

## Article metadata

| Field | Value |
|---|---|
| Article ID | `8516234` |
| Public URL | https://care.storehub.com/en/articles/8516234-mall-integration-ph-submitting-sales-to-filinvest-mall |
| State | **published** |
| Locale | en |
| Created in Intercom | 2023-10-26 02:57 UTC |
| Last updated in Intercom | 2026-03-11 05:50 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **29** |
| Share of all FIN citations | 0.09% |
| Resolution rate (FIN resolved on own) | **48.3%** |
| Routing rate (FIN routed to human) | 41.4% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 14 |
| Routed count | 12 |
| Abandoned count | 0 |
| Rated by customer | 0 convs |
| Average rating | — / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 0 |
| Avg FIN messages per conv | 13.7 |
| Avg customer messages per conv | 12.6 |
| First cited | 2025-11-20 04:00 UTC |
| Last cited | 2026-05-16 23:37 UTC |

## Description

Here is how to upload sales reports to Filinvest Tenant Sales Portal. This is only needed if your business operates in Filinvest malls.

## Body

```html
<h1 id="h_0a6875d8f4"><b>What You Will Learn In This Guide</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Instructions on how to transfer sales reports to the Filinvest Tenant Sales Portal.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_61e9b49a4f"><b>Important Notes</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">You will need a license for mall integration <i>(speak to your account manager to find out more)</i></p><p class="no-margin"></p>
</li><li><p class="no-margin">SH Connector (<a href="https://apps.apple.com/my/app/sh-connector/id1437778209" target="_blank" class="intercom-content-link">iPadOS</a> / <a href="https://apps.apple.com/my/app/sh-connector/id1437778209" target="_blank" class="intercom-content-link">Android</a>)</p><p class="no-margin"></p>
</li><li><p class="no-margin">POS, v1.51 or above</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_d6f4d63159"><b>How to setup SH Connector</b></h1><p class="no-margin"></p>
<p class="no-margin">1. Download SH Connector to your iPad or Android POS.</p><p class="no-margin"></p>
<p class="no-margin">2. Login to your account.</p><p class="no-margin"></p>
<p class="no-margin">3. Setup new connection.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/862254139/538e0f4e7635b08a32c07929/image.png?expires=1779408000&amp;signature=d6216c53b88443c5a6406301de07206b1bb5feb5e26efe9141d1512c7fa5d9d7&amp;req=fCYlFMx6nIJWFb4V1XW4gQkzQbPhOTl1L5ScUUrJlZv8neEVSssOVkdFpOlD%0ArB5b02vZ8iNAH8KKoLUf9P7Dqg%3D%3D%0A" width="667" height="501" style="height: auto;"></div><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin">Select a store</p></td><td><p class="no-margin">Choose the store for this reporting purpose</p></td></tr><tr><td><p class="no-margin">Start date</p></td><td><p class="no-margin">(any)</p></td></tr><tr><td><p class="no-margin">Mall</p></td><td><p class="no-margin">Filinvest</p></td></tr><tr><td><p class="no-margin">IP Address</p></td><td><p class="no-margin">(Leave blank)</p></td></tr><tr><td><p class="no-margin">Port</p></td><td><p class="no-margin">(Leave blank)</p></td></tr><tr><td><p class="no-margin">Username</p></td><td><p class="no-margin">(Leave blank)</p></td></tr><tr><td><p class="no-margin">Password</p></td><td><p class="no-margin">(Leave blank)</p></td></tr><tr><td><p class="no-margin">Machine No./Tenant No.</p></td><td><p class="no-margin">(Check with Filinvest for your Tenant Code)</p></td></tr><tr><td><p class="no-margin">Path</p></td><td><p class="no-margin">/</p></td></tr><tr><td><p class="no-margin">Sales type</p></td><td><p class="no-margin">(Check with Filinvest for your Sales Type)</p></td></tr><tr><td><p class="no-margin">Tenant No.</p></td><td><p class="no-margin">(Leave blank)</p></td></tr><tr><td><p class="no-margin">Is it Pharma (Optional)</p></td><td><p class="no-margin">(any)</p></td></tr></tbody></table></div><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> If the "Port" field is filled with the number <b>22</b>, ensure to remove the number and leave the field blank.</i></p></div><p class="no-margin"></p>
<p class="no-margin">4. Click ‘Test and save connection’ to save the setting.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_719753454b"><b>How to upload reports?</b></h1><p class="no-margin"></p>
<p class="no-margin">1. At the end of the business day, <a href="https://care.storehub.com/en/articles/7054637-how-to-view-f-b-and-retail-pos-reports-for-bir#h_a28f843b8d" target="_blank" class="intercom-content-link">close Z-Reading on your Register</a> </p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: if you’re closing sales on more than 1 register, you should close Z-Reading on each register.</i></p></div><p class="no-margin"></p>
<p class="no-margin">2. Launch SH Connector, and double tap on the date you want to download the report.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/862255249/2bd0f14545c4603da82e4e14/image.png?expires=1779408000&amp;signature=6f270754c67b6cf895295784ba8e2d593a540213b5220dbf700969ffaa41c4df&amp;req=fCYlFMx7n4VWFb4V1XW4galPXdcnFzWmHD09gyR5sm0YNZVZ%2BniXMs%2FMfju0%0AjEBxLlsNXDLG%2FrtbYqIG4Mr%2FCQ%3D%3D%0A" width="591" height="444" style="height: auto;"></div><p class="no-margin">3. Click ‘Export’ to download the files to your local folder. Note: If you have multiple register in the same store, this will generate reports from all registers that have a Z-reading report on that day.</p><p class="no-margin"></p>
<p class="no-margin">4. Open ‘Safari’ or any internet browser, and visit Filinvest Tenant Sales portal:<br>​<a href="https://tenantsales.filinvest.com.ph/Sales/Main/Upload" target="_blank" class="intercom-content-link">https://tenantsales.filinvest.com.ph/Sales/Main/Upload</a> </p><p class="no-margin"></p>
<p class="no-margin">5. Login with the given username and password (get from Filinvest). Set to remember me so you don’t have to login again the next day.</p><p class="no-margin"></p>
<p class="no-margin">6. Tap ‘Browse’ and select the files.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/862255750/41826cd45eb22f234d00a95b/image.png?expires=1779408000&amp;signature=9151cbce347d76962b222cc853493325e2aca61498d2c0c43c2b9fa1e2d91a63&amp;req=fCYlFMx7moRfFb4V1XW4gWEG2ZkLvZ725ozhx3x23JKEKrOTlPbyufMgVQyp%0AlKQEBAiCtHHMx%2F8Xk8AI4R8u5w%3D%3D%0A" width="1163" height="265" style="height: auto;"></div><p class="no-margin">7. Select the files you generated just now and upload. There’re 2 files per register per day, one start with ‘H’ (hourly report) and another one start with ‘S’ (daily sales report).</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/862256057/4f09719bbc4eebdff264c195/image.png?expires=1779408000&amp;signature=b73c85755dc746f1d2327193912cbb73b914d6df809ce3066f6e3a4ee822743f&amp;req=fCYlFMx4nYRYFb4V1XW4geM8Z531tnEoJeN48%2B7WJh%2BMxdepRYae865oIEmN%0AgoayLxBC5AKvJeBtHPLHhuDYVg%3D%3D%0A" width="642" height="482" style="height: auto;"></div><p class="no-margin">8. Tap the green save icon at the bottom right to upload the files.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/862304276/fe978cf91d25f0eea6c6fea5/image.png?expires=1779408000&amp;signature=e6de1f677ee95203c01d9d1f09152eac4f63862de2d1fc0db518cb3c1afb5d62&amp;req=fCYlFcl6n4ZZFb4V1XW4gQjr7TnkzkWgMrtbTmely20s6Kzb0ZadKeE8VNzE%0AhPr%2BlTRFTuHpAcNwYbTK3NnPSA%3D%3D%0A" width="740" height="556" style="height: auto;"></div><p class="no-margin">9. Done!</p><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_61e9b49a4f" target="_blank" class="intercom-content-link">(Back to Top)</a></i></p><hr><p class="no-margin"></p>
<h3 id="h_54227d8b8a"><b>Learn more about SH Connector in this <a href="https://care.storehub.com/en/articles/5879797-sh-connector-setup" target="_blank" class="intercom-content-link">article</a>.<br></b></h3>
```
