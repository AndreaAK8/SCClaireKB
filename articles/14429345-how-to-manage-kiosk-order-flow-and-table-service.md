# How To Manage Kiosk Order Flow and Table Service

## Article metadata

| Field | Value |
|---|---|
| Article ID | `14429345` |
| Public URL | https://care.storehub.com/en/articles/14429345-how-to-manage-kiosk-order-flow-and-table-service |
| State | **published** |
| Locale | en |
| Created in Intercom | 2026-04-02 03:55 UTC |
| Last updated in Intercom | 2026-04-02 07:47 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **31** |
| Share of all FIN citations | 0.10% |
| Resolution rate (FIN resolved on own) | **58.1%** |
| Routing rate (FIN routed to human) | 29.0% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 18 |
| Routed count | 9 |
| Abandoned count | 0 |
| Rated by customer | 5 convs |
| Average rating | 3.80 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 4 |
| Avg FIN messages per conv | 16.5 |
| Avg customer messages per conv | 11.6 |
| First cited | 2026-04-02 11:39 UTC |
| Last cited | 2026-05-19 04:41 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">F&amp;B merchants who want to offer table delivery or counter pickup for Kiosk orders using Kitchen Printers, the Kitchen Display System (KDS), or the Number Calling System (NCS).</p></div><p class="no-margin"></p>
<h1 id="h_03514a8a2e"><b>Overview</b></h1><p class="no-margin">When customers place orders on your Kiosk, those orders flow through your restaurant systems differently depending on whether they chose table delivery, counter pickup, or takeaway. Understanding these workflows ensures smooth operations and accurate order fulfillment.</p><p class="no-margin"></p>
<p class="no-margin">This article explains the complete order journey: how customers interact with the Kiosk, how orders appear in your kitchen systems (Kitchen Printers, KDS, NCS), and how staff manage these orders on the POS.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ca61e2c13a"><b>Important</b></h2><p class="no-margin">This article assumes you have already set up your Kitchen Printers, Kitchen Display System (KDS), or Number Calling System (NCS). If you haven't:</p><ul><li><p class="no-margin">Learn how to set up Kitchen Printers: <a href="https://care.storehub.com/en/articles/5726888-store-settings-how-to-set-kitchen-stations-in-backoffice-and-register" target="_blank" class="intercom-content-link">Kitchen Printer Setup Article</a></p><p class="no-margin"></p>
</li><li><p class="no-margin">Learn how to set up Kitchen Display System (KDS): <a href="https://care.storehub.com/en/collections/11388207-kitchen-display-system-kds" target="_blank" class="intercom-content-link">KDS Setup Article</a></p><p class="no-margin"></p>
</li><li><p class="no-margin">Learn how to set up Number Calling System (NCS): <a href="https://care.storehub.com/en/articles/9335210-how-to-set-up-and-use-your-number-calling-system-ncs" target="_blank" class="intercom-content-link">NCS Setup Article</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b2e609964f"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin"><b>Table tents</b> (numbered stands) ready at your Kiosk station if using Dine-In Table Service.</p><p class="no-margin"></p>
</li><li><p class="no-margin"><b>Kitchen printer</b> or <b>Kitchen Display System (KDS)</b> already activated, connected and on version 1.9 and above.</p><p class="no-margin"></p>
</li><li><p class="no-margin"><b>Number Calling System (NCS)</b> app installed on a TV with Mi TV Stick (only if using counter pickup) and on version 1.3 and above.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Your Kiosk is activated and configured (see Article: <a href="https://care.storehub.com/en/articles/14408478-how-to-set-up-kiosk-menu-branding-and-payments" target="_blank" class="intercom-content-link">How to Set Up Kiosk Menu, Branding, and Payments</a>).</p><p class="no-margin"></p>
</li><li><p class="no-margin">Your POS register is activated and operational.</p><p class="no-margin"></p>
</li><li><p class="no-margin">If using card payments: Ensure your GHL Terminal is activated.</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_927921b639"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<h2 id="h_171b17c029"><b>Understanding Kiosk Order Types and Workflows</b></h2><p class="no-margin"></p>
<h3 id="h_302c27a7b9"><b>The Customer Journey</b></h3><p class="no-margin">Steps 1-3 are the same for all order types:</p><p class="no-margin"></p>
<p class="no-margin">1. Customer taps 'Tap to begin your order' on the Kiosk welcome screen</p><p class="no-margin"></p>
<p class="no-margin">2. Customer selects their order type:</p><ul><li><p class="no-margin">Dine In (for eating at the restaurant)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Takeaway (for taking food to go)</p></li></ul><p class="no-margin">Customer browses menu, adds items to cart, and customizes their order.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228938707/0d7801e77ed23b66a531ca649f40/asynccode?expires=1779408000&amp;signature=4272421d1f47216525bb3066a68b2566514d32210b3ff52e5dda830c92fbd2c5&amp;req=diIlHsB9lYZfXvMW3nq%2BgdMWKpb6n%2BwqgBRvB%2FfPUx86RRCQVmZt6F6S0FJK%0AmZDxkxx7txbAeVxD92g%2FsVLe9ig%3D%0A" width="400" height="711" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">What happens next depends on the order type and payment method selected:</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_b20b415df0"><b>Dine in with Table Service</b></h3><p class="no-margin">This workflow is for customers who want their food delivered to their table.</p><ul><li><p class="no-margin">When customers choose Dine in and complete payment (via QR or Card), they will be prompted to enter a table number.</p><p class="no-margin"></p>
</li><li><p class="no-margin">The table number will appear on kitchen dockets or KDS screen.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Staff can deliver orders directly to the correct table</p><p class="no-margin"></p>
</li></ul><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes</i></b>:</p><ul><li><p class="no-margin">Table number entry is only shown for paid orders (QR Payment or Card Payment)</p></li></ul><ul><li><p class="no-margin">'Pay at Counter' orders do not prompt for table numbers (because the customer is already coming to the counter)</p></li></ul></div><p class="no-margin"></p>
<h4 id="h_320846a007"><b>Customer Journey</b></h4><p class="no-margin">1. Customer proceeds to payment and selects either:</p><ul><li><p class="no-margin">QR Payment (DuitNow QR)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Payment Terminal (Card payment)</p></li></ul><p class="no-margin"></p>
<p class="no-margin">2. After successful payment, customer is prompted to 'Enter Table Tent Number'.</p><p class="no-margin"></p>
<p class="no-margin">3. Customer enters their table number and taps on 'Continue'.</p><p class="no-margin"></p>
<p class="no-margin">Customers can select 'Pick at Counter' to skip the Table Service.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228938697/e72e49ca180346041ba514a1a127/asynccode?expires=1779408000&amp;signature=db3b65ea89ef740782311e0c9fefe489eb525882f864c0955d78c545d8c81a0d&amp;req=diIlHsB9lYdWXvMW3nq%2BgRAsRMFdXqMzSU%2BIWlczNtyonoayRgzV08u21pRu%0Ax6w4gq%2Bwmkhv7bO9E%2BjUEJp3aFo%3D%0A" width="400" height="706" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">Order confirmation appears with order number and table number.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228938691/a30a8cf549aca4e0acca50fb15cf/asynccode?expires=1779408000&amp;signature=51fe9a8b3f646f5b8609ea78d474a289503bbcd556f3070f6ee390e17f4dddbd&amp;req=diIlHsB9lYdWWPMW3nq%2BgegRE%2BczwRp7B3vxTb0Kq%2F4JH8QlA0JLNOkvWl%2B%2B%0AmaoAmZgvJDde1Y%2Bp48wXGsFYYyw%3D%0A" width="400" height="706" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">The customer will receive a copy of the receipt once payment is completed.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228938695/ec79b980d0256454096b12586987/asynccode?expires=1779408000&amp;signature=321f129ff54d9cd20c4d25786250ef2cad77e8a9dd37c596dc19bdc7b1fc8b2c&amp;req=diIlHsB9lYdWXPMW3nq%2BgWo%2B1jR6%2FbAT%2FCqj7q0xo0P4xoqKo2Q7SbTFrLUL%0A9w9a4ssD561uYHeAVYuyJ4ghRoE%3D%0A" width="400" height="869" style="height: auto;"></div><p class="no-margin"></p>
<h4 id="h_0316744dfe"><b>Kitchen Journey</b></h4><p class="no-margin">Order prints at Kitchen Station or appear on Kitchen Display System (KDS)</p><ul><li><p class="no-margin">Kitchen docket prints at the kitchen station</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228938732/459e0c7b9d52904dfd7c4a9d0856/asynccode?expires=1779408000&amp;signature=0263c2cb211c8e7981403c3a508cd128a2088b485688d43c6ccfc0e94f88c792&amp;req=diIlHsB9lYZcW%2FMW3nq%2BgVEHPD0f%2BGI8kMWxa%2BMw1ak9%2BNdCoeK6pwghUvlf%0AfAxqPI4kQe4oAd4BGqPFE5bnU24%3D%0A" width="400" height="269" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">Orders are displayed on the Kitchen Display System.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228938701/26512c90f2d2a2dda7da8246279d/asynccode?expires=1779408000&amp;signature=56cda42f9f8a8564745c3d555f0fca36a5d15728c0ce8a35de318e54878b02f6&amp;req=diIlHsB9lYZfWPMW3nq%2BgR8E5yJi6t2G3%2BRKNpaViIxRrb%2BcIf%2B2xhYGo1HL%0AZyT7rJZhmknpUYAWjjOxIixZhfY%3D%0A" width="500" height="281" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">1. Kitchen staff prepares the order</p><p class="no-margin"></p>
<p class="no-margin">2. When ready:</p><ul><li><p class="no-margin">On Kitchen Printer: Staff bring a docket to pass or mark manually.</p><p class="no-margin"></p>
</li><li><p class="no-margin">On KDS: Staff taps 'Bump' on the order to mark complete.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">3. Staff deliver the order to the table number shown.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> Table Service orders do not appear on the Number Calling System (NCS) screen, as these orders are delivered directly to tables by staff, not picked up at the counter.</i></p></div><p class="no-margin"></p>
<h3 id="h_d74e8480a1"><b>Dine in with Pay at Counter</b></h3><p class="no-margin">This workflow is for customers who want to pay immediately but pick it up at the counter.</p><ul><li><p class="no-margin">Customer selects Dine In as order type.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Choose pay at the Counter</p></li></ul><p class="no-margin"></p>
<h4 id="h_0740da740a"><b>Customer Journey:</b></h4><p class="no-margin">1. Customer proceeds to payment and selects Pay at Counter.</p><p class="no-margin"></p>
<p class="no-margin">2. Order confirmation appears with order number.</p><p class="no-margin"></p>
<p class="no-margin">3. Customer completes payment at counter.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228956882/e2141dcfd4255acd11c8c9a34512/asynccode?expires=1779408000&amp;signature=b0482d7cb639cbe7ad0beaab8c4682746fff0ed01ac6e5431257522694cc67ad&amp;req=diIlHsB7m4lXW%2FMW3nq%2BgdQ6r%2BWrW1ftNHhCGUgfagO3XsqQh%2BHkvJdSodVx%0AP%2B%2FYIVt6%2Ft3EF5lnkUwSULC8QQw%3D%0A" width="400" height="711" style="height: auto;"></div><p class="no-margin"></p>
<h4 id="h_4e10d02f13"><b>Cashier Journey:</b></h4><p class="no-margin"></p>
<p class="no-margin">1. Tap 'Orders' to direct to the Open Order page</p><p class="no-margin"></p>
<p class="no-margin">2. Select the Kiosk order to complete the transactions.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note</i></b><i>: Unpaid orders will not be sent to the kitchen.</i></p></div><p class="no-margin"></p>
<p class="no-margin">3. Select the preferred payment method to complete the order.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228956855/e278936d505c59c208df2e409771/asynccode?expires=1779408000&amp;signature=b9a6061c81237f94a6151a9d7af043c9cba0dd0c0f1fe696ffcd0f1dfd4468eb&amp;req=diIlHsB7m4laXPMW3nq%2BgXlBBaGBlS0SmKfN2Y4POTT1N5aFK39CFgX006O6%0A0cnv4LlOT5fXyuTjUJIKzyq8tR0%3D%0A" width="500" height="281" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h4 id="h_642c85e366"><b>Kitchen Journey:</b></h4><p class="no-margin">Order prints at Kitchen Station or appear on Kitchen Display System (KDS)</p><ul><li><p class="no-margin">Kitchen docket prints at the kitchen station</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228956848/e9b70b4c12e0b5b09e67b8709e87/asynccode?expires=1779408000&amp;signature=c85dc28cdd328d248e9b756fec014524cb79d2832d597c61961e736ff5898438&amp;req=diIlHsB7m4lbUfMW3nq%2BgWTuxVFw3Y2RsJZsH4iLWA6cpTkvFgZgXh4k9BNb%0AJOnOv8xXzPC%2Bf7wSvVTuutfr3iM%3D%0A" width="400" height="326" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">Orders are displayed on the Kitchen Display System.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228956851/59b1e77b5c26d4532bab670e92ba/asynccode?expires=1779408000&amp;signature=fc6c8e2e7d3be4d81b0b9a00cd55868440d910cb205575651d1da06d0514bb58&amp;req=diIlHsB7m4laWPMW3nq%2BgV64q4ltZTtWoAYrVyxIt92fLTLLNgaQlXqJ0jwP%0AUYAj%2B3pMqFTwCQIQgp53XmaP3R8%3D%0A" width="500" height="283" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">1. Kitchen staff prepares the order</p><p class="no-margin"></p>
<p class="no-margin">2. When ready:</p><ul><li><p class="no-margin">On Kitchen Printer: When ready, customer comes to counter to collect.</p><p class="no-margin"></p>
</li><li><p class="no-margin">On KDS: Staff taps 'Bump' on the order to mark complete.</p><p class="no-margin"></p>
</li><li><p class="no-margin">On NCS: Queue number will move from 'Preparing' to 'Ready'</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228956859/35fd40c2f703aa8b7597850a053c/asynccode?expires=1779408000&amp;signature=953020888f07203823a9f958ba68ce9222d8080f48d7d55c6399ec590d420ca3&amp;req=diIlHsB7m4laUPMW3nq%2BgUvJuS%2FpGe%2FvZzDMT23uH6my%2FCNRIE2Rmwph%2BsiX%0ASL70OpV5FvXuWDIvRchdSoTqu6o%3D%0A" width="500" height="281" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_57d33f5a29"><b>Takeaway</b></h3><p class="no-margin">This workflow is for customers who want to takeaway orders. Refer to <a href="https://care.storehub.com/en/articles/6364094-product-how-to-enable-takeaway-on-pos#h_4e29d9cc94" target="_blank" class="intercom-content-link">this</a> article to learn how to enable takeaway.</p><p class="no-margin"></p>
<h4 id="h_fbcbfb027e"><b>Customer Journey</b></h4><p class="no-margin">1. Customer taps 'Tap to begin your order' on the Kiosk welcome screen</p><p class="no-margin"></p>
<p class="no-margin">2. Customer selects Takeaway as their order type</p><p class="no-margin"></p>
<p class="no-margin">3. At checkout, a Takeaway Charge will be automatically displayed under the order summary<i> (if configured in your BackOffice)</i></p><p class="no-margin"></p>
<p class="no-margin">4. Customer proceeds to payment and selects either:</p><ul><li><p class="no-margin">QR Payment (DuitNow QR)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Payment Terminal (Card payment)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Pay at Counter</p></li></ul><p class="no-margin">5. Customer receives order confirmation.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228977414/db65ebe56595c4cf380a10e7b7f7/asynccode?expires=1779408000&amp;signature=b398d5f61372122f16e65de854b8be48175e07e8acf7b055614cc1d9925063c5&amp;req=diIlHsB5moVeXfMW3nq%2Bgdq0ucK1uQ3j%2BL6JJuXniiz99yx49dhKN1Bfxj7b%0All1d6YkkJfVp2beIlX5vHHjl%2Bvw%3D%0A" width="400" height="711" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h4 id="h_26bd13bfcc"><b>Cashier Journey:</b></h4><p class="no-margin">You'll be able to see the 'Takeaway' charges on the POS Register.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228977310/cdceacb959f7af5360fda879d61c/asynccode?expires=1779408000&amp;signature=a327827fc95a54cb972d5778205b6f9ddd40f7c3c63a271e2134a82246c31565&amp;req=diIlHsB5moJeWfMW3nq%2BgcYDGA9Xj7gThP3pR%2BH%2BMpZMcE4cq8m9mS0LCER8%0A0ecLLijhv5MUjRaqvQJj8G3haRA%3D%0A" width="500" height="315" style="height: auto;"></div><p class="no-margin"></p>
<h4 id="h_46a136426a"><b>Kitchen Journey:</b></h4><p class="no-margin">Order prints at Kitchen Station or appear on Kitchen Display System (KDS) and Number Calling System (NCS)</p><ul><li><p class="no-margin">Kitchen docket with 'Takeaway' prints at the kitchen station.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228977349/7cf4c7d5fc0755f0fc92a8bb9b56/asynccode?expires=1779408000&amp;signature=3a5fbeab1eede930842c9400b37b5586767d90d403eab88b4396c242d2638c49&amp;req=diIlHsB5moJbUPMW3nq%2BgWcHZdVcEW99JoxdX9Uqlo1a03yPE3rcBvxbsZ%2BI%0A8iEkzFjKAP41SUSuF4WQBO060%2FI%3D%0A" width="400" height="369" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">Takeaway orders are displayed on the Kitchen Display System.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228977322/486233b6adc707a21077b3b9b878/asynccode?expires=1779408000&amp;signature=bb09f33a62b99937c698f0656ec6ab433827c93e5ba21a1f1d1b68af950733ae&amp;req=diIlHsB5moJdW%2FMW3nq%2Bgfl7T8qdu809SF1lLIg8ZP0MphbsTU5DXX%2Fu2eA%2B%0AXc8VEn5Bt6y4hAljCJh1hLJzsgU%3D%0A" width="500" height="283" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">1. Kitchen staff prepares the order</p><p class="no-margin"></p>
<p class="no-margin">2. When ready:</p><ul><li><p class="no-margin">On Kitchen Printer: When ready, customer comes to counter to collect.</p><p class="no-margin"></p>
</li><li><p class="no-margin">On KDS: Staff taps 'Bump' on the order to mark complete.</p><p class="no-margin"></p>
</li><li><p class="no-margin">On NCS: Queue number will move from 'Preparing' to 'Ready'.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228980697/966242bdcd5e987a4dce0e4d39aa/asynccode?expires=1779408000&amp;signature=04612cf5226302963958a19ca0fd80e32c93e1cce2027412066e0d359783ef0e&amp;req=diIlHsB2nYdWXvMW3nq%2BgXlYTAKsiokfEnlI5bsxB16MjXvr8pwWdaDHgmZ%2B%0AttNaYKjYC%2B8%2BKtOxHKPMAQbWdPY%3D%0A" width="500" height="281" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note</i></b><i>: Takeaway vs Dine-In: The key difference is packaging and presentation. Takeaway orders are packaged in takeout containers, while Dine-In uses regular plates/bowls.</i></p></div><p class="no-margin"></p>
<h2 id="h_0e9756df8b"><b>How To View Kiosk Sales</b></h2><p class="no-margin">All Kiosk orders are automatically tagged with the 'Kiosk' transaction channel in your BackOffice, allowing you to track performance separately from POS register sales.</p><p class="no-margin"></p>
<p class="no-margin">To view Kiosk specific reports:</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Reports'</p><p class="no-margin"></p>
<p class="no-margin">2. You can access types of reports:</p><ul><li><p class="no-margin">Sales over Time</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sales by Product</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sales by Category</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sales by Variant</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sales by SKU</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sales by Transaction Channel</p><p class="no-margin"></p>
</li><li><p class="no-margin">Sales by Payment Method</p><p class="no-margin"></p>
</li><li><p class="no-margin">Promotions</p><p class="no-margin"></p>
</li><li><p class="no-margin">Tax Report</p></li></ul><p class="no-margin"></p>
<p class="no-margin">3. Click on filters and select 'Transaction Channel'; then select 'Kiosk'</p><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228982164/2f10731724ed01c88ef07230d5e3/asynccode?expires=1779408000&amp;signature=73acaac147bd270a6080f9ddf71268d6c3db2a7c7a143a5e4b1ab49002265686&amp;req=diIlHsB2n4BZXfMW3nq%2BgR2W8q7h4EeQBpOMw6T8RA1s5z7RDc9dqztTxVfK%0AM7MXVrqK92KCBU6DLnIpwkPc2UE%3D%0A" width="500" height="414" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_523a537eb2"><b>How To View Individual Kiosk Orders and Their Status</b></h2><p class="no-margin">In addition to viewing aggregated sales reports, you can also view individual Kiosk orders with detailed information about each transaction.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228982146/cf291a503966380be755788d1007/asynccode?expires=1779408000&amp;signature=8ff591f7beb0c0bd9beffcf761e525d6801369b6541e856f3c62b0f84a0f13ef&amp;req=diIlHsB2n4BbX%2FMW3nq%2Bge5SwNlFPUYoPRXGY38CMkI45e4Y4U63JkgbBC9b%0APDx%2BCy8MrTgrOTHoA7kkAGii3bg%3D%0A" width="500" height="348" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">To view individual Kiosk order details:</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Online Orders'; then click on 'Online Order Management'</p><p class="no-margin"></p>
<p class="no-margin">2. You will see a list of all online orders with the following information:</p><ul><li><p class="no-margin">Date: When the order was placed</p><p class="no-margin"></p>
</li><li><p class="no-margin">Order ID: Unique identifier for each order (includes store name and "Kiosk" label)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Type: Order type (Dine-In or Takeaway)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Customer: Customer information (if provided)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Status: Order status</p><p class="no-margin"></p>
</li><li><p class="no-margin">Total: Order amount</p><p class="no-margin"></p>
</li><li><p class="no-margin">Payout Status: Payment settlement status (Pending, Paid)</p><p class="no-margin"></p>
</li><li><p class="no-margin">Use the Channel filter dropdown to select 'Kiosk' to show only Kiosk orders</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228982143/eb0c255dc36df011488d78a959c0/asynccode?expires=1779408000&amp;signature=5b4487dbb60e9d7b5a206978999a2d01d6d2db1c5b858e4d7beaa42deaf1c6af&amp;req=diIlHsB2n4BbWvMW3nq%2BgQp52I1ffUVYe1iHBIspvryB3xrHVp%2BobkvmEuFs%0Ak%2B7DPztjHifJetz6UDd%2BFWR7%2BrA%3D%0A" width="500" height="288" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">3. You can also filter by:</p><ul><li><p class="no-margin">Payout Status: Filter by Pending or Completed</p><p class="no-margin"></p>
</li><li><p class="no-margin">Fulfillment Date: View orders from specific date ranges</p><p class="no-margin"></p>
</li><li><p class="no-margin">Search by Order ID: Search for specific orders using the search bar</p></li></ul><p class="no-margin"></p>
<p class="no-margin">4. Click on any Order ID to view complete order details.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_206fb250bf"><b>Troubleshooting</b></h1><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td><p class="no-margin">Kitchen docket is not printing</p></td><td><p class="no-margin">There are several possibilities to this:<br>1. Product is not assigned to its designated kitchen station.</p><p class="no-margin"><br>2. Kitchen printer is not connected to the POS register due to not being in the same network.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228991129/3d987d7034b1ca7f08620ab53dc0/asynccode?expires=1779408000&amp;signature=ba2f855e9dbb45c278c6dc9d024f9eefbb1605be0037e51f8ad2a810136adb75&amp;req=diIlHsB3nIBdUPMW3nq%2BgQBdlBmrgVaJbCzMP5H8IY2cRiSpLCrwuTRGPz6b%0AKuzlJoWRWtqpOQroUUl8pUqL%2BQg%3D%0A" width="800" height="492" style="height: auto;"></div><p class="no-margin"></p>
</td></tr><tr><td><p class="no-margin">Orders not appearing on KDS</p></td><td><p class="no-margin">Verify KDS is connected to the same StoreHub account and properly configured. Check that the Main Register assignment is correct. </p></td></tr><tr><td><p class="no-margin">Kiosk orders not appearing in Open Orders</p></td><td><p class="no-margin">Verify the order payment status. Paid orders (QR/Card) go directly to Transactions, not Open Orders. Check Transactions &gt; Online tab</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_05252a852e"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>1. Where can I check the Kiosk orders on my POS Register?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Tap on the top left of your POS register &gt; Tap 'Transactions' &gt; Tap on 'Online' Tab; you'll see all your Kiosk orders listed.</i></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2228994396/2c581a5f59f8c116df2f33981585/asynccode?expires=1779408000&amp;signature=9c523e0c280b49802b1b0b991c5dfade2e53551691e1cc7b195cb888266a07c3&amp;req=diIlHsB3mYJWX%2FMW3nq%2BgUbyJhPXI7QtzMp9ykW%2FTQtKy40hZpKRLMOxshTb%0AhkKKUhpqPOhxSe4LXCkVHXmEOu4%3D%0A" width="1298" height="818" style="height: auto;"></div></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Do Table Tent numbers show on the Number Calling System (NCS)?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. The NCS only shows Queue Numbers for "Pay at Counter" orders. Table Service orders are delivered by staff, so they don't appear on the NCS screen.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Can I apply discounts or promotions to Kiosk orders?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>For "Pay at Counter" orders: Yes, apply discounts normally on POS before checkout. For already-paid orders (QR/Card): No, discounts cannot be applied retroactively. You must process a refund and have the customer reorder if needed.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can I add my customers as Members through Kiosk?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No, however, you can direct your customers to place order on POS register directly where you can add your customer as a Member.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_70a26c8e28"><b>Need Help?</b></h2><p class="no-margin">Contact StoreHub Support via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"><b>Was this article helpful?</b>  </p><p class="no-margin">Let us know below or contact support for further assistance.</p>
```
