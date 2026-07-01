# (ALL) Sales : Manual Post Won Email / Sign Up Link Process

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727394` |
| Public URL | https://care.storehub.com/en/articles/5727394-all-sales-manual-post-won-email-sign-up-link-process |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:33 UTC |
| Last updated in Intercom | 2026-03-13 03:55 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<p><b>Effective Date:</b> 26-Feb-2021</p><p><b>Prepared by: </b>Violet Tan</p><p><b>Purpose and Scope</b></p><ul><li><p>The purpose of this process is to ensure merchant receives the correct link for sign up to avoid duplicate leads in Salesforce, even though the link was sent manually.</p></li><li><p>This sign up link will only be sent when the merchant has not received the triggered Post Won / Closed Won email at Ready to Onboard Stage, or when the merchant prefers to make payment for their Software Plan via Credit Card.</p></li></ul><p><b>Responsibilities</b></p><ul><li><p>Assigned BC (Opportunity Owner) in Salesforce will be responsible to send the Sign Up Link to merchant manually if merchant requested for the link from BC.</p></li><li><p>This process is owned by the Business Consultant Team Lead.</p></li></ul><p><b>Definition </b></p><p><b>MY :</b> Malaysia</p><p><b>TH :</b> Thailand</p><p><b>PH :</b> Philippines</p><p><b>BC :</b> Business Consultant<br><br>​</p><p><b>Links </b></p><ul><li><p>MY Signup Link Email <a href="https://storehub.lightning.force.com/lightning/r/sObject/00X2w000000h7IhEAI/view?queryScope=userFolders" target="_blank" class="intercom-content-link">&lt;here&gt;</a></p></li><li><p>TH Signup Link Email <a href="https://storehub.lightning.force.com/lightning/r/sObject/00X2w000000h7MKEAY/view?queryScope=userFolders" target="_blank" class="intercom-content-link">&lt;here&gt;</a></p></li><li><p>PH Signup Link Email <a href="https://storehub.lightning.force.com/lightning/r/sObject/00X2w000000h7MAEAY/view?queryScope=userFolders" target="_blank" class="intercom-content-link">&lt;here&gt;</a></p></li></ul><p><b>Procedure</b></p><ol><li><p>BC are required to follow the below format of the sign up link.</p></li></ol><ul><li><p><b>Standard link format: </b><a href="https://secure.storehub.com/register?h=%7B!Opportunity.Id%7D#/" target="_blank" class="intercom-content-link">https://secure.storehub.com/register?h={!Opportunity.Id}#/</a> {!Opportunity.Id} above must be replaced with the Opportunity ID from Salesforce</p></li><li><p><b>Sample: </b><a href="https://secure.storehubhq.com/register?h=0012w000009v7GSAAY" target="_blank" class="intercom-content-link">https://secure.storehubhq.com/register?h=</a>0062w000002Y9KgAAK#/<b> </b></p></li></ul><ol><li><p>Each Opportunity has their own Opportunity ID<b>. </b>Don't forget to generate a new link for new merchants and don't reuse the link after inserting the Opportunity ID.</p></li><li><p><b> Opportunity ID</b> can only be retrieved from <b>Opportunity Page</b>. Not from Account, Contact or Leads.</p></li><li><p>Refer to the screenshot below on how to get the Opportunity ID:<br>​</p></li><li><p>For Software payment via Credit Card, please use the Sign Up Link template. Please note that each country has their own template. Below is the sample of the email template in Salesforce: <br>​</p></li></ol><p><b>Revision History</b></p><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p><b>Revision Date</b></p></td><td><p><b>Section</b></p></td><td><p><b>Details of Change</b></p></td></tr><tr><td><p>26-Feb-2021</p></td><td><p>NEW</p></td><td></td></tr></tbody></table></div><p><a href="#returntotop" target="_blank" class="intercom-content-link"><i>(Return to top)</i></a></p>
```
