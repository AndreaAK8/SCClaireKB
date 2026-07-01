# [MY] Backend: Auto Up-Bid for No Rider Cases (Released: 10/03/2021)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727182` |
| Public URL | https://care.storehub.com/en/articles/5727182-my-backend-auto-up-bid-for-no-rider-cases-released-10-03-2021 |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:30 UTC |
| Last updated in Intercom | 2026-03-13 03:54 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Article Date </b></p></td><td><p class="no-margin">15th Mar 2021</p></td></tr><tr><td><p class="no-margin"><b>Update Type </b></p></td><td><p class="no-margin">Feature Enhancement</p></td></tr><tr><td><p class="no-margin"><b>Feature</b></p></td><td><p class="no-margin">Logistics Dashboard - Auto Up-Bid</p></td></tr><tr><td><p class="no-margin"><b>Platform</b></p></td><td><p class="no-margin">Backend</p></td></tr><tr><td><p class="no-margin"><b>Environment </b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>Product Manager</b></p></td><td><p class="no-margin">Edward</p></td></tr><tr><td><p class="no-margin"><b>Country</b></p></td><td><p class="no-margin">MY</p></td></tr><tr><td><p class="no-margin"><b>User</b></p></td><td><p class="no-margin">Internal (Logistics)</p></td></tr><tr><td><p class="no-margin"><b>(Confirmed) Release Date</b></p></td><td><p class="no-margin">10th Mar 2021</p></td></tr><tr><td><p class="no-margin"><b>Status</b></p></td><td><p class="no-margin">Ready for Release</p></td></tr><tr><td><p class="no-margin"><b>Public Article URL</b></p></td><td><p class="no-margin">-</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_7c4c2ba66b"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_be716bfa5e" target="_blank" class="intercom-content-link">What is It About?</a></p></li><li><p class="no-margin"><a href="#h_8196432c48" target="_blank" class="intercom-content-link">What is the Purpose?</a></p></li><li><p class="no-margin"><a href="#h_4aa47bbb09" target="_blank" class="intercom-content-link">What is the Existing Practice?</a></p></li><li><p class="no-margin"><a href="#h_0fcfa41a0e" target="_blank" class="intercom-content-link">What is the New Practice?</a></p></li><li><p class="no-margin"><a href="#h_caaf23c475" target="_blank" class="intercom-content-link">What is the Benefit?</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_be716bfa5e"><b>What is It About? </b></h1><p class="no-margin"></p>
<p class="no-margin">Auto up-bid feature for <b>no-rider</b> Beep Delivery cases at specific times, which applies for <b>Goget</b> only.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_8196432c48"><b>What is the Purpose?</b><br></h1><p class="no-margin">To improve and automate up-bid process for no-rider Beep Delivery cases.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_4aa47bbb09"><b>What is the Existing Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">When there is no willing rider to accept a delivery job, it could be due to no rider in the area of delivery location (e.g. outskirt) and etc.</p><p class="no-margin"></p>
<p class="no-margin">For such no rider cases, we want to workaround the situation instead of cancelling the orders. In order to solve this problem, we increase the price (delivery fee) of the unclaimed delivery jobs and put them up for Goget riders to accept.</p><p class="no-margin"></p>
<p class="no-margin">This workaround could be manually done roughly 20 minutes after an order is created, without a fixed price (delivery fee).</p><p class="no-margin"></p>
<p class="no-margin">Below shows a <b>hypothetical scenario</b> of how a rider is assigned to a Beep Delivery order.</p><p class="no-margin"></p>
<p class="intercom-align-center no-margin">Order Created <br>∨<br> [Auto] Beep Fleet attempts to assign rider (bike)<br>∨<br>[Auto] 3PL attempts to assign rider (bike)<br>∨<br>[Manual; Optional] Logistics up-bids for Goget rider (bike)<br>∨<br>[Manual; Optional] Logistics assigns 3PL driver (car)<br>∨<br>[Auto] System cancels order 30 minutes after order is created<br>​</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_0fcfa41a0e"><b>What is the New Practice? </b></h1><p class="no-margin"></p>
<p class="no-margin">There were some loopholes in the existing up-bid process:</p><ul><li><p class="no-margin">The Logistics team can increase the price for delivery jobs to as high as they think it is suitable</p></li><li><p class="no-margin">It takes time to manually up-bid</p></li></ul><p class="no-margin">Hence, this process is currently improved and automated.</p><p class="no-margin"></p>
<p class="no-margin">A new bid will start automatically when:</p><ul><li><p class="no-margin"><b>On-demand orders</b>: No rider found 12 minutes after order is created</p></li><li><p class="no-margin"><b>Pre-ordered orders</b>: No rider found 33 minutes before selected delivery slot</p></li></ul><p class="no-margin">Formula for auto up-bid:</p><p class="no-margin"><br><b>A: (Order Value</b> x <b>Transaction Fee Percentage</b> x <b>0.4)</b> + <b>Default Delivery Fee</b> <b>Based on Distance</b></p><p class="no-margin"></p>
<p class="no-margin">or<i>*</i></p><p class="no-margin"></p>
<p class="no-margin"><b>B: Default Delivery Fee Based on Distance</b> x <b>2</b></p><p class="no-margin"></p>
<p class="no-margin"><i>*Whichever <b>lower</b></i></p><p class="no-margin"></p>
<p class="no-margin"><b><i>Note</i></b><i>: Default delivery fee = the amount a merchant pays to StoreHub; </i><b><i>StoreHub bears</i></b><i> the additional amount for up-bid.</i></p><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"><i>Order Value = RM200</i></p><p class="no-margin"><i>Transaction Fee Percentage = 10%</i></p><p class="no-margin"><i>Default Delivery Fee (1km Job by Bike) = RM5.50</i></p><p class="no-margin"><i>------------------------------------------------------------------------------------------------------------</i></p><p class="no-margin"><i>Formula A: (RM200 x 0.1 x 0.4= RM8) + RM5.50 = RM13.50 </i></p><p class="no-margin"><i>Formula B: RM5.50 x 2 = RM11</i></p><p class="no-margin"><i>------------------------------------------------------------------------------------------------------------</i></p><p class="no-margin"><b><i>Maximum Bid</i></b><i> = Formula B: <b>RM11</b></i></p></td></tr></tbody></table></div><p class="no-margin">Below shows a <b>hypothetical scenario</b> of how a rider is assigned to a Beep Delivery order.</p><p class="no-margin"></p>
<p class="intercom-align-center no-margin">Order Created<br>∨<br>[Auto] Beep Fleet attempts to assign rider (bike)<br>∨<br>[Auto] 3PL attempts to assign rider (bike)<br>∨<br>[Auto] Backend API up-bids for Goget rider (bike)<br>∨<br>[Auto] 3PL attempts to assign driver (car)<br>∨<br>[Auto] System cancels order 30 minutes after order is created</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_caaf23c475"><b>What is the Benefit?</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>Automated Up-bidding Feature</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Advantage<br></b>Logistics team does not need to do manual bidding to acquire Goget riders for unclaimed delivery jobs.</p><p class="no-margin"></p>
<p class="no-margin"><b>Benefit</b><br>Increases Logistics team's work efficiency and consumer's purchasing experience by attempting to reduce time in finding riders and shorten the overall delivery time.</p>
```
