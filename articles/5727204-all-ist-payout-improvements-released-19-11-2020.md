# [ALL] IST: Payout Improvements (Released: 19/11/2020)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727204` |
| Public URL | https://care.storehub.com/en/articles/5727204-all-ist-payout-improvements-released-19-11-2020 |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:31 UTC |
| Last updated in Intercom | 2026-03-13 03:54 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Article Date </b></p></td><td><p class="no-margin">20th Nov 2020</p></td></tr><tr><td><p class="no-margin"><b>Update Type </b></p></td><td><p class="no-margin">Feature Enhancement</p></td></tr><tr><td><p class="no-margin"><b>Feature</b></p></td><td><p class="no-margin">Payout</p></td></tr><tr><td><p class="no-margin"><b>Platform</b></p></td><td><p class="no-margin">IST, BackOffice</p></td></tr><tr><td><p class="no-margin"><b>Environment </b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>Product Manager</b></p></td><td><p class="no-margin">Elwin</p></td></tr><tr><td><p class="no-margin"><b>Country</b></p></td><td><p class="no-margin">MY, TH, PH, SG</p></td></tr><tr><td><p class="no-margin"><b>User</b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>(Confirmed) Release Date</b></p></td><td><p class="no-margin">19th Nov 2020</p></td></tr><tr><td><p class="no-margin"><b>Status</b></p></td><td><p class="no-margin">Released</p></td></tr><tr><td><p class="no-margin"><b>Public Article URL</b></p></td><td><p class="no-margin">-</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_9da0060425"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_3520f98c8e" target="_blank" class="intercom-content-link">What is It About?</a></p></li><li><p class="no-margin"><a href="#h_162251ab27" target="_blank" class="intercom-content-link">What is the Existing Practice?</a></p></li><li><p class="no-margin"><a href="#h_a3440da2a4" target="_blank" class="intercom-content-link">What is the New Practice?</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_3520f98c8e"><b>What is It About? </b></h1><p class="no-margin"></p>
<p class="no-margin">Minor changes to payout processes.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_162251ab27"><b>What is the Existing Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>StoreHub's Payout Bank</b><br>Alliance Bank for Malaysia account.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Payout to PH Banks by Finance</b><br>Finance team had to manually replace Swift Code with BRSTN Code via Excel VLookup, as this is a requirement for routing to PH Banks. The process is very manual and time consuming</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Bank Account Number at BackOffice</b><br>Does not allow space, alphabets, and special characters<br><b><i>Error Message</i></b><i>: Only numeric characters are allowed.</i></p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/431638279/4e8a9d9e11aa452e48dda212/b1.jpg?expires=1779408000&amp;signature=dfcae55af6df262a90433df4d4b4cccdf36658ed38190320d0c499f5b10cbc13&amp;req=cCMmEMp2n4ZWFb4V1XW4gb9jXDKbrTwGh0Fg%2FRx84tNB0RdUeSwPgw3bJOsl%0AQsJYpuht769EH1uFR2es%2Bw6kJQ%3D%3D%0A" width="1776" height="673" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Payout Process for Finance</b><br>Upload payout file by week - unsettled payouts dated before selected week are processed manually.</p><p class="no-margin"></p>
<p class="no-margin">For instance, if finance selects <b>16th Nov to 20th Nov</b>, the payouts will only payout for this date range, and any unsettled payouts prior to this will be missed.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_a3440da2a4"><b>What is the New Practice? </b></h1><p class="no-margin"></p>
<p class="no-margin"><b>StoreHub's Payout Bank</b><br>Switch from Alliance Bank to Citibank. Batch payout format updated to Citibank format</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Payout to PH Banks by Finance</b><br>All payouts to PH banks will automatically will follow the BRSTN Code (Bank Routing Symbol Transit Number)</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Bank Account Number at BackOffice</b><br>Does not allow space, alphabets, and special characters<br><b><i>Error Message</i></b><i>: Only numeric characters are allowed.</i></p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>[Philippines only] Bank Account Name at BackOffice</b><br><b><i>Error Message</i></b><i>: Please note that the allowed characters for GIRO Beneficiary Name field are only alphabets, numbers, and special characters (.,-&amp;).</i><br>​</p><p class="no-margin"></p>
<p class="no-margin"><b>Payout Process for Finance</b><br>Select payout duration - unsettled payouts dated before selected day will be included automatically.</p><p class="no-margin"></p>
<p class="no-margin">Finance team will now select the final date of payout, e.g. <b>20th Nov</b>. All unsettled payouts prior to that date will be processed automatically. This will help to solve the issue of missing payouts.<br>** All missed payouts in the past will be processed by next week (23rd - 27th Nov), provided the total payout is not in negative.</p>
```
