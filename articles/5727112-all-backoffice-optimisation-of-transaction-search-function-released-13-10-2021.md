# [ALL] BackOffice: Optimisation of Transaction Search Function (Released: 13/10/2021)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727112` |
| Public URL | https://care.storehub.com/en/articles/5727112-all-backoffice-optimisation-of-transaction-search-function-released-13-10-2021 |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:29 UTC |
| Last updated in Intercom | 2026-03-13 03:53 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Article Date </b></p></td><td><p class="no-margin">14th October 2021</p></td></tr><tr><td><p class="no-margin"><b>Update Type </b></p></td><td><p class="no-margin">Feature Enhancement</p></td></tr><tr><td><p class="no-margin"><b>Feature</b></p></td><td><p class="no-margin">Optimisation of Transaction Search Function</p></td></tr><tr><td><p class="no-margin"><b>Platform</b></p></td><td><p class="no-margin">BackOffice</p></td></tr><tr><td><p class="no-margin"><b>Environment </b></p></td><td><p class="no-margin">-</p></td></tr><tr><td><p class="no-margin"><b>Product Manager</b></p></td><td><p class="no-margin">Jonathan</p></td></tr><tr><td><p class="no-margin"><b>Country</b></p></td><td><p class="no-margin">ALL</p></td></tr><tr><td><p class="no-margin"><b>User</b></p></td><td><p class="no-margin">Merchant</p></td></tr><tr><td><p class="no-margin"><b>(Confirmed) Release Date</b></p></td><td><p class="no-margin">13th October 2021</p></td></tr><tr><td><p class="no-margin"><b>Status</b></p></td><td><p class="no-margin">Released</p></td></tr></tbody></table></div><hr><p class="no-margin"></p>
<h1 id="h_1667a71781"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_c2af0c4ef6" target="_blank" class="intercom-content-link">What is It About?</a></p></li><li><p class="no-margin"><a href="#h_87d882b60e" target="_blank" class="intercom-content-link">What is the Purpose?</a></p></li><li><p class="no-margin"><a href="#h_57f14cd0bb" target="_blank" class="intercom-content-link">What is the Existing Practice?</a></p></li><li><p class="no-margin"><a href="#h_39ba6c1e0e" target="_blank" class="intercom-content-link">What is the New Practice?</a></p></li><li><p class="no-margin"><a href="#h_8073962df6" target="_blank" class="intercom-content-link">What is the Benefit?</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_c2af0c4ef6"><b>What is It About? </b></h1><p class="no-margin"></p>
<p class="no-margin">New restrictions will be placed on the transaction search function to optimise the search time for transactions in the BackOffice.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_87d882b60e"><b>What is the Purpose? </b></h1><p class="no-margin"></p>
<p class="no-margin">To optimise both the time searching for transactions in the BackOffice and the performance of the database.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_57f14cd0bb"><b>What is the Existing Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">In the BackOffice, at <b>Transactions &gt; All Transactions</b>, you can search for transactions using ANY sequence of digits as long as it is in the receipt number of the desired transaction. Also, transactions are sorted by their created time.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_39ba6c1e0e"><b>What is the New Practice?</b></h1><p class="no-margin"></p>
<p class="no-margin">In the BackOffice, at <b>Transactions &gt; All Transactions</b>, transactions can only be searched using the leading or trailing digits in the receipt number of the desired transaction. Transactions will also no longer be sorted by their created time.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 1.</b></p><p class="no-margin">For example, when searching for the following transaction (Receipt number: 0022102081613555):</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/430872004/7f93a7cbec9b2c743d9342e8/rs1.jpg?expires=1779408000&amp;signature=73d888fc26f2ac993206d29fab203be183e98228607f458c83958c541616e174&amp;req=cCMnHs58nYFbFb4V1XW4gUWc7OMxSb1n7g8Tg1xCoHHu6K6Xk%2B%2FPZzHLgJQp%0Adqk7q6suhrgvoFhKtLdQVrnkMw%3D%3D%0A" width="1769" height="457" style="height: auto;"></div><p class="no-margin"><b>Step 2a.</b></p><p class="no-margin">You can search for it using the leading digits (0022102, leading 0's can be omitted) like so:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/430872040/543e9b8202485b0f30d0c9f6/rs2.jpg?expires=1779408000&amp;signature=6bffddd273a4a5e7a40715026eff113445ee8c1eeb7dde18735048fa6e8f1656&amp;req=cCMnHs58nYVfFb4V1XW4gaErbt883cpbdbQkbMXhu%2Fp%2BK%2FBZPbXpwC2%2FNGpx%0AglGPPq1mXD2OH2cCiWel2Mtzqw%3D%3D%0A" width="1784" height="470" style="height: auto;"></div><p class="no-margin"><b>Step 2b. </b></p><p class="no-margin">Alternatively, you can search for it using the trailing digits (13555) like so:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/430872095/9cf589b426ccd4760184c93e/rs3.jpg?expires=1779408000&amp;signature=81caa7faec36a667d911af319c79568cbe56993a92d173f07dcdc2d58cbf886a&amp;req=cCMnHs58nYhaFb4V1XW4gYAElmTqh95tVPf%2BDDltocYM3pcTWsgfP87TfBDP%0AWoCvtNkgwo3b7P2rFDkfed1KYg%3D%3D%0A" width="1792" height="450" style="height: auto;"></div><p class="no-margin">Searching for a transaction using ANY sequence of digits in the receipt number (208161) will show no results:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/430872132/db05a7402a6b064963e29ce4/rs4.jpg?expires=1779408000&amp;signature=5f423e72644fa8fa37549d352497f070f876f25f72b2b274903d9e06dbe65057&amp;req=cCMnHs58nIJdFb4V1XW4gYSKaRzKfsbBN5JaYCdQS10AYn6v7ISEs7phonlF%0AVwDLArPdohejnm7iGqPLvTMHlA%3D%3D%0A" width="1798" height="436" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_8073962df6"><b>What is the Benefit?</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>Optimise merchant search times for transactions</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Advantage<br></b>Faster search times for transactions in the BackOffice.</p><p class="no-margin"></p>
<p class="no-margin"><b>Benefit</b></p><p class="no-margin">Better performance of the database in general to accompany the improved search function.</p>
```
