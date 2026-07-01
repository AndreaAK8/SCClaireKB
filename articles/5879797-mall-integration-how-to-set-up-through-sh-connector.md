# Mall Integration: How to Set Up through SH Connector

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5879797` |
| Public URL | https://care.storehub.com/en/articles/5879797-mall-integration-how-to-set-up-through-sh-connector |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-01-12 10:02 UTC |
| Last updated in Intercom | 2026-03-13 03:57 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **74** |
| Share of all FIN citations | 0.23% |
| Resolution rate (FIN resolved on own) | **50.0%** |
| Routing rate (FIN routed to human) | 41.9% |
| Abandon rate (customer abandoned) | 1.4% |
| Resolved count | 37 |
| Routed count | 31 |
| Abandoned count | 1 |
| Rated by customer | 2 convs |
| Average rating | 4.50 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 2 |
| Avg FIN messages per conv | 11.7 |
| Avg customer messages per conv | 11.2 |
| First cited | 2025-11-22 03:47 UTC |
| Last cited | 2026-05-12 03:19 UTC |

## Description

Setup SH Connector app to integrate your sales information.

## Body

```html
<h1 id="h_8ef2e62b37"><b>What You Will Learn in This Guide</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">How to set up SH Connector to send daily sales information to mall management.</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_c97c5d16d6"><b>What Malls are Supported?</b></h1><p class="no-margin"><br>Refer to this list to ensure the mall you are operating in is supported:</p><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5761912-malaysia-mall-integration" target="_blank" class="intercom-content-link">Malaysia</a></p></li><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5762583" target="_blank" class="intercom-content-link">Philippines and Singapore</a></p></li></ul><p class="no-margin"></p>
<hr><h1 id="h_c66c8206e0"><br><b>Requirements for Integration</b></h1><p class="no-margin"></p>
<p class="no-margin">Refer to this list below for the necessary tools and information to have a smooth experience for mall integration:</p><p class="no-margin"></p>
<ol><li><p class="no-margin">FTP username and password to be provided by the mall. </p></li></ol><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_4a5fa496e8"><b>Setup SH Connector App</b></h1><p class="no-margin"></p>
<h2 id="h_22483e21a6"><b>iPad </b><br>​</h2><p class="no-margin">1. On your iPad, go to Settings, then tap WiFi <br>​</p><p class="no-margin">2.<b> </b>Connect to any Wifi.</p><p class="no-margin"></p>
<p class="no-margin">3. Head on over to the app store once you are connected.</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/597267451/d0cc22a751674c8bbd3150fa/image.png?expires=1779408000&amp;signature=91ab5febb1927a5acf1dc194b3c545bc187db3388a65c682d935da993f2a964f&amp;req=cSkgFM95mYReFb4V1XW4gdGX6bDedKkvsYeGlJ1H2jDT0I9Xwx7xKEXR30jb%0AVmGwSnANa1cQ%2B3syKXusL9Towg%3D%3D%0A" width="1444" height="1082" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">4. In the app store, head to the search function and type SH Connector/select <a href="https://itunes.apple.com/us/app/sh-connector/id1437778209" target="_blank" class="intercom-content-link">App Store</a>  to download directly. </p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/597268334/2eb3d86bb1eed6ee60c3f250/image.png?expires=1779408000&amp;signature=d067807950e101b223920496a08f2aa09f3702c5ac8f64bec39684cb0f6b913a&amp;req=cSkgFM92noJbFb4V1XW4gXXhJ%2BxqsVjWW%2BqWKggcj%2BF6r4BYTKqXdTdLoo7N%0AOaJoO9FGot3SChD11PmpAfp74Q%3D%3D%0A" width="1444" height="1086" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Find the SH Connector app and download it; open it once it has been installed.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/570643992/5dd25e2a9252acf15146eb19/image.png?expires=1779408000&amp;signature=a9eddf7d5c0d49905ff576e638a4b2679c1396a141a3efb0adb026eb0af56ac6&amp;req=cScnEM19lIhdFb4V1XW4gTsvmlTmAabjY6YSpchIKZImitWKHFaUCvqFKAj0%0AqbU8EN7%2B%2BWZYPDEJ%2BXt5pI1VKA%3D%3D%0A" width="414" height="432" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">6. Once opened, type in:</p><ul><li><p class="no-margin">Your StoreHub URL name</p></li><li><p class="no-margin">Email used to register your StoreHub account</p></li><li><p class="no-margin">Password used to register your StoreHub account</p></li></ul><p class="no-margin"></p>
<p class="no-margin">And click Activate.</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/570644080/bbfe93f2d5d833a70eccb32b/image.png?expires=1779408000&amp;signature=4496257662ee8824af261da733596d08a69894465559e4fdc24a2cf47a524abf&amp;req=cScnEM16nYlfFb4V1XW4gelexxBWmtrQefPu1Ty1E6Swdm8ndInbHV%2FGGm6n%0Aw4IFYfOBgnl%2BGP1J9%2FJHwsi9yQ%3D%3D%0A" width="1786" height="1068" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">7. Once you have activated the app, fill out the following details:</p><ol><li><p class="no-margin">Your store name</p></li><li><p class="no-margin">The name of your mall</p></li><li><p class="no-margin">If the FTP IP address is not auto-filled, fill in the address <b>provided by the mall</b></p></li><li><p class="no-margin">The FTP username <b>provided by the mall</b></p></li><li><p class="no-margin">The FTP password <b>provided by the mall</b></p></li><li><p class="no-margin">Your machine/tenant number <b>provided by the mall</b></p></li><li><p class="no-margin">Again, your tenant number <b>provided by the mall</b></p></li><li><p class="no-margin">Test &amp; Save Connection</p></li></ol><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: If do not have your connection details, you will first need to send your sales file to the mall you are integrating with.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>Contact the mall's representatives for details on how to do so; </i>the information you receive from the mall will be used later:</p></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/570646068/0ac07eb985ce846c1490796e/image.png?expires=1779408000&amp;signature=a09db1f60363882ba5d3643b4f0c04bcb5b87062b56e4e3efbd9007be162dce0&amp;req=cScnEM14nYdXFb4V1XW4gXpJiHsWgbsG3dKLGdriTdvE95RQ0%2BzlRlNumrUM%0A%2BB13rcjcaZ19WfN1otm%2FRXrarQ%3D%3D%0A" width="400" height="456" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ca737d420d"><b>Android</b></h2><p class="no-margin"></p>
<p class="no-margin">1. On your Android device, go to Settings, then tap WiFi. <br>​</p><p class="no-margin">2.<b> </b>Connect to any accessible WiFi.</p><p class="no-margin"></p>
<p class="no-margin">3. Download the Android SH Connector app V.1.0 from: </p><ul><li><p class="no-margin">The <a href="https://drive.google.com/file/d/12ARKdVAGXwbJLTIdlHk_8RoxxkCPh3EF/view" target="_blank" class="intercom-content-link">link (APK)</a> provided by StoreHub's Product team.</p></li><li><p class="no-margin">Google Play Store / App Store</p></li></ul><p class="no-margin"></p>
<p class="no-margin">4. Once the app has been downloaded, you can proceed to login with your Company Domain, email and password details. </p><p class="no-margin"></p>
<p class="no-margin"><b> </b>Once opened, type in:</p><ul><li><p class="no-margin">Your StoreHub URL name</p></li><li><p class="no-margin">Email used to register your StoreHub account</p></li><li><p class="no-margin">Password used to register your StoreHub account</p></li></ul><p class="no-margin"></p>
<p class="no-margin">And click Activate.</p><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/570644080/bbfe93f2d5d833a70eccb32b/image.png?expires=1779408000&amp;signature=4496257662ee8824af261da733596d08a69894465559e4fdc24a2cf47a524abf&amp;req=cScnEM16nYlfFb4V1XW4gelexxBWmtrQefPu1Ty1E6Swdm8ndInbHV%2FGGm6n%0Aw4IFYfOBgnl%2BGP1J9%2FJHwsi9yQ%3D%3D%0A" width="1786" height="1068" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">5. Once you have activated the app, fill out the following details:</p><ol><li><p class="no-margin">Your store name</p></li><li><p class="no-margin">The name of your mall</p></li><li><p class="no-margin">If the FTP IP address is not auto-filled, fill in the address <b>provided by the mall</b></p></li><li><p class="no-margin">The FTP username <b>provided by the mall</b></p></li><li><p class="no-margin">The FTP password <b>provided by the mall</b></p></li><li><p class="no-margin">Your machine/tenant number <b>provided by the mall</b></p></li><li><p class="no-margin">Again, your tenant number <b>provided by the mall</b></p></li><li><p class="no-margin">Test &amp; Save Connection</p></li></ol><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: If do not have your connection details, you will first need to send your sales file to the mall you are integrating with.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>Contact the mall's representatives for details on how to do so; </i>the information you receive from the mall will be used later:</p></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/699393055/99954517ef3230566781ca7b/image.png?expires=1779408000&amp;signature=180620d11bbe2f221017107af180ee3952e51291045d733249465c3686530e37&amp;req=cikuFcB9nYRaFb4V1XW4gX12EF%2FfEm%2BEsGQeflo1qE1JHcagQfS7OzY4NFp%2B%0A70dIl7%2F5NroFioQRVs13PPoGTw%3D%3D%0A" width="1220" height="684" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_8ef2e62b37" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><hr><p class="no-margin"></p>
<h3 id="h_d84946697e"><b>Check out this <a href="https://care.storehub.com/en/articles/5726965-sh-connector-submitting-sales" target="_blank" class="intercom-content-link">article</a> to learn on how to submit sales to mall. </b></h3><p class="no-margin"></p>
<p class="no-margin"><br>​</p>
```
