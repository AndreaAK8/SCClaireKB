# QBO Troubleshooting: How to Check Quantity on Hand Products Dated Before Inventory Start Date

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727090` |
| Public URL | https://care.storehub.com/en/articles/5727090-qbo-troubleshooting-how-to-check-quantity-on-hand-products-dated-before-inventory-start-date |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:29 UTC |
| Last updated in Intercom | 2026-03-13 03:53 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **11** |
| Share of all FIN citations | 0.03% |
| Resolution rate (FIN resolved on own) | **36.4%** |
| Routing rate (FIN routed to human) | 54.5% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 4 |
| Routed count | 6 |
| Abandoned count | 0 |
| Rated by customer | 2 convs |
| Average rating | 4.00 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 1 |
| Avg FIN messages per conv | 12.3 |
| Avg customer messages per conv | 11.0 |
| First cited | 2025-12-03 15:07 UTC |
| Last cited | 2026-04-14 14:02 UTC |

## Description

Solution to  "Transactions with inventory (QOH) products can't be dated earlier than the Inventory Start Date for the product".

## Body

```html
<p class="no-margin"></p>
<h1 id="h_d50e67255f"><b>What You Will Learn In This Guide </b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Learn how to handle troubleshooting for the error Transactions with inventory (QOH) products can't be dated earlier than the Inventory Start Date for the product".</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_72c9667ddf"><b>Important Notes </b></h1><ul><li><p class="no-margin">Transactions with inventory (QOH) products can't be dated earlier than the Inventory Start Date for the product -<br>Means that within that shift that cannot be synced, the start date of a product(s) in StoreHub is earlier than its start date in QBO. <br>To rectify this problem, you will need to trace the item(s) causing this issue, and change its Inventory Start Date in QBO.</p></li></ul><ul><li><p class="no-margin">In future, when importing products into QBO, double check the "Quantity as-of Date", and make sure that the date selected is before the date that you entered the item into StoreHub.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_27dab223e9"><b>How to Troubleshoot</b></h1><p class="no-margin"></p>
<p class="no-margin">First, we need to identify the product(s) that is causing the error and remove them from QBO.</p><p class="no-margin"><i> </i></p><p class="no-margin">1. Go to QBO, click on Settings then select Products and Services; click on Run Report.</p><p class="no-margin"></p>
<p class="no-margin">2. Customise then Created Date: Select Custom, then Set From to be the next day of the problematic shift; click on Run Report. </p><p class="no-margin"></p>
<p class="no-margin">The report generated is a list of products that have been created on or after the selected date.</p><p class="no-margin"></p>
<p class="no-margin">3. Note down all the items on the report, and delete all of them on QBO.</p><p class="no-margin"></p>
<p class="no-margin">Now we need to add the deleted item(s) back into QBO.</p><p class="no-margin"></p>
<p class="no-margin">4. Go to StoreHub, select Settings, click on Add-Ons then Check Refresh Products Mapping on Save, then Click Save and Resume.</p><p class="no-margin"></p>
<p class="no-margin">5. Click Export Unmatched Products.</p><p class="no-margin"></p>
<p class="no-margin">6. Go to QBO, select Settings then click Import Data, select Products and Services.</p><p class="no-margin"></p>
<p class="no-margin">7. Click Choose File and select the unmatched products file that you have just downloaded from StoreHub then click Continue.</p><p class="no-margin"></p>
<p class="no-margin">8. A page will then load with all the product and services. </p><p class="no-margin"></p>
<p class="no-margin">Click Continue until you reach the Review Data tab. </p><p class="no-margin"></p>
<p class="no-margin">Please change the Quantity as-of-date to before the day you created the items in StoreHub. </p><p class="no-margin"></p>
<p class="no-margin">Click Import and you should be done.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/569561567/fb1052be69da815c7c4d1ed4/image.png?expires=1779408000&amp;signature=7142f34f32ed8075e262fa14172fc63494f976eaed01d026d6f0fadc6eeb4ec1&amp;req=cSYuE89%2FmIdYFb4V1XW4gYsOUcvUTrl%2F27KxqEdm8iH4h7vm5udxfB41IVAP%0A7T2E4zaJvj6GYTZ9RnMBcdUWEg%3D%3D%0A" width="1778" height="318" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">9. Go back to your shift report in StoreHub and click Sync for all the shifts that are not synced.</p><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_ee1cc29434" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_b80a179ac2">Having issues with QBO? Learn how to troubleshoot for missing Txnid in this <a href="https://care.storehub.com/en/articles/5727085" target="_blank" class="intercom-content-link">article</a>.</h3>
```
