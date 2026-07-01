# QBO Troubleshooting: TxnId Missing in Request

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727085` |
| Public URL | https://care.storehub.com/en/articles/5727085-qbo-troubleshooting-txnid-missing-in-request |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:29 UTC |
| Last updated in Intercom | 2026-03-13 03:53 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## Body

```html
<p class="no-margin"></p>
<h1 id="h_23cc7a2521"><b>What You Will Learn In This Guide </b></h1><h1 id="h_839d8d1d5c"></h1><ul><li><p class="no-margin">Guidance on what to do when facing the following error.<br>​<br>​Error:  <br>Required parameter LinkedTxn.TxnId' is missing in the request"<br>​<br>​Solution:<br>Mark the shift as synced (Mark Synced).</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_391af7b054"><b>Important Notes</b></h1><p class="no-margin"><br>This error would likely happen due to a dummy/test transaction that was reset previously, but the iPad was not deactivated (because deactivation of the Register is required after resetting transactions on the Register).<br>​<br>The shift would have likely remained open but since the transaction was already removed from the system due to the reset of test transactions, </p><p class="no-margin"></p>
<p class="no-margin">it's okay to Mark Synced<b><i> </i></b><b>if</b> it's a test transaction. </p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/935554042/80e34a52b8521735018e3bc6/image.png?expires=1779408000&amp;signature=09a01b160fc9f34868b1d45291687498a96314936f3bd06d4e2d2f62750c990b&amp;req=fSMiE8x6nYVdFb4V1XW4gfh3L%2F17dUZ1wX%2BFzp8TtPpYb5lIp%2FrsUr%2Fl4FpF%0Axetad8aESooOOXZRA%2BoDxJihkQ%3D%3D%0A" width="1395" height="744" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_7277ce5300" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_fd4b97f225">Interested to read more about QBO troubleshooting? Read how to map products between StoreHub &amp; QBO on this <a href="https://care.storehub.com/en/articles/5727098" target="_blank" class="intercom-content-link">article</a>.<br>​</h3>
```
