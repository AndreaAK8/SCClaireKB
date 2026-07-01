# POS Troubleshooting: How to Establish Connection with StoreHub Server for Register 12c

## Article metadata

| Field | Value |
|---|---|
| Article ID | `9710098` |
| Public URL | https://care.storehub.com/en/articles/9710098-pos-troubleshooting-how-to-establish-connection-with-storehub-server-for-register-12c |
| State | **published** |
| Locale | en |
| Created in Intercom | 2024-08-07 02:36 UTC |
| Last updated in Intercom | 2026-03-11 05:51 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **4** |
| Share of all FIN citations | 0.01% |
| Resolution rate (FIN resolved on own) | **25.0%** |
| Routing rate (FIN routed to human) | 50.0% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 1 |
| Routed count | 2 |
| Abandoned count | 0 |
| Rated by customer | 0 convs |
| Average rating | — / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 0 |
| Avg FIN messages per conv | 9.8 |
| Avg customer messages per conv | 12.0 |
| First cited | 2026-03-12 05:43 UTC |
| Last cited | 2026-05-13 04:51 UTC |

## Description

Learn how to establish connection with Register 12c

## Body

```html
<h1 id="h_10b8b5883e"><b>What You Will Learn In This Guide</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">How to establish network on the Register 12c with Storehub Server.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_cfd8608b8f"><b>Guide</b></h1><p class="no-margin"></p>
<p class="no-margin">1. On your Register 12c, download the electronic certification from this <a href="https://letsencrypt.org/certs/isrgrootx1.pem" target="_blank" class="intercom-content-link">link</a>. </p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137251497/66adfd303aa1cb09d994d335/image.png?expires=1779408000&amp;signature=3b2fcd356fb82d7ba89a2cf478abb551527cb1c4d00a6c34c76c03d0c45fa995&amp;req=dSEkEct7nIVWXvMW3nq%2BgaGO8jjwto6hgZaGG61OQh8uimToCmb8M58kIyOo%0AJWDc%2BmPRwhGwlTUqulU8IRxVvew%3D%0A" width="916" height="279" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. After the file is downloaded, on you Register 12, go to Settings and look for Security. </p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137252539/133b3857d0f7c46c53a110af/image.png?expires=1779408000&amp;signature=8e1f695ff600cdb0eb9441aacb835e9a3e424589af6e897dd17d1925acad2d93&amp;req=dSEkEct7n4RcUPMW3nq%2BgSa0q6TululheqfPrMwlgs%2FAYyuap2R%2BGD%2BD%2FZHM%0A2%2Byi0KrKAT%2BE4cqyK0GjCdLym28%3D%0A" width="1333" height="637" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap on Screen Lock.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137253251/d93f2618e8e6168d5c669a30/image.png?expires=1779408000&amp;signature=af1c06a280d747235e73212b577dbe7267123152137d95e9343470af1ff7e961&amp;req=dSEkEct7noNaWPMW3nq%2BgftPlJyC3r7FDMTYe1sUPVhB%2F5zUB%2B2tcLHJKvnn%0AA0N2D5rW4eyWYlf50bI1hJC4HXU%3D%0A" width="935" height="621" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: If you have already set a Screen Lock, skip to Step 7 for further instructions.</i></p></div><p class="no-margin"></p>
<p class="no-margin">4. Select PIN and set to 0000</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137253986/63084bacefa4718f7ade9b47/image.png?expires=1779408000&amp;signature=deef6f8e2b97c06eb30e7737c52ac557566058359e66d98c88c3d7c06bc4366a&amp;req=dSEkEct7nohXX%2FMW3nq%2BgRcdMG7Aqg2ux7QJU5XaC%2BS9z0LfbDlN4RFU1ww%2B%0ANDdQh1NkN1LRxmUF1JH9uj2mLhg%3D%0A" width="1025" height="530" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137254430/2255dfad8b35ba8a79737b91/image.png?expires=1779408000&amp;signature=7e0c9a2ef7edfb9db20bb27cc2e198975c454e41311d8c5582329baa2ef76723&amp;req=dSEkEct7mYVcWfMW3nq%2BgRRIHWL76XH%2BM2Tgt%2BL3r4KcTLQ30ZlsdAPdp92q%0AgaIfL0y0wZX6ocFPg5j4aoZat6k%3D%0A" width="813" height="598" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">5. Ignore the message about notification settings, then tap Back.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137255144/4af9ab618db5c7ba98fbba45/image.png?expires=1779408000&amp;signature=b5d63e772fbc093a588a3182dc61c98d6258ff408bc2cc61e561ba3849340c01&amp;req=dSEkEct7mIBbXfMW3nq%2BgZRCFnOlYL2GBgaez5ThwEue8ChE%2FHZWUybQJvwD%0AhgPHNsy5OreR910JO%2BBK%2BmnJjF0%3D%0A" width="807" height="629" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">6. On the security page, tap on Install from SD card. </p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137255591/be5983093230111e81f410d8/image.png?expires=1779408000&amp;signature=ba8e762e50c86596f5e1be53414077df7a06cfbeca7e44cbddb4cdae1d80fa5c&amp;req=dSEkEct7mIRWWPMW3nq%2BgfKt80eanfyttLsL9dKzutYlofQcJ2mF8KoTOovX%0ARp1XQ1wnWOnZg5yRPFRLpa8AJv4%3D%0A" width="607" height="611" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">7. Select the 'isrgrootx1.pem' you downloaded from step 1.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137256476/593268aa3b0b67528bbddafd/image.png?expires=1779408000&amp;signature=89da368cae98d31607f328d1a55029a0855e42b7b02bc0691a71aea2494ec6f8&amp;req=dSEkEct7m4VYX%2FMW3nq%2BgRhcEzDfpgwfK0iYRUDycxlVYYniXpaPVL3AHSq1%0AZzPSLF8PddUEVeNu5803cyKwlIk%3D%0A" width="1408" height="540" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">8. A pop up will appear, key in storehub in the Certificate name. </p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/1137256995/e8b160e9cf19b94732a6317a/image.png?expires=1779408000&amp;signature=9569d7e1dd930c1784666c88fca421cf2705e25155bd7786f88f3689aec915a8&amp;req=dSEkEct7m4hWXPMW3nq%2BgaKTdMMSAtXk6p3OZruZU8nBRBQqWYhoBTSVgJkh%0ANEvzfTAHeHtepgUUseQhTv4D0i4%3D%0A" width="840" height="411" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: You may remove the Screen lock by going to Settings, look for Screen lock, tap on Pin and re-enter the same PIN (0000).</i></p></div><p class="no-margin"></p>
<p class="no-margin">Upon successful download, a message will appear stating StoreHub is installed. After completing these steps, the device will now accept the StoreHub domain and continue to work with the StoreHub POS app.</p><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_cfd8608b8f" target="_blank" class="intercom-content-link">(Back to Top)</a></i></p>
```
