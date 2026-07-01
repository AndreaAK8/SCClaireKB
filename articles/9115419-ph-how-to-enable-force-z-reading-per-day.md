# [PH] How to Enable Force Z-Reading Per Day

## Article metadata

| Field | Value |
|---|---|
| Article ID | `9115419` |
| Public URL | https://care.storehub.com/en/articles/9115419-ph-how-to-enable-force-z-reading-per-day |
| State | **published** |
| Locale | en |
| Created in Intercom | 2024-03-26 02:58 UTC |
| Last updated in Intercom | 2026-03-11 05:50 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **57** |
| Share of all FIN citations | 0.18% |
| Resolution rate (FIN resolved on own) | **59.6%** |
| Routing rate (FIN routed to human) | 21.1% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 34 |
| Routed count | 12 |
| Abandoned count | 0 |
| Rated by customer | 8 convs |
| Average rating | 4.25 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 6 |
| Avg FIN messages per conv | 16.4 |
| Avg customer messages per conv | 11.4 |
| First cited | 2026-03-11 14:34 UTC |
| Last cited | 2026-05-19 04:09 UTC |

## Description

Having trouble with multiple Z-Reading reports a day? Heres a guide that could help solve your problem.

## Body

```html
<h1 id="h_57d2a4aead"><b>What You Will Learn In This Guide</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">How to enable settings in BackOffice to force only 1 Z-Reading Report per day.</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_278e1bd6c1"><b>Important Note</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Ensure you have internet access to avoid any disruptions when closing the Z-Reading Report.</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_c6bc319baf"><b>What are the benefits of this function?</b></h1><p class="no-margin"></p>
<p class="no-margin">Reports for malls like Robinsons must be in a daily format based on Z-reading data.</p><p class="no-margin"></p>
<p class="no-margin">1. <b>Z-reading covers more than one day:</b> If a cashier forgets to close the Z-reading at the end of the day, it continues and includes all sales until it’s closed, resulting in Z-readings that cover more than one day. This also means you may not have Z-reading for some days because it was all covered under 1 Z-reading of previous day.</p><p class="no-margin"></p>
<p class="no-margin">2.<b> Multiple Z-readings in a day</b>: Conversely, if a cashier closes the Z-reading too early, it can lead to multiple Z-readings in one day.</p><p class="no-margin"></p>
<p class="no-margin">Both scenarios can cause issues in generating accurate daily reports.</p><hr><p class="no-margin"></p>
<h1 id="h_a4eb197f12"><b>Enabling the Z-Reading Report Feature</b></h1><p class="no-margin">1. On the BackOffice, click on Stores under Settings.</p><p class="no-margin"></p>
<p class="no-margin">2. On the General tab, scroll all the way down to [Beta] Force only 1 Z-Reading per day on each activated POS register and click on Enable.</p><p class="no-margin"></p>
<p class="no-margin">3. Click Save.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/1147772211/f11387fcfc390365676d7095/asynccode?expires=1779408000&amp;signature=9b59a55823e77f992ee800765a03333da0a29395cadbe2ede98f114fff61231d&amp;req=dSEjEc55n4NeWPMW3nq%2BgQ584JeYELCXbsdkQJrhgY8A1tAcmyOK8%2FRwRAWH%0A1BWl3GgcIMd8JUwHRKfHr5n6yqM%3D%0A" width="1032" height="512" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_79f2dae8e0"><b>What are the changes after the feature is enabled?</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><p class="no-margin"><b>Situation</b></p></td><td><p class="no-margin"><b>When</b> <b>Disabled (Default)</b></p></td><td><p class="no-margin"><b>When</b> <b>Enabled</b></p></td></tr><tr><td><p class="no-margin">Z-reading closed multiple times on the same day.</p></td><td><p class="no-margin">Multiple Z-reading will be created.</p></td><td><p class="no-margin">Only one Z-reading will be created. Each subsequent "close Z-reading" action will regenerate the Z-reading for the day.</p></td></tr><tr><td><p class="no-margin">Failure to close the Z-reading</p><p class="no-margin">E.g., If you didn’t close the Z-reading on Monday (with sales) and continued operations on Tuesday.</p></td><td><p class="no-margin">The next Z-reading will likely cover multiple days if you don't perform a close Z-reading on the POS during a holiday. For example, if the last close Z-reading was on Sunday night, the new Z-reading would start on Sunday and end on Tuesday night.</p></td><td><p class="no-margin">The POS will prompt you to close the Z-reading if no Z-reading has been generated prior to today (where "today" is defined by the 'Operation Closing Time' set in BackOffice).</p><p class="no-margin">A Z-reading will be generated when the cashier closes it, and it will automatically cut off at the 'Operation Closing Hour' (default is 12 a.m.).</p></td></tr><tr><td><p class="no-margin">No sales for the day</p><p class="no-margin">E.g., If you didn’t close the Z-reading on Monday (a holiday) and continued operations on Tuesday.</p></td><td><p class="no-margin">If you don't perform a close Z-reading on the POS during a holiday, the next Z-reading will likely cover multiple days.</p><p class="no-margin">For example, if the last Z-reading was closed on Sunday night, the new Z-reading would start on Sunday and end on Tuesday night.</p></td><td><p class="no-margin">When you resume operations on Tuesday, the POS will prompt you to close the Z-reading.</p><p class="no-margin">The Z-reading will always automatically cut off at 12 a.m. (the default operation closing hour).</p><p class="no-margin">As a result, you’ll receive a Z-reading with a start time of Monday at 12 a.m. and an end time of Tuesday at 12 a.m. This Z-reading will indicate that there were no sales during the day.</p></td></tr><tr><td><p class="no-margin">Z-reading Start and End Time.</p></td><td><p class="no-margin"><b>Start</b> <b>time</b>: The close time of the previous Z-reading.</p><p class="no-margin"><b>End</b> <b>time</b>: The time when the cashier closes the current Z-reading.</p></td><td><p class="no-margin"><b>Start time:</b> The start of the day.</p><p class="no-margin"><b>End time:</b> The end of the day.</p><p class="no-margin"><i>Note: The definition of 'day' is based on the 'Operation Closing Time.' For example, if your business closes at 2 a.m., you can set the 'Operation Closing Time' to 2 a.m. The Z-reading report will then be generated with 2 a.m. as the cutoff time (this change does not apply retrospectively).</i></p></td></tr></tbody></table></div><p class="no-margin"><i><a href="#h_57d2a4aead" target="_blank" class="intercom-content-link">(Back to Top)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_3539dc401d">Having trouble with closing Z-Reading report? Refer to this <a href="https://care.storehub.com/en/articles/8897739-philippines-how-to-troubleshoot-for-mall-integration" target="_blank" class="intercom-content-link">article</a> for troubleshooting steps.</h3>
```
