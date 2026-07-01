# [ALL] CleverTap: Beep Voucher Webhook (Released: 28/06/2021)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727135` |
| Public URL | https://care.storehub.com/en/articles/5727135-all-clevertap-beep-voucher-webhook-released-28-06-2021 |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:30 UTC |
| Last updated in Intercom | 2026-03-13 03:54 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Article Date </b></p></td><td><p class="no-margin">23rd Jun 2021</p></td></tr><tr><td><p class="no-margin"><b>Update Type </b></p></td><td><p class="no-margin">Feature Enhancement</p></td></tr><tr><td><p class="no-margin"><b>Feature</b></p></td><td><p class="no-margin">Voucher Webhook</p></td></tr><tr><td><p class="no-margin"><b>Platform</b></p></td><td><p class="no-margin">CleverTap</p></td></tr><tr><td><p class="no-margin"><b>Environment </b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>Product Manager</b></p></td><td><p class="no-margin">Elwin</p></td></tr><tr><td><p class="no-margin"><b>Country</b></p></td><td><p class="no-margin">MY, TH, PH, SG</p></td></tr><tr><td><p class="no-margin"><b>User</b></p></td><td><p class="no-margin">Internal - Marketing</p></td></tr><tr><td><p class="no-margin"><b>(Confirmed) Release Date</b></p></td><td><p class="no-margin">28th Jun 2021</p></td></tr><tr><td><p class="no-margin"><b>Status</b></p></td><td><p class="no-margin">Released</p></td></tr><tr><td><p class="no-margin"><b>Public Article URL</b></p></td><td><p class="no-margin">-</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_86a123d43e"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_dc12d6d18a" target="_blank" class="intercom-content-link">What is It About?</a></p></li><li><p class="no-margin"><a href="#h_915a133a37" target="_blank" class="intercom-content-link">What is the Existing Practice?</a></p></li><li><p class="no-margin"><a href="#h_7b0b6b58de" target="_blank" class="intercom-content-link">What is the New Practice?</a></p></li><li><p class="no-margin"><a href="#h_c920ef0bd2" target="_blank" class="intercom-content-link">What is the Benefit?</a></p></li><li><p class="no-margin"><a href="#h_b5b5608faa" target="_blank" class="intercom-content-link">How to Use Webhook on CleverTap</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_dc12d6d18a"><b>What is It About? </b></h1><p class="no-margin"></p>
<p class="no-margin">The webhook allows marketing team to generate vouchers automatically.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_915a133a37"><b>What is the Existing Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">When we want to use voucher to incentivise purchase, we always have to do it manually. It usually start from segmenting the consumers based on specific criteria, then prepare a list of unique code, associate it with consumer ID for the consumers we just segmented, upload to IST and wait for approval.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_7b0b6b58de"><b>What is the New Practice? </b></h1><p class="no-margin"></p>
<p class="no-margin">Marketing team can create a segment on CleverTap and link it to webhook. E.g. a segment of consumers who hasn't place order for more than 7 days since app installed.</p><p class="no-margin"></p>
<p class="no-margin">CleverTap will be able to trigger the webhook to create a unique voucher which is associated to any consumers who enter into this segment automatically.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_c920ef0bd2"><b>What is the Benefit?</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Save time with automation</p></li><li><p class="no-margin">Reduce human error</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b5b5608faa"><b>How to Use Webhook on CleverTap?</b></h1><p class="no-margin"></p>
<p class="no-margin">Webhook will be setup on CleverTap configuration. You can choose 'Webhook' when selecting channel for Campaigns.</p><ol><li><p class="no-margin">When configuring webhook for campaign, choose the webhook from the dropdown. Leave 'URL key value pair' empty.<br>​</p><div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/432128090/ac1d39dfc42761266c9b37fd/b1.jpg?expires=1779408000&amp;signature=475db6eec5f597f2bdbb44d0ed099e6dc28da07e582f34e1e08cf4a103d6bb2e&amp;req=cCMlF8t2nYhfFb4V1XW4gYXGwAKxOsxPu7wX%2FZW8aWjh8Rv9vYCYmnMm8EDM%0AK9zt7hoiSIsg860bdIqe9eHkVw%3D%3D%0A" width="1484" height="454" style="height: auto;"></div><p class="no-margin"></p>
</li><li><p class="no-margin">In the next section, select 'JSON' format. Choose 'Profile variables and custom body' and make sure 'Email, Identity and CleverTap ID' is checked. This will ensure the voucher will be generated to the specific consumer.<br>​</p><div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/432128142/7b66b9a299ebf31b468dfb2b/b2.jpg?expires=1779408000&amp;signature=192af666147f526d7562381f9bdee62b080b21d74ab5b4567ef9af4b105284f3&amp;req=cCMlF8t2nIVdFb4V1XW4gZrFmhqFfHMGFsH1eIx1bXg%2BiLkD8v9BS4RIfkIO%0AFsv3RDxvUB62in4QYxcx9xBjSQ%3D%3D%0A" width="1435" height="723" style="height: auto;"></div><p class="no-margin"></p>
</li><li><p class="no-margin">Under 'Custom key value pairs', setup the vouchers according to your requirements (e.g. RM10 vouchers with minimum spend of RM5, 3 days validity). Refer to the table below for key value pair details.</p></li></ol><p class="no-margin"></p>
<p class="no-margin">Note:</p><ul><li><p class="no-margin">please ensure the audience segment focus on logged in user. A guest user will not have consumer ID and the generated voucher will not be associated with this guest user.</p></li><li><p class="no-margin">For optional fields, do not include the key value pair at all. e.g. if the voucher can be used in any account. DO NOT add 'account name' in key value pair.</p></li></ul><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Column Name</b></p></td><td><p class="no-margin"><b>Description</b></p></td></tr><tr><td><p class="no-margin">account name</p></td><td><p class="no-margin">Enter merchant account name here if it is only for specific merchant account.</p><p class="no-margin">Separate by comma</p><p class="no-margin">optional</p></td></tr><tr><td><p class="no-margin">category</p></td><td><p class="no-margin">StoreHub Marketing</p><p class="no-margin">StoreHub Compensation</p><p class="no-margin">Merchant Marketing</p><p class="no-margin">Sold by merchant (consumer can buy voucher from merchants)</p><p class="no-margin">Sold by StoreHub (we're exploring selling platform vouchers)</p></td></tr><tr><td><p class="no-margin">channel</p></td><td><p class="no-margin">beep delivery</p><p class="no-margin">beep pickup</p><p class="no-margin">beep dine-in</p><p class="no-margin">beep takeaway</p><p class="no-margin">Separate by comma if support multiple channel.</p></td></tr><tr><td><p class="no-margin">currency</p></td><td><p class="no-margin">MYR</p><p class="no-margin">SGD</p><p class="no-margin">PHP</p><p class="no-margin">THB</p></td></tr><tr><td><p class="no-margin">min spend</p></td><td><p class="no-margin">10</p></td></tr><tr><td><p class="no-margin">payout</p></td><td><p class="no-margin">yes - StoreHub will pay merchant the voucher value</p><p class="no-margin">no - StoreHub will not pay merchant the voucher value</p></td></tr><tr><td><p class="no-margin">remarks</p></td><td><p class="no-margin">This is for internal reference.</p><p class="no-margin">You can use this to track which campaign the voucher is generated for.</p></td></tr><tr><td><p class="no-margin">source</p></td><td><p class="no-margin">web,app - for both web and app</p><p class="no-margin">app - only for app</p></td></tr><tr><td><p class="no-margin">validity days</p></td><td><p class="no-margin">7</p><p class="no-margin">in days</p></td></tr><tr><td><p class="no-margin">value</p></td><td><p class="no-margin">10</p></td></tr><tr><td><p class="no-margin">name</p></td><td><p class="no-margin">This name will display to consumer</p></td></tr></tbody></table></div>
```
