# [PH] How to Understand Multi-Channel Payouts

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726784` |
| Public URL | https://care.storehub.com/en/articles/5726784-ph-how-to-understand-multi-channel-payouts |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:25 UTC |
| Last updated in Intercom | 2026-04-23 08:43 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **94** |
| Share of all FIN citations | 0.29% |
| Resolution rate (FIN resolved on own) | **68.1%** |
| Routing rate (FIN routed to human) | 13.8% |
| Abandon rate (customer abandoned) | 1.1% |
| Resolved count | 64 |
| Routed count | 13 |
| Abandoned count | 1 |
| Rated by customer | 8 convs |
| Average rating | 4.13 / 5 |
| Bad ratings (1-2) | 2 |
| Good ratings (4-5) | 6 |
| Avg FIN messages per conv | 13.2 |
| Avg customer messages per conv | 8.1 |
| First cited | 2025-11-20 07:04 UTC |
| Last cited | 2026-05-19 14:21 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"><br>StoreHub merchants operating in the Philippines who accept online payments through multiple channels (GCash, credit card, and others). This guide explains why you receive more than one Payout ID per cycle and how to reconcile them.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_7a9804b01e"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2310526192/9fa18fc6df327ed0aadffab6402f/image.png?expires=1779472800&amp;signature=082745a4275f26df9abffcb58f1e396e37aab60292386cabf608b123d7f6eb06&amp;req=diMmFsx8m4BWW%2FMW3nq%2BgfvPuIobtfzkxBDEokxbzbBP8l52yrdoYN3IWGLw%0AKwuNC6CgseoedJKGeHX3ai%2BlrJQ%3D%0A" alt="Overview image for multi-channel payouts in the Philippines, showing GCash and credit card settling separately." width="640"></div><p class="no-margin"></p>
<p class="no-margin">Unlike Malaysia, Thailand, and Singapore, where all online payments settle through a single gateway into one payout, the Philippines uses different payment providers for each channel.</p><p class="no-margin"></p>
<p class="no-margin">GCash is settled through one provider, credit and debit cards through another. That means you will see a separate Payout ID for each channel, each with its own payout date and arrival window.</p><p class="no-margin"></p>
<p class="no-margin">This guide explains what each Payout ID represents, why they arrive on different days, and how to combine them to see your full weekly earnings.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_821bc74211"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">You are a StoreHub merchant registered in the Philippines.</p></li></ul><ul><li><p class="no-margin">You have at least one bank account set up. See <a href="https://care.storehub.com/en/articles/5727060-payouts-how-do-i-get-my-payout" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><ul><li><p class="no-margin">You know how to open the Payout Summary in BackOffice. See <a href="https://care.storehub.com/en/articles/5726711-payouts-how-to-access-your-payout-summary" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_3e8a10f8c2"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_eb9fef4062"><b>Understand the Payment Channels in the Philippines</b></h2><p class="no-margin"></p>
<p class="no-margin">Each online payment method your customers use is settled by a specific provider. StoreHub creates a separate payout for each provider, in each cycle.</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 134px;"><p class="no-margin"><b>Channel</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>What it covers</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Typical Payout ID prefix</b></p></td></tr><tr><td style="width: 134px;"><p class="no-margin">GCash</p></td><td><p class="no-margin">Orders paid via GCash e-wallet on Beep or Online Store.</p></td><td><p class="no-margin">'GCash' or tagged on the Payout Summary channel field</p></td></tr><tr><td style="width: 134px;"><p class="no-margin">Credit / Debit Card</p></td><td><p class="no-margin">Orders paid with Visa, Mastercard, or JCB on Beep or Online Store.</p></td><td><p class="no-margin">'Card' or 'Credit Card' channel tag</p></td></tr><tr><td style="width: 134px;"><p class="no-margin">Offline / Bank Transfer</p></td><td><p class="no-margin">Customers who paid you directly at pickup or via bank transfer. Not settled by StoreHub - reflected as 'Offline Payment Collected' on the Payout Summary.</p></td><td><p class="no-margin">No separate payout (you collect directly)</p></td></tr></tbody></table></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>If a channel had no transactions in a given week, no Payout ID is generated for that channel. This is normal and not a missing payout.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_eb2453c88b"><b>How Many Payout IDs to Expect Each Cycle</b></h2><p class="no-margin"></p>
<p class="no-margin">For PH merchants, the standard cycle is Sunday to Saturday, with payouts processed the following Wednesday.</p><p class="no-margin"></p>
<ul><li><p class="no-margin">If your customers paid via GCash only, expect one Payout ID for that cycle.</p></li></ul><ul><li><p class="no-margin">If your customers paid via GCash and credit card, expect two separate Payout IDs - one per channel.</p></li></ul><ul><li><p class="no-margin">Each Payout ID will have its own arrival date, typically 2 to 3 working days after the payout day.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>GCash and credit card payouts may arrive on different days because they are processed by different bank partners. This is not a delay, it is how the providers operate.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_07737631c6"><b>Identify the Channel on Each Payout Summary</b></h2><p class="no-margin"></p>
<p class="no-margin">To confirm which channel a Payout ID represents:</p><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to <a href="https://redirect.storehubhq.com/onlineStore/orders?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">'Online Orders'</a> and open <a href="https://redirect.storehubhq.com/payouts?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">'Payouts'</a>.</p><p class="no-margin"></p>
<p class="no-margin">2. Click the Payout ID you want to check.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2310526184/133e4762b26a15e84a4e87c20e6a/CleanShot%2B2026-04-21%2Bat%2B17_05_13-402x.png?expires=1779472800&amp;signature=8215e80b624ec4a5424cc4fb4acd20256493d7620eb1908c4fb2b522856b5c30&amp;req=diMmFsx8m4BXXfMW3nq%2BgYWyiPFxQDxDgQvknj6PQnxG98qiAVQAT5qcOmnK%0A1KBKkGyIJE5yq56ViE8yK4F2F%2FM%3D%0A" alt="Payouts list in BackOffice with a specific Payout ID selected to review."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Look for the 'Channel' or 'Payment Method' field on the Payout Summary header. It will be tagged as GCash, Card, or similar.</p><p class="no-margin"></p>
<p class="no-margin">4. Scroll to the 'Completed Transactions' tab. Every transaction in this payout will share the same payment channel.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2310526185/cd62b82a67f7d76e55323dbb490f/CleanShot%2B2026-04-22%2Bat%2B11_15_10-402x.png?expires=1779472800&amp;signature=53788c2630b9cc60801fa65cc20a48776c645c03ef1734bc00ceda8c1a39695c&amp;req=diMmFsx8m4BXXPMW3nq%2BgcMt%2FHnCw%2FuS5tGIdmfm424X7%2BbtzoA09L0YO1dz%0A7BUEs0wTyZar8jA5gUXWEOHQ%2BfA%3D%0A" alt="Payout Summary header with the Channel or Payment Method field tagged as GCash or Card."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_46d008fdcb"><b>Reconcile Your Total Weekly Earnings</b></h2><p class="no-margin"></p>
<p class="no-margin">To see your full weekly earnings across all channels, you need to combine each Payout ID manually:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Open each Payout ID for the same cycle (e.g. Sunday to Saturday).</p></li></ul><ul><li><p class="no-margin">Export each one to CSV using 'Export Payout Details'.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2310526189/a0555b4212427b5db8dfb7f0c9a4/CleanShot%2B2026-04-22%2Bat%2B11_02_43-402x.png?expires=1779472800&amp;signature=ffbdbde6279be40d404345eedef2ca487ede0d5d400a1ef1a10094cb34565b0e&amp;req=diMmFsx8m4BXUPMW3nq%2BgXiGzkbruvY0yHO9AKShGcnOd3JOQQ1C5Va%2FvA7V%0A9s%2FKN8KfU%2FGJ8FaxdeuNNohUPM4%3D%0A" alt="Export Payout Details button at the top-right of the Completed Transactions table in BackOffice."></div><p class="no-margin"></p>
<ul><li><p class="no-margin">Combine the CSVs in Excel or Google Sheets to get your full weekly total.</p></li></ul><ul><li><p class="no-margin">Add 'Offline Payment Collected' to account for customers who paid you directly (e.g. cash at pickup).</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Each channel has its own fee structure. GCash fees and credit-card gateway fees are different, so the 'Payment Gateway Fees' line will differ between Payout IDs. This is expected.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_fa921468cd"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 231px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>What to do</b></p></td></tr><tr><td style="width: 231px;"><p class="no-margin">I only see one Payout ID but expected two (GCash and card).</p></td><td><p class="no-margin">Check whether the other channel had any transactions this cycle. If there were no GCash transactions, no GCash Payout ID is generated. Confirm on <a href="https://redirect.storehubhq.com/onlineStore/orders?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">'Online Orders'</a> by filtering by payment method.</p></td></tr><tr><td style="width: 231px;"><p class="no-margin">My GCash payout arrived but my card payout did not.</p></td><td><p class="no-margin">Credit card payouts can arrive 1 to 2 working days later than GCash because they go through a different bank partner. Wait through the expected arrival window, then follow the steps <a href="https://care.storehub.com/en/articles/5726784-payouts-how-to-view-qr-order-pay-payouts" target="_blank" class="intercom-content-link">here</a>.</p></td></tr><tr><td style="width: 231px;"><p class="no-margin">My bank statement shows two deposits instead of one.</p></td><td><p class="no-margin">This is normal. Each channel is a separate bank transfer. Match each deposit to the corresponding Payout ID using the amount.</p></td></tr><tr><td style="width: 231px;"><p class="no-margin">The fee rate on my GCash Payout Summary is different from my card Payout Summary.</p></td><td><p class="no-margin">Each channel has its own gateway fee negotiated by StoreHub with the provider. Expect different fee percentages between GCash and card payouts. The contract rates apply to each channel individually.</p></td></tr><tr><td style="width: 231px;"><p class="no-margin">I want all payouts consolidated into one transfer.</p></td><td><p class="no-margin">This is not possible in the Philippines because each channel is settled by a separate provider. Consolidating would require StoreHub to hold funds, which we do not do. You will need to combine channel totals in your own accounting system.</p></td></tr><tr><td style="width: 231px;"><p class="no-margin">One of my Payout IDs has a much smaller amount than expected.</p></td><td><p class="no-margin">This usually means most customers used the other channel that week. Confirm the 'Channel' tag on that Payout ID and compare transaction counts. If the mix looks wrong, open Online Orders and filter by payment method to verify what actually came through each channel.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_64fac6c7c3"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Why does the Philippines have split payouts but Malaysia does not?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>In Malaysia, all online payment methods (FPX, cards, e-wallets) settle through a single gateway, so StoreHub sends one consolidated payout. In the Philippines, GCash and credit cards use different settlement partners, and each partner pays out independently.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I have all my channel payouts go to different bank accounts?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>By default, all channels pay out to the same bank account you set up in BackOffice. If you need a different setup, please contact us via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> - custom routing is handled case by case.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Do the country-specific fees apply to each channel separately?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. StoreHub's transaction fee and the payment gateway fee are both calculated per channel. This means you will see different fee totals on your GCash Payout Summary versus your card Payout Summary, even in the same week.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Does the multi-channel split also apply to in-store POS payments?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. This guide covers online payouts (Beep and Online Store). In-store POS payments follow a different settlement flow depending on the terminal you use.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. How do I know which channel a specific customer used?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Go to 'Online Orders', click the order, and check the 'Payment Method' field. The order will be included in the Payout ID for that channel in the next cycle.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. Will the multi-channel split change in the future?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The current structure reflects how PH payment providers operate. StoreHub regularly reviews provider arrangements, and if consolidation becomes possible, we will announce it and update this article.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. Can I get a single email that covers all channels?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Today each channel's payout triggers its own email. For a combined view, export each Payout ID's CSV from BackOffice and merge them in your spreadsheet. You can also share the CSVs directly with your accountant.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>. Please have your Payout ID(s) ready.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b></p><p class="no-margin"><i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
