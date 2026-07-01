# How to Handle Payment Failures, Cancellations, and Refunds

## Article metadata

| Field | Value |
|---|---|
| Article ID | `14429540` |
| Public URL | https://care.storehub.com/en/articles/14429540-how-to-handle-payment-failures-cancellations-and-refunds |
| State | **published** |
| Locale | en |
| Created in Intercom | 2026-04-02 04:30 UTC |
| Last updated in Intercom | 2026-04-02 05:20 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **58** |
| Share of all FIN citations | 0.18% |
| Resolution rate (FIN resolved on own) | **50.0%** |
| Routing rate (FIN routed to human) | 32.8% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 29 |
| Routed count | 19 |
| Abandoned count | 0 |
| Rated by customer | 6 convs |
| Average rating | 3.33 / 5 |
| Bad ratings (1-2) | 2 |
| Good ratings (4-5) | 4 |
| Avg FIN messages per conv | 12.7 |
| Avg customer messages per conv | 9.6 |
| First cited | 2026-04-02 05:55 UTC |
| Last cited | 2026-05-19 08:40 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">Staff who need to handle payment issues, cancel orders, process refunds, or assist customers during technical difficulties while using the Kiosk.</p></div><p class="no-margin"></p>
<h2 id="h_5610f2a3c1"><b>Before You Begin</b></h2><p class="no-margin"></p>
<ul><li><p class="no-margin">Your POS register is operational and can accept payments.</p><p class="no-margin"></p>
</li><li><p class="no-margin">You have Manager level access for cancellations and refunds.</p></li></ul><ul><li><p class="no-margin">You have Manager PIN access for Kiosk settings.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b97c851b67"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<h2 id="h_2d0a71e0e3"><b>Handling Payment Failures</b></h2><p class="no-margin"></p>
<h3 id="h_e6157b06ee"><b>How To Handle Payment Errors or Timeout</b></h3><p class="no-margin">A "Payment Error" or "Payment Timeout" screen appears on the Kiosk with an error message such as:</p><p class="no-margin"></p>
<p class="no-margin"><b>Common Causes:</b></p><ul><li><p class="no-margin">Insufficient funds in customer's account.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Card declined by bank.</p><p class="no-margin"></p>
</li><li><p class="no-margin">QR payment timeout (customer took too long to scan).</p><p class="no-margin"></p>
</li><li><p class="no-margin">Network connectivity issues.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Card not enabled for online payments.</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2229003919/13e3aee7ddda677e8476aa281bdc/asynccode?expires=1779472800&amp;signature=c4cc390d808136d34a289980636dd2f1f950095206416f2b7dc449ab0c010840&amp;req=diIlH8l%2BnoheUPMW3nq%2BgZpAxOuGrrIC2%2BBJN6szkrUZoqOUMT%2F8QC%2Fzln12%0A0jXYVVTCZGiYJH%2FkYxM3yxVfkhA%3D%0A" width="500" height="883" style="height: auto;"></div><p class="no-margin"></p>
<h4 id="h_2278f97a45"><b>1. Guide Customer to Retry</b></h4><p class="no-margin">Ask the customer to tap <b>'</b>Retry' button on the Kiosk.</p><ul><li><p class="no-margin">If successful → Order is processed automatically with no further action needed.</p><p class="no-margin"></p>
</li><li><p class="no-margin">If fails again → Proceed to 'Change Payment Method'.</p></li></ul><p class="no-margin"></p>
<h4 id="h_ed7820dbd0"><b>2. Guide Customer to Change Payment Method</b></h4><ul><li><p class="no-margin">Ask the customer to tap 'Change Payment Method' button.</p></li></ul><ul><li><p class="no-margin">Customers can try a different payment option:</p><ul><li><p class="no-margin">Switch from QR to Card Terminal (or vice versa)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Try a different card</p></li></ul><p class="no-margin"></p>
</li><li><p class="no-margin">If successful → Order proceeds automatically.</p><p class="no-margin"></p>
</li><li><p class="no-margin">If online payment options are not suitable → Proceed to 'pay at counter'.</p></li></ul><p class="no-margin"></p>
<h4 id="h_1fb8b4e64e"><b>3. Guide Customer to 'Pay at Counter'</b></h4><ul><li><p class="no-margin">Ask the customer to select 'Pay at Counter'.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Kiosk prints a receipt with order details.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Customer brings receipt to the counter.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Process payment on POS using any available payment method (cash or card via external terminal)</p></li></ul><p class="no-margin"></p>
<h3 id="h_45a927db35"><b>How To Manually Approve a Transaction (When Customer Shows Proof of Payment)</b></h3><p class="no-margin">Sometimes a customer's payment is deducted from their account, but the order doesn't go through on the Kiosk due to network issues.</p><p class="no-margin"></p>
<p class="no-margin"><b>When To Use Manual Approval:</b></p><ul><li><p class="no-margin">Customer shows proof payment was made (banking app screenshot, transaction notification).</p><p class="no-margin"></p>
</li><li><p class="no-margin">Payment amount matches the order total.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Order did not process on the Kiosk.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Customer should not be charged twice.</p></li></ul><h4 id="h_1b690e6442"><b>How To Manually Approve:</b></h4><p class="no-margin"></p>
<p class="no-margin">1. Tap the top right corner of the Kiosk screen 3 times; a 'Manager PIN' prompt will appear</p><p class="no-margin"></p>
<p class="no-margin">2. Enter your 'Manager PIN'</p><p class="no-margin"></p>
<p class="no-margin">3. The manual approval screen appears</p><p class="no-margin"></p>
<p class="no-margin">4. Enter the reason for manual refund/approval (e.g., "Payment deducted but order failed", "Customer showed bank statement")</p><p class="no-margin"></p>
<p class="no-margin">5. Tap 'Confirm'</p><p class="no-margin"></p>
<p class="no-margin">6. The order will be processed and sent to the kitchen for preparation.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2229003937/fcd60fec12ddddc5d46e6fbfde6a/asynccode?expires=1779472800&amp;signature=79da4ae8a22e1a6dd7008761b965254395f6b98abbe9d93df10d927c87236514&amp;req=diIlH8l%2BnohcXvMW3nq%2BgY5yZ%2BBGnmEj1p2GWE8sZ42gUwFzYdRvz6MSsKZT%0AiM8BapbxnB3RNbWVSgWScGuJdck%3D%0A" width="500" height="889" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_9fa22f90a1"><b>Refunding Kiosk Orders</b></h2><p class="no-margin">You can only refund Kiosk orders manually through the POS Register. Refunds cannot be processed directly on the Kiosk device or the BackOffice.</p><p class="no-margin"></p>
<h3 id="h_7638bfc65c"><b>How To Refund a Completed Kiosk Order (After Payment)</b></h3><p class="no-margin"></p>
<p class="no-margin">1. On your POS register, tap the 3 dots icon on the right side (menu icon)</p><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Manual Refund'</p><p class="no-margin"></p>
<p class="no-margin">3. Enter the items that you want to refund.</p><p class="no-margin"></p>
<p class="no-margin">4. Verify the refund total matches what customer paid</p><p class="no-margin"></p>
<p class="no-margin">5. Complete the transaction</p><ul><li><p class="no-margin">Enter Manager PIN if prompted</p></li></ul><p class="no-margin"></p>
<p class="no-margin">6. Choose a refund method.</p><p class="no-margin"></p>
<p class="no-margin">7. Select a refund reason from the options.</p><p class="no-margin"></p>
<p class="no-margin">8. Tap 'Confirm'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2229003944/59b621cfb9d6a1cd85c64fae4edf/asynccode?expires=1779472800&amp;signature=fababdbf66ec0c15c40ccc952b93f88e7c19ec73765dd5178122db6eba22a0ec&amp;req=diIlH8l%2BnohbXfMW3nq%2BgZCCo%2Fs0S0v3xGO8KkkBZAno5sANZIGF3dRaLNm4%0Ai%2FPQ56zjc2jFiQ%2BIGSKkK0wjjaQ%3D%0A" width="500" height="281" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">Provide refund receipt to customer</p><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2229003935/73001b612889ca5ed8534f899ef0/asynccode?expires=1779472800&amp;signature=d5bcf457f851f65940f8923a2bbfe883512576792fc6b54719c3f23cb4de7bbe&amp;req=diIlH8l%2BnohcXPMW3nq%2BgTogL%2B8AS4F%2FjswYdvXuJeChVQXNMEXfWbSmWz0J%0AWuN36A0N8GyNerFl%2BKoBgMDm10g%3D%0A" width="400" height="993" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_0b85e07897"><b>Troubleshooting</b></h1><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td><p class="no-margin">QR Payment code not appearing on Kiosk</p></td><td><p class="no-margin">Verify internet connection. Check if DuitNow QR is enabled in BackOffice (Settings → Payment Options). Guide customer to Pay at Counter temporarily</p></td></tr><tr><td><p class="no-margin">Customer says payment was deducted but order didn't go through</p></td><td><p class="no-margin">Double check if customer made the payment. Once confirmed, perform a Manual Refund on the Kiosk.</p></td></tr><tr><td><p class="no-margin">Payment succeeds but kitchen doesn't receive order</p></td><td><p class="no-margin">Check kitchen printer connection and KDS connectivity. Verify Kiosk's assigned Main Register has kitchen printing enabled and check if the product has an assigned printer.</p></td></tr><tr><td><p class="no-margin">Cannot find order to refund on POS</p></td><td><p class="no-margin">Check Transactions &gt; Online tab (not Open Orders). Filter by "KIOSK" label. Search by order number or time. Verify date range matches when order was placed</p></td></tr><tr><td><p class="no-margin">Customer wants to cancel after paying</p></td><td><p class="no-margin">Explain that paid orders cannot be canceled, only refunded. Process a manual refund through POS following the refund procedure above</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_eef8a4d9fa"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>1. Can I cancel an order that's already being prepared in the kitchen?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, but this should be avoided when possible as it wastes food. If you must cancel, communicate with kitchen staff immediately to stop preparation. For paid orders, process a manual refund instead.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I see which specific Kiosk made a sale?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, in your Online Order Management reports in BackOffice reports. Go to Online Orders &gt; Online Order Management.</i></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2229020531/ff46350a1a6ce4a7d57e261f1644/asynccode?expires=1779472800&amp;signature=0bd4e8d488512af18eae52f0953f487e749ecefb4d67677586dcbaca804480df&amp;req=diIlH8l8nYRcWPMW3nq%2BgXOv6D%2BNS3S%2BIizWTcwfFUQ%2BKEJaR%2BLuMT36PXgi%0AumN0NKrRoVZ5%2BPIhyTNaLFH7k9E%3D%0A" width="2434" height="1198" style="height: auto;"></div></div><p class="no-margin"></p>
<hr><h2 id="h_39a3544583"><b>Need Help?</b></h2><p class="no-margin">Contact StoreHub Support via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or contact support for further assistance.</p>
```
