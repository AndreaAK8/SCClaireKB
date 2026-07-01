# Troubleshooting: Leading Zero (0) Missing in Customer Phone Numbers

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727450` |
| Public URL | https://care.storehub.com/en/articles/5727450-troubleshooting-leading-zero-0-missing-in-customer-phone-numbers |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:34 UTC |
| Last updated in Intercom | 2026-03-13 03:55 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<p class="no-margin">Since Microsoft Excel will convert long numbers and remove the leading 0 in front of a phone number, you may use the below steps and formula to retain formatting.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 1.</b><br>In your BackOffice, export customer details via CSV &gt; Import the file to <b>Google Sheets </b>&gt; At 'Convert text to numbers and dates', select <b>No</b>.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619271/98e5d6573ec6a0e430f4ed6d/Leading+Zero+2.jpeg?expires=1779408000&amp;signature=35e686599e9a6c68d3114c03d3b702786c80f6d87a9ad482bc112c7712f1c8a0&amp;req=cSMlEMh3n4ZeFb4V1XW4gSedYihqI4Fcozu0NPIt3YX09Hi63kGdhPJS8%2B8w%0Ao77jY7DMcVY8A6oobyrKVrmgRg%3D%3D%0A" width="920" height="1260" style="height: auto;"></div><p class="no-margin"><b>Step 2.</b> <br>Insert a new column on the right side of the Phone column:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619370/596ef173e7f6992731accef7/Leading+Zero+3.jpeg?expires=1779408000&amp;signature=fd36f99c16af1c3b38377e53a804d62c40859f37c84281a18be4cb3b8e8fa8a6&amp;req=cSMlEMh3noZfFb4V1XW4gUQpuSc9lfo3VMmiSCF%2BmBP3gA8z9HtNytfGLj4S%0AdDyihQ%2BEoxtVbozvoL6JwoHXfA%3D%3D%0A" width="2060" height="866" style="height: auto;"></div><p class="no-margin"><b>Step 3. </b><br>Highlight the first cell in the new column and insert the formula below:</p><p class="no-margin"></p>
<p class="no-margin"><b>=if(D3="","",if(left(D3,1)="0",concatenate("+6"&amp;D3),CONCATENATE("+60"&amp;D3)))</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Meaning of the formula:<br></b>The first IF is: if the D3 is empty, then leave it empty. <br><br>If it's not empty, then start the second if: IF the first number from the left is a 0, then put a +6 in front of it. If not, then put a +60 in front of it.<br><br>​</p><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619442/ef06bbb5a5848b6819a57bda/Leading+Zer+o4.jpeg?expires=1779408000&amp;signature=d1aff9598511694d7de1a1a031059a0c99d43ad1c114b51894b3a6c6747cf083&amp;req=cSMlEMh3mYVdFb4V1XW4gThGrSEoMJXVbqaRTzcPPudPJ%2Bm160SslxqxB%2FWM%0A40FTyeD5PdrAb0seOn0EeqV%2Bjw%3D%3D%0A" width="2046" height="1110" style="height: auto;"></div><p class="no-margin"><b>Step 4.</b> <br>In order to apply the formula to each row, click the cell to highlight the cell, then click and drag the small blue square box all the way down the end of the sheet:<br>​</p><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619574/77309b6f1b549fe1dcb262a4/Leading+Zer0+5.jpeg?expires=1779408000&amp;signature=47a37bb4d44d8dd8dd884dfda5abef55b0876dd67650651134ccdacba8b1c876&amp;req=cSMlEMh3mIZbFb4V1XW4gVqcb%2FUp5FKXVR8LrpL%2BhNoLAtA3eNDNbgEHCDP9%0Abx6cAKBOPZC4KLoP52JGWPK6lA%3D%3D%0A" width="2048" height="1122" style="height: auto;"></div><p class="no-margin"><b>Step 5.</b> <br>Select the entire column &gt; Right Click &gt; Copy:<br>​</p><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619623/c808ab920ea7fb3fb69eb89a/Leading+Zero+6.jpeg?expires=1779408000&amp;signature=c401154c952479623c5f5aa9a905c2ac05f9b97a5e1d8434e31e20aaf72a9ea6&amp;req=cSMlEMh3m4NcFb4V1XW4gVWK%2F245gpG0rdylPFbIWxUexRAz45xNq5HFGfI4%0AzejUFugipM%2B38Bn0oQUUROIU2w%3D%3D%0A" width="2048" height="1111" style="height: auto;"></div><p class="no-margin"><b>Step 6.</b><br>Go to the Phone column &gt; Right click &gt; Paste Special &gt; Paste Value only:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619719/9f1988f09e9a0e1cafdf682e/Leading+Zero+7.jpeg?expires=1779408000&amp;signature=1da34311eafc30e5802b26115f81af64a221a93b3a744599a586702abc38918d&amp;req=cSMlEMh3moBWFb4V1XW4gXMH68si5HWvuSiRpIAc0Cpn1zuzfanSfyKFqRxF%0AyrxzYTZyg1KP3jvhkXJKews1ZA%3D%3D%0A" width="2008" height="1278" style="height: auto;"></div><p class="no-margin"><b>Step 7.</b><br>As you paste the value in the Phone column, the title 'Phone' will be removed, remember to rename the column as 'Phone'. <br><br>Once done, delete the column that is with the formula:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619776/20d158f41270ffc0bcecdee8/Leading+Zero+8.jpeg?expires=1779408000&amp;signature=fdb7f0dd850f5432970e5120bfb1767d37639d23cc1c99e43808c1fb412b1b45&amp;req=cSMlEMh3moZZFb4V1XW4gTupojRyNIgDRp03XEFk%2BT61nVE7jB6dCkkAhJim%0AJW19zz0UCMWEfuXkFIk2l8CA5g%3D%3D%0A" width="2394" height="1172" style="height: auto;"></div><p class="no-margin"><b>Step 8. </b><br>Download the file in CSV format:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/532619826/3cdd5b8831e129586b1c7625/Leading+Zero+9.jpeg?expires=1779408000&amp;signature=1a62a99fc26130e435262de38b7743c70dfea5dac581ca4c83ba7da2de9642db&amp;req=cSMlEMh3lYNZFb4V1XW4gTiEPqapyBK7SoYg7JbH4jxmrDdn7Sbala39ZnRY%0Ahb4GQnGTPJZWOAeJkMBWvtEgBg%3D%3D%0A" width="1282" height="1210" style="height: auto;"></div><p class="no-margin"><b>Step 9. </b><br>Upload it to the BackOffice &gt; Customer &gt; Import CSV</p>
```
