# [PH] How to Use Beep Cashback with BIR Special Discounts

## Article metadata

| Field | Value |
|---|---|
| Article ID | `7002672` |
| Public URL | https://care.storehub.com/en/articles/7002672-ph-how-to-use-beep-cashback-with-bir-special-discounts |
| State | **published** |
| Locale | en |
| Created in Intercom | 2023-02-20 05:22 UTC |
| Last updated in Intercom | 2026-03-11 05:49 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **82** |
| Share of all FIN citations | 0.26% |
| Resolution rate (FIN resolved on own) | **59.8%** |
| Routing rate (FIN routed to human) | 23.2% |
| Abandon rate (customer abandoned) | 1.2% |
| Resolved count | 49 |
| Routed count | 19 |
| Abandoned count | 1 |
| Rated by customer | 8 convs |
| Average rating | 4.38 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 6 |
| Avg FIN messages per conv | 14.0 |
| Avg customer messages per conv | 9.3 |
| First cited | 2025-11-20 02:47 UTC |
| Last cited | 2026-05-20 01:41 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants in the Philippines with BIR (Bureau of Internal Revenue) enabled accounts who use Beep Cashback alongside special discounts for senior citizens, persons with disabilities (PWDs), national athletes/coaches, and Medal of Valor holders.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_d943616240"><b>Overview</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2147129985/7e3c7a963f909cf9db7b4172fe4a/image.png?expires=1779408000&amp;signature=7e810ae34c0ecf88c04481a966f73ca58f0484fede3fd51e973defb9c631f12a&amp;req=diEjEch8lIhXXPMW3nq%2BgRHHnXlSdh3tNhmJvqbcD91OTCaSGxJPlYGvQeoz%0A5tM%2F5I9Y3p7qqzm3m68HvGyTZjs%3D%0A" width="1206" height="748" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">In the Philippines, BIR rules do not allow double discounts when special discounts are applied. This means your customers must choose between a special discount (e.g. senior citizen or PWD discount), cashback, or a merchant promotion. They cannot combine them. </p><p class="no-margin"></p>
<p class="no-margin">This article explains how cashback is calculated when special discounts are applied, and how to handle transactions where both cashback and special discounts are involved.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_d4f32a3096"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Beep Cashback must be enabled in your BackOffice. See this <a href="https://care.storehub.com/en/articles/11091849-how-to-set-up-membership-tiers-and-rewards" target="_blank" class="intercom-content-link">article</a> for setup instructions.</p></li></ul><ul><li><p class="no-margin">BIR must be enabled on your account. See this <a href="https://intercom.help/storehub/en/articles/13398596-how-to-set-up-bir-tax-codes-and-product-eligibility" target="_blank" class="intercom-content-link">article</a> for more details.</p></li></ul><ul><li><p class="no-margin">Supported POS versions:</p><ul><li><p class="no-margin">iPad Register (Old iOS): version 2.46 or above</p></li><li><p class="no-margin">iPad Register (New iOS): version 1.5 or above</p></li><li><p class="no-margin">Android Register: version 1.30 or above</p></li></ul></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_dbb5688e7c"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_d8c80f4800"><b>Understand the No Double Discount Rule</b></h2><p class="no-margin"></p>
<p class="no-margin">BIR mandates that when a special discount is applied, no other discount can be combined with it. Your customer must choose one of the following (whichever has the higher value):</p><ul><li><p class="no-margin">A special discount (senior citizen, PWD, national athlete/coach, or Medal of Valor holder)</p></li></ul><ul><li><p class="no-margin">Beep Cashback</p></li></ul><ul><li><p class="no-margin">A merchant promotion</p></li></ul><p class="no-margin"></p>
<p class="no-margin">If the customer chooses a special discount, cashback cannot be applied on the same transaction. If the customer chooses cashback or a merchant promotion instead, do not add the special discount. Treat it as a normal transaction.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_b0a8b49998"><b>How Cashback Is Calculated with Special Discounts</b></h2><p class="no-margin"></p>
<p class="no-margin">When a special discount is applied, cashback is calculated based on the final payment amount (tax inclusive) after the discount has been deducted.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_a919a4c4ad"><b>Calculation Example</b></h3><p class="no-margin"></p>
<p class="no-margin">A transaction where 1 adult and 1 senior citizen (2 customers total) each purchase a hamburger priced at PHP 100 (tax inclusive):</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Step 1: Determine the tax-exclusive price.</b></p><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff;"><p class="no-margin"><b>Customer</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Tax-Inclusive Price</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Tax-Exclusive Price</b></p></td></tr><tr><td><p class="no-margin">Adult</p></td><td><p class="no-margin">PHP 100</p></td><td><p class="no-margin">PHP 89.29</p></td></tr><tr><td><p class="no-margin">Senior Citizen</p></td><td><p class="no-margin">PHP 100</p></td><td><p class="no-margin">PHP 89.29</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin"><b>Step 2: Calculate the senior citizen discount.</b></p><p class="no-margin"></p>
<p class="no-margin">The 20% senior citizen discount is applied to the tax-exclusive price, divided proportionally by the number of eligible customers:</p><ul><li><p class="no-margin">Senior Citizen Discount = Tax-exclusive price x 20% x (number of SC/PWD customers / total customers)</p></li></ul><ul><li><p class="no-margin">= PHP 89.29 x 20% x (1 / 2)</p></li></ul><ul><li><p class="no-margin">= PHP 8.93</p></li></ul><p class="no-margin"></p>
<p class="no-margin"><b>Step 3: Calculate the final amount.</b></p><ul><li><p class="no-margin">Final Amount = Tax-exclusive total - Senior Citizen Discount</p></li></ul><ul><li><p class="no-margin">= PHP 89.29 - PHP 8.93</p></li></ul><ul><li><p class="no-margin">= PHP 80.36</p></li></ul><p class="no-margin"></p>
<p class="no-margin"><b>Step 4: Calculate the cashback earned.</b></p><p class="no-margin"></p>
<p class="no-margin">If your cashback rate is 5%:</p><ul><li><p class="no-margin">Cashback Earned = Final Amount x 5%</p></li></ul><ul><li><p class="no-margin">= PHP 80.36 x 5%</p></li></ul><ul><li><p class="no-margin">= PHP 4.02</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff;"><p class="no-margin"><b>Line Item</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Amount</b></p></td></tr><tr><td><p class="no-margin">Subtotal (tax inclusive)</p></td><td><p class="no-margin">PHP 100.00</p></td></tr><tr><td><p class="no-margin">Tax-exclusive total</p></td><td><p class="no-margin">PHP 89.29</p></td></tr><tr><td><p class="no-margin">Senior Citizen Discount (20%)</p></td><td><p class="no-margin">- PHP 8.93</p></td></tr><tr><td><p class="no-margin">Final amount</p></td><td><p class="no-margin">PHP 80.36</p></td></tr><tr><td><p class="no-margin">Cashback earned (5%)</p></td><td><p class="no-margin">PHP 4.02</p></td></tr></tbody></table></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>The cashback is always calculated on the final payment amount after the special discount has been applied, not on the original price.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_81528d6a0f"><b>Process a Transaction with a Special Discount</b></h2><p class="no-margin"></p>
<p class="no-margin">1. On your POS Register, add the items to the order as usual.</p><p class="no-margin"></p>
<p class="no-margin">2. Add the special discount for the eligible customer (e.g. senior citizen or PWD discount).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2147083007/03be263be76b57ffba5faa09d826/asynccode?expires=1779408000&amp;signature=68def014440bf733478ec7d2c75772ae07ad7a3c91722131800b13a27671315b&amp;req=diEjEcl2noFfXvMW3nq%2BgZmd2e%2FheHNBzbMBgq65K0PoJoPp%2FnTRLvuZVyga%0Ai0L%2B3rklPvkuHbifXEznvE%2FBEBA%3D%0A" alt="POS Register showing a senior citizen special discount being applied to the order." width="658" height="498" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If the customer opts for cashback or a merchant promotion instead of the special discount, do not add the special discount. Process the transaction normally. The cashback will be calculated on the full transaction amount.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">3. Complete the payment. The cashback earned will be calculated on the final amount after the special discount.</p><p class="no-margin"></p>
<p class="no-margin">4. The customer receives their receipt with a QR code to claim their cashback.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_7850478436"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 241px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Customer wants to use both cashback and a special discount on the same transaction</p></td><td><p class="no-margin">This is not allowed under BIR rules. The customer must choose one: the special discount, cashback, or a merchant promotion, whichever has the higher value.</p></td></tr><tr><td style="width: 241px;"><p class="no-margin">Cashback amount seems lower than expected after a special discount</p></td><td><p class="no-margin">Cashback is calculated on the final payment amount after the special discount has been deducted, not on the original price. This is correct behaviour under BIR rules.</p></td></tr><tr><td style="width: 241px;"><p class="no-margin">POS does not show the option to apply for a special discount</p></td><td><p class="no-margin">Make sure your POS app is updated to the minimum supported version (iOS Old: 2.46+, iOS New: 1.5+, Android: 1.30+) and that BIR is enabled on your account.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_92896edb4c"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Can a customer use both cashback and a senior citizen discount at the same time?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. BIR mandates no double discounts when special discounts are applied. The customer must choose one: the special discount, cashback, or a merchant promotion, whichever gives them the higher value.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. How is cashback calculated when a special discount is applied?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Cashback is calculated on the final payment amount (tax inclusive) after the special discount has been deducted. See the calculation example above for a detailed breakdown.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. What if the customer does not want the special discount and prefers cashback instead?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Simply do not add the special discount. Process the transaction as a normal transaction, and the cashback will be calculated on the full amount.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Which types of special discounts does this apply to?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>This applies to BIR-mandated special discounts for senior citizens, persons with disabilities (PWDs), national athletes/coaches, and Medal of Valor holders.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. What POS version do I need for this feature?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><ul><li><p class="no-margin"><i>iPad Register (Old iOS): version 2.46 or above. </i></p></li></ul><ul><li><p class="no-margin"><i>iPad Register (New iOS): version 1.5 or above. </i></p></li></ul><ul><li><p class="no-margin"><i>Android Register: version 1.30 or above.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via live chat in your StoreHub app or email support@storehub.com.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b></p><p class="no-margin"><i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
