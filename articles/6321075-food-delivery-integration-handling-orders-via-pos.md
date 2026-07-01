# Food Delivery Integration: Handling Orders via POS

## Article metadata

| Field | Value |
|---|---|
| Article ID | `6321075` |
| Public URL | https://care.storehub.com/sv/articles/6321075-food-delivery-integration-handling-orders-via-pos |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-10-13 10:51 UTC |
| Last updated in Intercom | 2026-03-11 05:45 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<h1 id="h_ec29741581"><b>Introduction</b></h1><p class="no-margin"></p>
<p class="no-margin">This article describes how to integrate food delivery into a POS system for merchants</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_9aa607da53"><b>Quick Links</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin"><a href="#h_8f73ae0640" target="_blank" class="intercom-content-link">Handle Orders - foodpanda</a></p></li><li><p class="no-margin"><a href="#h_43975f0fe6" target="_blank" class="intercom-content-link">Handle Orders - ShopeeFood</a></p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_99072527ef"><b>Handle Orders - foodpanda</b></h1><p class="no-margin"></p>
<p class="no-margin">1. On the foodpanda tablet, a notification will appear when a customer places an order and a driver is assigned to the order.</p><p class="no-margin">2. Merchants must click "<b>accept</b>" on the foodpanda tablet to accept the order. <br>(There is an option to automatically accept orders, but merchants must coordinate this with their foodpanda Key Account Manager).</p><p class="no-margin">3. foodpanda tablet will generate a receipt.</p><p class="no-margin">4. In addition, the POS terminal will receive an order-specific notification at the same time.</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://storehub-6d579e8d80eb.intercom-attachments-7.com/i/o/533504081/b496d14be987e648c1f99d67/TNooWv3Cjg4P8bNmNAtnldBBtezwDlBz7FhMxiCxVWraZxDxQZbq4Zeege8q_OhzOTfhUk0Qf6ZYDGJsBap2_Bv_UHb76DuuD61qcw5OZ8S-mgAiMvh2Rp-nMeDzi2G1S0ApwkgxB6QBGJ9-Wg?expires=1779408000&amp;signature=375cf56fc49ad21ee26d4bc09e0bb23f3d3b858afe4b31bba17c434eeebf449f&amp;req=cSMkE8l6nYleFb4V1XW4gTGWUMiag6FME5H4iAFNi%2BzikniSUmsGXxSdZXSx%0AfUSPGSDebBYDExb%2FQdlAy%2BumaA%3D%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin">5. Kitchen docket will print out orders. Do refer to the following image:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Order numbers will be appended with <b>‘FP’-&lt;order number&gt;</b></p><ul><li><p class="no-margin">Order printed from the kitchen docket</p></li><li><p class="no-margin">Receipt printed from foodpanda tablet</p></li></ul></li></ul><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://storehub-6d579e8d80eb.intercom-attachments-7.com/i/o/533504092/e953bc3d38c6b7c42113cabf/Eci3NWg1Is2sVc_pqHLkrJbalPEWurO_TE4s8s1jW12l6C_uauL9BUN08EFv2y_Esw8ey7Oea0TB4dHU70eWxlVYYtIQlYP5g18OzI0xO885Bp0xQRQYdfS2gv1i_uKzyU_8YwkLYgtu37F6TQ?expires=1779408000&amp;signature=e54f359c3655d24799964b6913ce1c6d95704c5b313dd2264d321f4987d0d5a7&amp;req=cSMkE8l6nYhdFb4V1XW4gc0UFOksfSpyf2ek0DDlj%2BosBgZncWk%2FUnj9aiTn%0AkgpSG6O4z5GR6XqoCqsa8Z0cbw%3D%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin">6. To examine orders displayed at the POS System. Order status and past order status are also viewable on the POS System.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-7.com/i/o/533504106/0ba5e82b341c60087e5f6376/26QhiIW4qF6BBaHfGPHzIVC6oGRFywJ_4bMBi0axUbc0dgfY_etjFCWttE2gkEBLTa5m60fRSS2XSfgzsLmy-2XhbbuuTcgWUd3_Unnqg0UvY0rQYDEARrYnvLX0FnvMsKwFG3pnOvywmc7OkA?expires=1779408000&amp;signature=107e4d201478e6aef187f449bede333949f5eabec43a8b1f3b127d3736a12647&amp;req=cSMkE8l6nIFZFb4V1XW4gWrIeSoz9JejYQ2Ko5Qv6Iw%2BaMxF%2FTrLz7iKZsx5%0AxwNhp0tjlWUv1oN5Kqp%2BzPpyKA%3D%3D%0A"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b98d8f455c"><b>Handle Orders - ShopeeFood</b></h1><p class="no-margin"></p>
<p class="no-margin">1. When a customer places an order and a driver is assigned to the order, the ShopeeFood tablet will receive a notification</p><p class="no-margin">2. A receipt will be printed from the ShopeeFood tablet</p><p class="no-margin">3. POS system will also receive a notification containing order details at the same time</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://storehub-6d579e8d80eb.intercom-attachments-7.com/i/o/533504118/c5b91555d95f68a8a5969d23/TNooWv3Cjg4P8bNmNAtnldBBtezwDlBz7FhMxiCxVWraZxDxQZbq4Zeege8q_OhzOTfhUk0Qf6ZYDGJsBap2_Bv_UHb76DuuD61qcw5OZ8S-mgAiMvh2Rp-nMeDzi2G1S0ApwkgxB6QBGJ9-Wg?expires=1779408000&amp;signature=f9421c7ef63347f78f0c4ecd30b74c11dbc630556885ac6db8c1f918b585d770&amp;req=cSMkE8l6nIBXFb4V1XW4gd4FmonYsd5gxfEL3dpr0pXfthJCxmF6MRl1Xjan%0AaHwkpjJc1u4McYGlohAKeeAJUw%3D%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin">4. Kitchen docket will print out orders. Do refer to the following image:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Order numbers will be appended with <b>‘SF’-&lt;order number&gt;</b></p><ul><li><p class="no-margin">Order printed from the kitchen docket</p></li><li><p class="no-margin">Receipt printed from ShopeeFood tablet</p></li></ul></li></ul><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://storehub-6d579e8d80eb.intercom-attachments-7.com/i/o/533504125/cad7ada724fc2c53db15ba5b/1douDQhzoSnjWCi2tJ7XaiF1bai1iH2LfLGqEd_lP2ETNEwSyj4EQrGeGF0nU9rUBkVaI-q8xY5T1LouG2tWsl-FvQkY37f3SKGCFK2eSfBY59rhh3KKoe-SoMqAJQfNjFsu3YzFF4ssmHEVOw?expires=1779408000&amp;signature=8bec942fd2087a6bae21ac6e10fc3495d5225ef4abfd57fc28f87de1e1593696&amp;req=cSMkE8l6nINaFb4V1XW4gSQkoDuTBFweLgU4CvpUeCJXZfbdUP0w1Pe6qWYI%0AQq2HHhjXdxxpzKON%2FwyclU49%2Bw%3D%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin">5. To view orders displayed in POS. Order status/past order status can also be viewed on POS</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-7.com/i/o/533504133/77a3873711ac97534bb793f7/OLy3DxE4e7XB_Hs0Ux02hCmt7DN6j1AJyOIsqnN2XEvK61aIegjM_X-_QBYzcMXUr8rCZyRCWbgLDi-c-W8iPfb75-2RRASMJkPxzM0OkpBu-2jg8oGdaGr9Ai35NtIZApW3MgwMcaDR3qvRdg?expires=1779408000&amp;signature=9c78f25fde018b7524e54d8641e82f7a0f90ce30c9083fc60b46cc9607d1b0da&amp;req=cSMkE8l6nIJcFb4V1XW4gVZzr6zOe396%2FPin3UHrCR%2B2xddTMvQfSJM2%2BIET%0AH1J8ZL0lC%2BoNxo%2BJBOfIOUpR1g%3D%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin"><a href="#h_af3a67cddf" target="_blank" class="intercom-content-link">(Back to top)</a></p><p class="no-margin"></p>
```
