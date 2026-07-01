# [ALL] Backend: Auto Payment Reconciliation (Released : 18/11/2020)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727207` |
| Public URL | https://care.storehub.com/en/articles/5727207-all-backend-auto-payment-reconciliation-released-18-11-2020 |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:31 UTC |
| Last updated in Intercom | 2026-03-13 03:54 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Article Date</b></p></td><td><p class="no-margin">16th Nov 2020</p></td></tr><tr><td><p class="no-margin"><b>Update Type</b></p></td><td><p class="no-margin">New Feature</p></td></tr><tr><td><p class="no-margin"><b>Feature</b></p></td><td><p class="no-margin">Payout</p></td></tr><tr><td><p class="no-margin"><b>Platform</b></p></td><td><p class="no-margin">Backend</p></td></tr><tr><td><p class="no-margin"><b>Environment</b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>Product Manager</b></p></td><td><p class="no-margin">Elwin</p></td></tr><tr><td><p class="no-margin"><b>Country</b></p></td><td><p class="no-margin">MY, TH, PH, SG</p></td></tr><tr><td><p class="no-margin"><b>User</b></p></td><td><p class="no-margin">StoreHub Internal</p></td></tr><tr><td><p class="no-margin"><b>(Confirmed) Release Date</b></p></td><td><p class="no-margin">18th Nov 2020</p></td></tr><tr><td><p class="no-margin"><b>Status</b></p></td><td><p class="no-margin">Released</p></td></tr><tr><td><p class="no-margin"><b>Public Article URL</b></p></td><td><p class="no-margin">-</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_8ee952e94e"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_9665d91387" target="_blank" class="intercom-content-link">What is It About?</a></p></li><li><p class="no-margin"><a href="#h_5833adb3bf" target="_blank" class="intercom-content-link">What is the Purpose?</a></p></li><li><p class="no-margin"><a href="#h_e422af153f" target="_blank" class="intercom-content-link">What is the Existing Practice?</a></p></li><li><p class="no-margin"><a href="#h_bfad51ae3c" target="_blank" class="intercom-content-link">What is the New Practice?</a></p></li><li><p class="no-margin"><a href="#h_b3348ea79b" target="_blank" class="intercom-content-link">What is the Benefit?</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_9665d91387"><b>What is It About? </b></h1><p class="no-margin"></p>
<p class="no-margin">Automatic reconciliation of payment details between StoreHub database &amp; payment gateway</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5833adb3bf"><b>What is the Purpose? </b></h1><p class="no-margin"></p>
<ol><li><p class="no-margin"><b>Automation required for more-frequent payout</b><br>This is a crucial step to support more-frequent payout while ensuring StoreHub does not settle money which we never received in the beginning.</p></li><li><p class="no-margin"><b>Ensure the received amount is accurate</b><br>We will compare the amount received at payment gateway, to the amount recorded in database.</p></li><li><p class="no-margin"><b>Identify transactions with payment issues</b><br>For example: Payment received, but transaction failed on StoreHub</p></li></ol><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e422af153f"><b>What is the Existing Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">Payment reconciliation is done manually, where settlement reports from payment gateway were retrieved and compared manually during reconciliation.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_bfad51ae3c"><b>What is the New Practice? </b></h1><p class="no-margin"></p>
<p class="no-margin">Payment reconciliation will follow the process as per below:</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/432149802/827788fc63748296dfc5501c/b1.jpg?expires=1779408000&amp;signature=66c64b125fdb64cc92a848f6c544fbfb340aaf89ee4695b7ed10981fc0dc3559&amp;req=cCMlF813lYFdFb4V1XW4gdW1JrpG5oiY6E%2BXIb70CpBZe42Y91M3R6Y6oNRt%0AnBlKzSuRtcE2Fahh5rxhEbngSA%3D%3D%0A" width="1741" height="1135" style="height: auto;"></div><p class="no-margin"></p>
<ol><li><p class="no-margin">After merchant makes the payment, a payout item will be created on StoreHub side. Each Payout Item will start with the status of <b>'pendingReconciliation'</b>.<br><br>​</p></li><li><p class="no-margin">Each day, auto reconciliation will be performed based on:<br>​</p><ul><li><p class="no-margin"><b>Gateway Record</b> (Settlement Details) collected from payment gateway</p></li><li><p class="no-margin"><b>Payout item</b> generated from each successful transaction by the merchant<br><br>​</p></li></ul></li><li><p class="no-margin">When comparing between Payout Items and Gateway Records:</p><ul><li><p class="no-margin">If the Transaction payment amount matches the Gateway Records, the status will be changed to <b>‘Pending’</b> and it is ready for payout later on.</p></li><li><p class="no-margin">If the Transaction payment amount does not match the Gateway Records, the status will be changed to <b>‘reconciliationFailed’</b>. A Reconciliation Discrepancy record will be generated.<br><br>​</p></li></ul></li><li><p class="no-margin">At Payout day, IST will only include <b>‘Pending’</b> Payout Items. Payout items with status of <b>‘reconciliationFailed’ </b>will not be paid out to merchants.</p></li></ol><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b3348ea79b"><b>What is the Benefit?</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>Prevents Incorrect Payout to Merchants</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Advantage</b></p><p class="no-margin">Automated payment reconciliation will ensure that the payouts to merchants are all accurate and there will be no complains/issues from merchants</p><p class="no-margin"></p>
<p class="no-margin"><b>Benefit</b></p><p class="no-margin">The number of incorrect payouts will reduce dramatically. And this will allow StoreHub to have the option to do more frequent payouts in the future</p>
```
