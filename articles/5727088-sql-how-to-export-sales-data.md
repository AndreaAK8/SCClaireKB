# SQL: How to Export Sales Data

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727088` |
| Public URL | https://care.storehub.com/en/articles/5727088-sql-how-to-export-sales-data |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:29 UTC |
| Last updated in Intercom | 2026-03-13 03:53 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **126** |
| Share of all FIN citations | 0.39% |
| Resolution rate (FIN resolved on own) | **59.5%** |
| Routing rate (FIN routed to human) | 23.8% |
| Abandon rate (customer abandoned) | 0.8% |
| Resolved count | 75 |
| Routed count | 30 |
| Abandoned count | 1 |
| Rated by customer | 12 convs |
| Average rating | 4.25 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 11 |
| Avg FIN messages per conv | 14.5 |
| Avg customer messages per conv | 10.5 |
| First cited | 2025-11-20 07:09 UTC |
| Last cited | 2026-05-19 04:08 UTC |

## Description

How to export sales data from StoreHub to SQL.

## Body

```html
<p class="no-margin"></p>
<h1 id="h_779788cec6"><b>What You Will Learn In This Guide </b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">How to install the SQL import program.</p></li></ul><ul><li><p class="no-margin">How to set up your SQL customer account in StoreHub.</p></li></ul><ul><li><p class="no-margin">How to export and import sales data into SQL.</p></li></ul><ul><li><p class="no-margin">Common use cases and tips for smooth integration.  </p><p class="no-margin"></p>
</li></ul><hr><h1 id="h_380413184d"><br><b>SQL Accounting</b><br></h1><p class="no-margin"></p>
<h2 id="h_88b62c04e4"><b>What is SQL Accounting Software?</b></h2><p class="no-margin"></p>
<p class="no-margin">SQL Accounting is a popular business accounting software widely used by SMEs in Malaysia and Southeast Asia.</p><p class="no-margin"></p>
<p class="no-margin">It allows merchants to record and manage business transactions — including sales data — in a structured and compliant way.</p><p class="no-margin"></p>
<p class="no-margin">By integrating StoreHub with SQL Accounting, merchants can:</p><ul><li><p class="no-margin">Automatically transfer sales transactions from StoreHub into their accounting system</p><p class="no-margin"></p>
</li><li><p class="no-margin">Save time on manual data entry</p><p class="no-margin"></p>
</li><li><p class="no-margin">Reduce errors and ensure accurate financial records</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note:</i></p><ul><li><p class="no-margin"><i>You’ll need to already be an SQL Accounting user to use this integration with StoreHub.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_29af069493"><b>Step 1: Install the SQL Import Program</b></h2><p class="no-margin"></p>
<p class="no-margin">To import StoreHub sales into SQL Accounting Software, you’ll first need to install the SQL SLPH Import Program. This is a utility tool that enables data transfer between systems.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Steps to Install and Use the SQL SLPH Import Program</b></p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">1. Download the Import Program</p><p class="no-margin"></p>
<ul><li><p class="no-margin"><a href="https://wiki.sql.com.my/wiki/SQL_Acc_XLS_n_MDB_Import#Import_Program" target="_blank" class="intercom-content-link">Download Link: SQL SLPH Import Program v5.2.1.8</a></p><p class="no-margin"></p>
</li><li><p class="no-margin">Version: 5.2.1.8 (Released on 17 February 2023)</p><p class="no-margin"></p>
</li><li><p class="no-margin">MD5 Checksum: 54B8EE0427C28BE48E8BC6F0FE87334F</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Notes:</i></p><ul><li><p class="no-margin"><i>This feature is not supported on Mac iOS.</i></p><p class="no-margin"></p>
</li><li><p class="no-margin"><i>Make sure both your source (StoreHub) and target (SQL) databases have matching item codes for successful imports.</i> </p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Install the Program</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Run the downloaded installer and follow the on-screen instructions.</p></li></ul><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Configure the Program</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Launch the SQL SLPH Import Program.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Set up the source and target SQL databases.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Notes:</i></p><ul><li><p class="no-margin"><i>Make sure the correct customer account is mapped — this is where your StoreHub sales will be recorded.</i></p><p class="no-margin"></p>
<ul><li><p class="no-margin"><i>In SQL, all sales transactions must be linked to a Debtor (Customer) account.</i></p><p class="no-margin"></p>
</li><li><p class="no-margin"><i>You either:</i></p><p class="no-margin"></p>
<ul><li><p class="no-margin"><i>Use an existing customer (e.g. “Retail Sales” or “Cash Customer”), or</i></p><p class="no-margin"></p>
</li><li><p class="no-margin"><i>Create a new one like "Walk-in", commonly used for general walk-in sales.</i></p></li></ul></li></ul></li></ul></div><p class="no-margin"></p>
<p class="no-margin">4. Ready for Import</p><p class="no-margin"></p>
<ul><li><p class="no-margin">After configuration, the program will be ready to import exported sales data into SQL Accounting.</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h2 id="h_d2fb891aff"><b>Step 2: Setup in StoreHub BackOffice </b></h2><p class="no-margin"></p>
<p class="no-margin">1. Find or Create Your Customer Code in SQL </p><p class="no-margin"></p>
<ul><li><p class="no-margin">In SQL, all transactions must be linked to a Debtor (Customer) account. You can either use an existing account like “Retail Sales” or create a new one named "Walk-in", commonly used for general sales.</p></li></ul><ul><li><p class="no-margin">In your SQL software, go to 'Customer' and select 'Maintain Customer'.</p></li></ul><ul><li><p class="no-margin">Copy the Customer Code.</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1682443104/41dc604aacb54408786c8ed43259/CleanShot+2025-08-22+at+14_48_03.png?expires=1779472800&amp;signature=9a69cf46c9219ac271601caaca48be9a56acbec0fdf647ab19d54ddf5d052f52&amp;req=dSYvFM16noBfXfMW3nq%2Bga%2Byix8z4MW5oySI%2Bom4wz7SP5%2FyziHL3c%2BhDa3Z%0AgRgCjIYhs46g8suAhi1mOu95DM0%3D%0A" width="796" height="482" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>2. Paste the Customer Code into StoreHub</b> </p><p class="no-margin"></p>
<ul><li><p class="no-margin">In your StoreHub BackOffice, go to 'Settings'. Click on 'Add-Ons' and then go to 'SQL'.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1682397635/f07e1c7cc121324565d43772b6b2/asynccode?expires=1779472800&amp;signature=81693c82223d12e20900971151c20cdb0bc8434ca4d9d27b6142fcde55fdc852&amp;req=dSYvFMp3modcXPMW3nq%2BgT961IuUa%2FIRwMmh5UfiefBCX53eqA32MviKSTIG%0A8dPpzEzpmCxcpOKdORLmS6puB7g%3D%0A" width="1910" height="969" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<ul><li><p class="no-margin">Paste the Debtor Code you copied from SQL into the 'Customer Account' field on the SQL Add-On settings page in BackOffice.</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1682397839/fb12d8601a82cf4937776de3c355/asynccode?expires=1779472800&amp;signature=f6cb9c14cbf62d61dbd8d4c14b8f4686bf0c65abc8c0a4c2201f2dcfacb26654&amp;req=dSYvFMp3molcUPMW3nq%2Bgeu6pI%2F2lU%2Fqp8B7BLX4lPn%2BdJC416qGAkwp%2FKQl%0A1RJOGpONZwm%2F8sMdMJ2WB%2F%2BBIzI%3D%0A" width="1908" height="968" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">This tells StoreHub where to post your sales data.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_4683b9421c"><b>Step 3: Export Sales Data from StoreHub</b></h2><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to Settings. Click on Add-Ons and then go to SQL.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402773/d88a18910cef14c8e85684e0be76/asynccode?expires=1779472800&amp;signature=fd2f4d0ef384eebeedffdc218eaf2a30298c113172e5529962225e073f533995&amp;req=dSQvEc1%2Bn4ZYWvMW3nq%2Bgao7G5kM5SnR5HCp5qDEfk24qHpMdedwu8i0zwIv%0A3SXvOOK%2FOvnSRaOUGS4zIwjuhvY%3D%0A" width="1910" height="969" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Select your store and date range.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402747/65cf95d890793a62eb4549120d87/asynccode?expires=1779472800&amp;signature=c03b79d3cd59cc7d6d927d51448660a2ec6e2545528e71ccf58759422662051e&amp;req=dSQvEc1%2Bn4ZbXvMW3nq%2BgTjedlaig3GtyIDIx8%2BZG09AVXwpFgBMwtm5qxDe%0AZOuqWFoCiwLAt1VpxSi8SvqRhxs%3D%0A" width="1909" height="969" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402774/90d2326f61cd1723c7b66d66d0cf/asynccode?expires=1779472800&amp;signature=0e62c728e5b3fbdc74ae46ebea91a431ca702ac6ea3950d0cf29d45103bad71e&amp;req=dSQvEc1%2Bn4ZYXfMW3nq%2BgWgSnkUkUiVj6qpKTU0Ti0cPL8MJHDkAkeEMYtzF%0AV50bEn40PrFHavcpocI820xH8yU%3D%0A" width="1908" height="968" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Click Export. A .csv file will be downloaded to your computer.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402766/506ffa60fc0de33541c34e2e417e/asynccode?expires=1779472800&amp;signature=ae19a02e2e19d77bd1d2742becf9afafeae827a4a3e48f0b257116989a2e372c&amp;req=dSQvEc1%2Bn4ZZX%2FMW3nq%2BgZtBxzxPoWG6qVvgRTEwomHxKCBtLsWdmq1Ig5gn%0AqyeFPnzPwEZBtNhJMiE2ugWPS5w%3D%0A" width="1906" height="968" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_9e24cda383"><b>Step 4: Import Data into SQL Accounting</b></h2><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">1. Open SQL Accounting Software.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Go to File &gt; Run &gt; SQL Acc XLS &amp; MDB Import.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402764/2f47970e83d4a78cd0d6beac3d34/asynccode?expires=1779472800&amp;signature=53408790105e88965996afb3a66778f556c953e6300197cb0e251d64b2d989d4&amp;req=dSQvEc1%2Bn4ZZXfMW3nq%2BgbsFApclgGxnvRwz2%2Bv%2BLjEEUNII%2F9icl5X2XECQ%0A1fBTKX%2BngTczuhA4ZKaOeuVPmqM%3D%0A" width="1370" height="820" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><i>What This Step Is For</i></p><ul><li><p class="no-margin"><i>Purpose:</i></p><ul><li><p class="no-margin"><i>To import sales transaction data from StoreHub or other external sources into SQL Accounting.</i><br>​</p></li></ul></li><li><p class="no-margin"><i>Typical Use Cases:</i></p><ul><li><p class="no-margin"><i>Migrating from another platform (e.g. StoreHub).</i></p></li><li><p class="no-margin"><i>Bulk uploading during setup.</i></p></li><li><p class="no-margin"><i>Updating customer, item, or transaction data.</i></p></li></ul></li></ul></div><p class="no-margin"></p>
<p class="no-margin">3. On the top menu, click Sales, then select 4. Invoice.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402768/84dcaf8395de7c8f4876fafc1ab7/asynccode?expires=1779472800&amp;signature=7c076df05f3ee5645bf91e0dfcebfe865607fc670fcd59e6693ffe9eea594ab8&amp;req=dSQvEc1%2Bn4ZZUfMW3nq%2BgUHf0BLBrxSTW%2FZruaVOpWG4nWyb3SeCCwtAFC3U%0Abv5NGuLO6xRHmsH2VaI30CN5eyE%3D%0A" width="1458" height="794" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Click the dropdown next to Get File... (top right) and select Get File 2...</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402778/512a76dfde019dc71b55c1065fc8/asynccode?expires=1779472800&amp;signature=d84bb0cece606a9c70a7fd9fb11a72ad8f50aceeacf0b96f34901c780711992c&amp;req=dSQvEc1%2Bn4ZYUfMW3nq%2BgWVeDUU15SPzUlGK%2Bzd9Mioy9tBi0%2FYW2dZJUkeg%0AzyZ%2BCpWIexkZZhWe7W7EGlHDOFI%3D%0A" width="1652" height="748" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. A pop-up will appear — change the delimiter from a comma (,) to a semi-colon (;).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402776/45999844713baaa615022b4a0e85/asynccode?expires=1779472800&amp;signature=fb3f7537973d70200715dea75337fb4d4f80c4db652bbfe21c89431d2533e574&amp;req=dSQvEc1%2Bn4ZYX%2FMW3nq%2BgVTbY4RRtiBCBJX75Qb6wabO5zyzGlz2G1IEl8gk%0A5rMV5kBPkC09ttXqbMYBom2adaI%3D%0A" width="1592" height="850" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">6. Choose the .csv file you exported from StoreHub.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note:</i></p><ul><li><p class="no-margin"><i>Filter by file type .csv to find it faster.</i></p></li></ul></div><p class="no-margin">​</p><p class="no-margin"></p>
<p class="no-margin">7. Drag TAX from SourceField to MappedField at the bottom right.</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Match it with the TargetField labeled TAX.</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402769/3729eb04d4bb702e626dfcb608ea/asynccode?expires=1779472800&amp;signature=a227385d7f6824308022d573f7b655b87c97d71fd1a42c961730196e6316f0ea&amp;req=dSQvEc1%2Bn4ZZUPMW3nq%2BgQSD9MBIBA89YntRivI7%2FyXtsJk6hKc3FeAH7%2FHk%0AVneNetMzaxDPIY3SpM0dH3Wc6aA%3D%0A" width="1544" height="674" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">8. Click 3. Verify.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487417630/3689a736d4b86f3df37d1b164ee2/asynccode?expires=1779472800&amp;signature=976fd30c945d3ea7243d50098a625115420fd295117d46ddc45f9928d29131c0&amp;req=dSQvEc1%2FmodcWfMW3nq%2BgWYOhdtd%2FhHoEDNJFYM3vVacMNMhKnOfuhzd9dr3%0AeKEb5Tf9br5IzJKk7uL0Rs7FtTc%3D%0A" width="1612" height="712" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">If the data is correct, you’ll see “Ok” under Status.</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402752/e89f6fa821d1ccfd62b626b21e9a/asynccode?expires=1779472800&amp;signature=d536783f82e55ac6f5b65cf1b7743533a15510520d3afe0c47a7a66d3fe8be25&amp;req=dSQvEc1%2Bn4ZaW%2FMW3nq%2BgWNM9X8M5lw7qEhi386yNH140t1njioHaf%2F%2BeMU4%0A8ZmGtyVfiKWAJVSEU6lmhLHnaJk%3D%0A" width="1544" height="680" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">9. Click Post to A/C to upload the sales data to your accounting system.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1487402782/adc32011e079e4121182d991df8c/asynccode?expires=1779472800&amp;signature=085426c4622480530ad7e7dccfc9f38218d489f846b29d38a2852ef769efd7f8&amp;req=dSQvEc1%2Bn4ZXW%2FMW3nq%2BgQiY8bU1s6CGo2LUQ8EfJbAQsRDsdwaov4j6ukLd%0Az6kEcgt8Dzcn7eiLrJWti16Z380%3D%0A" width="1610" height="710" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_e8c8656ea0" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_fe676a87b2">If you would like to integrate other accounting applications with your StoreHub BackOffice, read this <a href="https://care.storehub.com/en/articles/5727092" target="_blank" class="intercom-content-link">article</a> to learn how to enable Xero.</h3><p class="no-margin"></p>
```
