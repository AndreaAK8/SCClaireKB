# [ALL] POS: Disable Auto-proration Upon Activating/Deactivating the Register (Released: 29/09/2021)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727115` |
| Public URL | https://care.storehub.com/en/articles/5727115-all-pos-disable-auto-proration-upon-activating-deactivating-the-register-released-29-09-2021 |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:29 UTC |
| Last updated in Intercom | 2026-03-13 03:53 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Article Date </b></p></td><td><p class="no-margin">4th October 2021</p></td></tr><tr><td><p class="no-margin"><b>Update Type </b></p></td><td><p class="no-margin">Feature Enhancement</p></td></tr><tr><td><p class="no-margin"><b>Feature</b></p></td><td><p class="no-margin">Disable Auto-proration Upon Activating/Deactivating the Register</p></td></tr><tr><td><p class="no-margin"><b>Platform</b></p></td><td><p class="no-margin">POS</p></td></tr><tr><td><p class="no-margin"><b>Environment </b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>Product Manager</b></p></td><td><p class="no-margin">Jonathan</p></td></tr><tr><td><p class="no-margin"><b>Country</b></p></td><td><p class="no-margin">ALL</p></td></tr><tr><td><p class="no-margin"><b>User</b></p></td><td><p class="no-margin">Merchant</p></td></tr><tr><td><p class="no-margin"><b>(Confirmed) Release Date</b></p></td><td><p class="no-margin">29th September 2021</p></td></tr><tr><td><p class="no-margin"><b>Status</b></p></td><td><p class="no-margin">Released</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_08dde8de9a"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_44e063284d" target="_blank" class="intercom-content-link">What is It About?</a></p></li><li><p class="no-margin"><a href="#h_2bbd73865b" target="_blank" class="intercom-content-link">What is the Purpose?</a></p></li><li><p class="no-margin"><a href="#h_4fe088848d" target="_blank" class="intercom-content-link">What is the Existing Practice?</a></p></li><li><p class="no-margin"><a href="#h_62f1008172" target="_blank" class="intercom-content-link">What is the New Practice?</a></p></li><li><p class="no-margin"><a href="#h_60aba881c3" target="_blank" class="intercom-content-link">What is the Benefit?</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_44e063284d"><b>What is It About? </b></h1><p class="no-margin"></p>
<p class="no-margin">Merchants will no longer be prorated (issued a credit refund in Chargebee) when deactivating a register in the BackOffice. Additionally, merchants in Malaysia will only be able to purchase additional register licenses in the BackOffice via Billing 2.0.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_2bbd73865b"><b>What is the Purpose? </b></h1><p class="no-margin"></p>
<p class="no-margin">To ensure that recognised payments from merchants are not inaccurate due to the prorated credit refunds from deactivated registers.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_4fe088848d"><b>What is the Existing Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">1. When merchants deactivate a register, a prorated credit refund is issued on Chargebee. This refund would eventually be used on future payments from merchants, affecting the accuracy of our payment records.</p><p class="no-margin"></p>
<p class="no-margin">2. When merchants activate a new register that exceeds the number of licenses they have, they will automatically be charged for an additional license to accommodate the activated register if they have a credit card saved on file via the BackOffice.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_62f1008172"><b>What is the New Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">Two new practices will be implemented:</p><p class="no-margin"></p>
<p class="no-margin"><b>1. Disabling of Auto-proration</b></p><ul><li><p class="no-margin"><b>No prorated credit refund will be issued in Chargebee when a merchant deactivates a register.</b></p></li><li><p class="no-margin"><b>The</b> <b>deactivation of a register will NOT remove the register license from Chargebee</b>, e.g. if on Chargebee a merchant has 9 stores and 1 additional register, if the merchant deactivates a register from the BackOffice, Chargebee should still show the merchant having 9 stores and 1 additional register.</p></li></ul><p class="no-margin"></p>
<p class="no-margin"><b>2. Error Message on Manual Activation of a Register</b></p><p class="no-margin"></p>
<p class="no-margin">If a merchant tries to manually activate a register that exceeds the number of licenses they currently have for a store, <b>they will be met with one of two error messages. </b>Both error messages will encourage the merchant to purchase an additional register license for the register they are trying to activate.</p><p class="no-margin"></p>
<p class="no-margin"><b>Error Message 1 </b></p><p class="no-margin"></p>
<p class="no-margin"><b>Example Scenario:</b> If a merchant has 'Store A' that has an additional register license (meaning they can activate two registers with 'Store A') and 'Store B' with no store license (therefore, with no licenses to activate a register), they will get the following message if they attempt to activate a register with 'Store B':</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/432126699/02d5b643ce547503c02f602a/b1.jpg?expires=1779408000&amp;signature=e72a1ee8cb97dcb9980f97952f8b3bd5ad3c93a029134e25807dd6f5a5f00b2a&amp;req=cCMlF8t4m4hWFb4V1XW4gesWeUq4KewncaUjDeNYb4yocAltV3zol0AVl7LY%0A%2BNkE8uZbBIJG%2B8JMDvY%2Fz%2B%2FcTw%3D%3D%0A" width="1013" height="945" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><b>Error Message 2 </b></p><p class="no-margin"></p>
<p class="no-margin"><b>Example Scenario:</b> If a merchant has 'Store A' and 'Store B' (both with no extra register licenses), and they try to activate a second register for either store, they will be met with the following message:</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/432126727/e5568c4d5bebb6c4a80be938/b2.jpg?expires=1779408000&amp;signature=ffb0daa01891e92725f3f1e6a303ccd0e5057050afcfebfec1433280a2673701&amp;req=cCMlF8t4moNYFb4V1XW4gR7jp4gSWCK6FS1KRwa3MltyBBoA2TvhnGybMwYF%0AUslsVuFLgEvGVyttj0bYKr0rug%3D%3D%0A" width="1061" height="910" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_60aba881c3"><b>What is the Benefit?</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>Increased accuracy of merchant payment records to StoreHub</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Advantage<br></b>Better record of payments made by the merchant to StoreHub.</p><p class="no-margin"></p>
<p class="no-margin"><b>Benefit</b></p><p class="no-margin">No mid-way credit refunds will be issued to merchants to affect any future payments made them.</p>
```
