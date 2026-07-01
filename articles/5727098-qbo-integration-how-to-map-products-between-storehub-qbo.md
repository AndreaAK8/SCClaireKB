# QBO Integration: How to Map Products between StoreHub & QBO

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727098` |
| Public URL | https://care.storehub.com/en/articles/5727098-qbo-integration-how-to-map-products-between-storehub-qbo |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:29 UTC |
| Last updated in Intercom | 2026-03-13 03:53 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **30** |
| Share of all FIN citations | 0.09% |
| Resolution rate (FIN resolved on own) | **46.7%** |
| Routing rate (FIN routed to human) | 40.0% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 14 |
| Routed count | 12 |
| Abandoned count | 0 |
| Rated by customer | 2 convs |
| Average rating | 5.00 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 2 |
| Avg FIN messages per conv | 10.5 |
| Avg customer messages per conv | 11.7 |
| First cited | 2025-12-03 15:07 UTC |
| Last cited | 2026-05-15 07:31 UTC |

## Description

How to import and export unmatched products for QuickBooks Online integration.

## Body

```html
<h1 id="h_5cd3faabd8"></h1><h1 id="h_994e66dc40"><b>What You Will Learn In This Guide</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Part 3 to guide you through setting up the StoreHub and QuickBooks Online (QBO) integration:</p></li></ul><p class="no-margin"></p>
<p class="no-margin">Part 1: <a href="https://care.storehub.com/en/articles/5727094-qbo-integration-how-to-enable" target="_blank" class="intercom-content-link">Enable the StoreHub and QuickBooks Online Integration</a><br>Part 2: <a href="https://care.storehub.com/en/articles/5727096-qbo-integration-how-to-enable-mappings" target="_blank" class="intercom-content-link">Enable Mappings between StoreHub and QuickBooks Online</a></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_4bb10d5a11"><b>Important Note</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">If you see an error message that says <b>"Found unmatched products(s)"</b>, you will need to export the unmatched products from StoreHub, then import that product list into QBO. You will need to repeat this simple process each time you add new products to StoreHub, to ensure that StoreHub and QBO have the same list of products.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_11a16c4311"><b>How to Export Unmatched Products from your BackOffice</b></h1><p class="no-margin"></p>
<p class="no-margin">1. Click Export Unmatched Products.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/935574635/0f66f203be323e8df9310ad1/image.png?expires=1779408000&amp;signature=43cb6c323b80b30716939af704f370a67eb0aa55bbd1d44782047e65aa75e820&amp;req=fSMiE856m4JaFb4V1XW4gYz8fYJRK9VDgtAOgUvZXcI9xXOWT2PybRRRLyND%0A1VuOjPTvkGMzsmWzMikH1cXMdA%3D%3D%0A" width="1085" height="852" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. Save the file somewhere you can remember. </p><p class="no-margin"></p>
<p class="no-margin">Your exported CSV file should look something like this:</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/569652729/4bcfa3adebaa560371c107fb/image.png?expires=1779408000&amp;signature=2b440fda892d1c30c555d3b6ab9f3502a38e1e25411f5732aecbeb62ab10ad46&amp;req=cSYuEMx8moNWFb4V1XW4gU9iXVI0NLA2%2BkPVyjXSNqlvmddQqJpLyapXYtqN%0AuvyAe65fgPLMkoj58HBbnhaG4Q%3D%3D%0A" width="1728" height="556" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: Please do not edit the CSV file.</i></p></div><p class="no-margin"></p>
<p class="no-margin">Now that we have exported the unmatched products, it’s time to import the list into QBO.</p><p class="no-margin"></p>
<p class="no-margin">Important: Before importing, please change your date format in QBO to be compatible with StoreHub’s format:</p><p class="no-margin"></p>
<p class="no-margin">1. At your QBO account, click the gear icon (Settings) click on Company Settings.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/569653157/07999a33bd5ea1ff1065b525/image.png?expires=1779408000&amp;signature=567cdd97272825efc0df1d57a08f56facab154d993aac71825f56f7ca0ed2f00&amp;req=cSYuEMx9nIRYFb4V1XW4gaVMb4M7ngQ%2B1ayMtUG8q4%2BrP5iesnh1limHwtX2%0AtTNLdXb1KlupE62ttjLlVRM8pg%3D%3D%0A" width="1724" height="784" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. Select the Advanced tab, then change the date format to dd/MM/yyyy.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/569653602/41007824d36651afcbbc1a9e/image.png?expires=1779408000&amp;signature=8bef973e5aee9228079def65700a9585dfc9fde80c6079da284972399567d09a&amp;req=cSYuEMx9m4FdFb4V1XW4gQ3cc63VS5fWO4%2F5VfrSzUi1VDBTOkPoJP3AqzdG%0AE1wLu%2BhA1Xq3bTL4R2pGz8Ylrw%3D%3D%0A" width="1488" height="840" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_5cd3faabd8" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><p class="no-margin"></p>
<hr><h1 id="h_e0a23cf868"><br><b>How to Import Unmatched Product/Services to QBO</b></h1><p class="no-margin"></p>
<p class="no-margin">1. Head over to QBO’s web page and click on the gear icon on the right top corner.</p><p class="no-margin"></p>
<p class="no-margin">2. Select Import Data from Tools.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/569654046/8c1ab8438406d8a9bf4f913c/image.png?expires=1779408000&amp;signature=2bac7206b1deac18b766fa48e8aa0cf03e03115697659eac4b1b0bfa31fb999d&amp;req=cSYuEMx6nYVZFb4V1XW4gUMQr0bWFN1%2ByYBg3ay612SDAU%2BPexvaNlK%2FS4bi%0A41hxuDJIBpSt%2FvFQQl8eWk5jXw%3D%3D%0A" width="1560" height="718" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">3. Select Products and Services.</p><p class="no-margin"></p>
<p class="no-margin">4. Click on Choose file to select the previously exported CSV file.</p><p class="no-margin"></p>
<p class="no-margin">5. Click Next.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/569654711/3a9f12bdb3647bbb39b9fd6f/image.png?expires=1779408000&amp;signature=e77d8255cd731f8a4c3cb71392e5909ea11841358adc2cebf492f27d93e025b7&amp;req=cSYuEMx6moBeFb4V1XW4gSxBUidosMYA0mumK%2FPvrUDspIgXc6%2BvWZ6PSAm1%0A%2FzrW5RkItvbuyMc%2Fs%2BFHAKo83A%3D%3D%0A" width="1640" height="968" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">6. After the file has been uploaded and imported into QBO, you should see a page like this loaded in the browser. </p><p class="no-margin"></p>
<p class="no-margin">After reviewing the fields, click Next.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/570587465/67186e7fb5841f9d2ebcc36f/image.png?expires=1779408000&amp;signature=81c6a1ff1ea2125eb4ff0f8b4ad20f1441b954ed7aca044b4e382d543fef9a49&amp;req=cScnE8F5mYdaFb4V1XW4gXvuL%2FcMrmVsJyO8byv%2FrrW8Z%2FrS9aYkAcizu6xN%0A%2FX4knl7N0N2sD4Fq8EKnMKhIyQ%3D%3D%0A" width="1170" height="834" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">7. A page will then load with all the products and services. </p><p class="no-margin"></p>
<p class="no-margin">Review it again and click Import.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/570587876/fd15bf4bbb211495ddf3251f/image.png?expires=1779408000&amp;signature=539b4b06259431a070135984dd053c0554bf9cb659ccabae2b61891776c55492&amp;req=cScnE8F5lYZZFb4V1XW4gYUmSQwG9RK8NC7Ajio3G0JoHH6xU1NiUJVCGMAG%0ANzPfK5CPgXcNFJJ63mMaYYhq3Q%3D%3D%0A" width="1518" height="712" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">Once it’s imported, QBO will re-direct you back to the StoreHub BackOffice. </p><p class="no-margin"></p>
<p class="no-margin">You will notice that the status will be "Running". That should be it! <br>​<br>If all the steps have been followed correctly, your StoreHub account will be safely connected to QuickBooks Online.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/955759056/ecf1dcf20de29e5c54292ff5/image.png?expires=1779408000&amp;signature=cc3aa3efaf304571263b0ce2e79def992c16ca935704ea642cf168d5186c3d73&amp;req=fSUiEcx3nYRZFb4V1XW4gdl20VdUMU8bjhy31%2FkhkCS3iWH2SMhLPdG7iFm4%0ARhp9rHqq0YekWNWpSz6PgOFlSw%3D%3D%0A" width="706" height="524" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_5cd3faabd8" target="_blank" class="intercom-content-link">(Back to top) </a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_ccfd97bf91">Keen to learn more about QBO integrations? Find out more here on how to enable QBO integration on this <a href="https://care.storehub.com/en/articles/5727094" target="_blank" class="intercom-content-link">article</a>.</h3><p class="no-margin"><br>​</p>
```
