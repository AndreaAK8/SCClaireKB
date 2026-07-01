# How to Connect Webstore to Facebook and Marketing Tools

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727027` |
| Public URL | https://care.storehub.com/en/articles/5727027-how-to-connect-webstore-to-facebook-and-marketing-tools |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:28 UTC |
| Last updated in Intercom | 2026-05-11 10:47 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **4** |
| Share of all FIN citations | 0.01% |
| Resolution rate (FIN resolved on own) | **50.0%** |
| Routing rate (FIN routed to human) | 0.0% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 2 |
| Routed count | 0 |
| Abandoned count | 0 |
| Rated by customer | 1 convs |
| Average rating | 5.00 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 1 |
| Avg FIN messages per conv | 9.3 |
| Avg customer messages per conv | 4.5 |
| First cited | 2025-12-27 02:56 UTC |
| Last cited | 2026-05-17 03:02 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants who use Meta for acquisition and want domain verification, catalogue sync, Pixel tracking, and Facebook Chat aligned with their Webstore.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_f0fe87b1f0"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030436/bf3dd65380ea028c777243323818/image.png?expires=1779472800&amp;signature=81f9080c8caf99b3aa12f7254dc71cd95db7ba1bcee007e9cea3817ea5b43f68&amp;req=diMgFcl9nYVcX%2FMW3nq%2BgaIHQzUVxHs1rgKMWZGjyHATO8MtaffaP7isWoME%0A8xlNcF09wcsI6TSAx4j7BmfIiBA%3D%0A" width="663" height="412" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This guide walks through Facebook Business Manager domain verification using the meta tag in BackOffice, preparing a Facebook catalogue and Shop that points buyers to your Webstore, adding the Facebook Pixel ID in BackOffice tracking, and turning on Facebook Chat with URL whitelisting.</p><p class="no-margin"></p>
<p class="no-margin">Apple's privacy settings (iOS 14 and newer) may reduce how many conversions Facebook can track for iPhone users. Verifying your domain helps Meta keep tracking working for as many users as possible.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_0dd750a8c6"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Your Webstore is published and your Catalogue and storefront content are in good shape.</p></li></ul><ul><li><p class="no-margin">You can sign in to Facebook Business Manager and the Facebook Page tied to your business.</p></li></ul><ul><li><p class="no-margin">You can open BackOffice paths under 'Online Orders' and 'Webstore'.</p></li></ul><ul><li><p class="no-margin">You have admin access to edit catalogues, pixels, and domain settings in Meta.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5082ce5a5b"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_05d39c4b27"><b>Verify Your Domain in Facebook Business Manager</b></h2><p class="no-margin"></p>
<p class="no-margin">Verifying the domain ties your StoreHub-hosted site to your Facebook assets for ads and catalogue workflows.</p><p class="no-margin"></p>
<p class="no-margin">1. In Facebook Business Manager, start domain verification for the same hostname customers use for Webstore or Beep. Use Meta’s documentation or onboarding video for the full Business Manager layout if screens differ from your account.</p><p class="no-margin"></p>
<p class="no-margin">2. After you add the domain, open the verification method and choose meta tag verification.</p><p class="no-margin"></p>
<p class="no-margin">3. Copy the full meta tag. It looks like a line of HTML with <code>facebook-domain-verification</code> and a content value. Copy the alphanumeric token from Meta’s screen (do not copy example text from help articles).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030439/993800a8a3b320878a29ded9f999/CleanShot%2B2026-05-11%2Bat%2B14_33_36-402x.png?expires=1779472800&amp;signature=cad7fc3ae7b7eecf95e3354cf1870c34cb8d40a7fb04c035a18389c3679ab47b&amp;req=diMgFcl9nYVcUPMW3nq%2BgddkIW0sKLEh4f9cTK9fj6ipGiLf8Qnat0k0Ec7e%0AdiTvD%2B9i7DGYZ4p4HyXjwvi5yVQ%3D%0A" alt="Facebook Business Manager showing domain verification or meta tag copy step." width="1994" height="834" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. In BackOffice, go to 'Online Orders', open the 'Webstore' menu, then open 'Marketing'.</p><p class="no-margin"></p>
<p class="no-margin">5. Open '<a href="https://redirect.storehubhq.com/onlineStore/marketing#facebook-domain-verification?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Facebook Domain Verification.</a>'.</p><p class="no-margin"></p>
<p class="no-margin">6. Paste the meta tag into 'Facebook Domain Verification Meta-tag', then click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030437/e73693a39b7fe4bce22752360fc9/CleanShot%2B2026-05-11%2Bat%2B14_26_55-402x.png?expires=1779472800&amp;signature=672d7dd005b41bc04f5a1906786cee9d1a664c981bce376bebfd27c5473986b8&amp;req=diMgFcl9nYVcXvMW3nq%2BgbqExiXtbfSfhO1YBUis2DWyi65cfMOrqIcRUKfV%0Am3%2B7xK4kH6dX33ytonCz0S%2FNFYA%3D%0A" alt="BackOffice Marketing Facebook Domain Verification with meta tag pasted and Save." width="2198" height="1470" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">7. Return to Facebook Business Manager and click the green 'Verify' control for that domain.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030442/9fed5a2b3462e1407c3436b18c3d/CleanShot%2B2026-05-11%2Bat%2B14_33_36-402x.png?expires=1779472800&amp;signature=65127c68f6c4b7a86fddc0a8e522cea61d99094dcfc5ee3a166c9287888fcd95&amp;req=diMgFcl9nYVbW%2FMW3nq%2BgTRTMpOBXtANq5N7IrN0H2xSO8cDBsESFkdWbisn%0ALETEhXC4K6OerYdz6HkmURgTJQI%3D%0A" alt="Facebook Business Manager verify action for domain verification." width="1994" height="834" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">8. Confirm the domain shows as verified before you rely on it for catalogue or ads troubleshooting.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030441/e182f05d4aabf4c1d533ba349534/CleanShot%2B2026-05-11%2Bat%2B14_35_33-402x.png?expires=1779472800&amp;signature=a000441e6d9871ce00ef72b89886fae9bf706ce4dc35746ecb4576fe3cc62d6d&amp;req=diMgFcl9nYVbWPMW3nq%2Bgb25IbEIyEr8QNqIFpAThgEGhd7%2Bb9roNhQTz%2F8U%0AB8dgUUa9vCE8J35PlNCzZahHaRQ%3D%0A" alt="Facebook Business Manager showing domain verified confirmation." width="1994" height="1136" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_0ddb717e7c"><b>Facebook Shop and Product Catalogue</b></h2><p class="no-margin"></p>
<p class="no-margin">Facebook Shop is a free section on your Facebook Page. Customers can browse items there while checkout on Webstore stays on your StoreHub storefront when you send buyers to your external site.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Orders still flow into StoreHub BackOffice or POS. You do not process Webstore checkout inside Facebook.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_46908de5f6"><b>Product Requirements</b></h3><p class="no-margin"></p>
<p class="no-margin">Items generally need:</p><ul><li><p class="no-margin">At least one online product image</p></li></ul><ul><li><p class="no-margin">Must be set up to sell online. </p></li></ul><p class="no-margin"></p>
<p class="no-margin">You need: </p><ul><li><p class="no-margin">A <a href="https://care.storehub.com/en/articles/5727038-webstore-how-to-enable-publish" target="_blank" class="intercom-content-link">published Webstore</a></p></li></ul><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5726832-how-to-manage-your-employees#h_b0837efde6" target="_blank" class="intercom-content-link">BackOffice access</a> including Webstore setup</p></li></ul><ul><li><p class="no-margin">A <a href="https://www.facebook.com/help/135275340210354" target="_blank" class="intercom-content-link">Facebook Business Page</a></p></li></ul><ul><li><p class="no-margin"><a href="https://www.facebook.com/business/help/1710077379203657?id=180505742745347" target="_blank" class="intercom-content-link">Facebook Business Manager</a> with that <a href="https://www.facebook.com/business/help/720478807965744?id=420299598837059" target="_blank" class="intercom-content-link">Page attached</a>, and</p></li></ul><ul><li><p class="no-margin">A <a href="https://care.storehub.com/en/articles/5727040-webstore-set-up-facebook-shop-with-storehub#h_5edd23b5-20b8-47f8-8cea-235f2ff9c39d" target="_blank" class="intercom-content-link">Facebook catalogue</a>.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">1. In Facebook, open '<a href="https://facebook.com/products" target="_blank" class="intercom-content-link">Catalogue Manager</a>' and create a catalogue.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Select eCommerce</i></p></li></ul><ul><li><p class="no-margin"><i>Upload product info</i></p></li></ul><ul><li><p class="no-margin"><i>Complete Facebook’s catalogue creation steps.</i></p></li></ul><p class="no-margin"><i>(Optional: You can name this Product Catalogue StoreHub Products to help differentiate the catalogs later.)</i></p></div><p class="no-margin"></p>
<p class="no-margin">2. Add a data source. </p><p class="no-margin"></p>
<ul><li><p class="no-margin">For file upload, download your Webstore product CSV from BackOffice: go to 'Online Orders', open 'Webstore', open 'Marketing', open 'Facebook Product Catalogue', then use 'Export CSV now'.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030445/8a24c3eb59c7e2614717e9c2bf09/CleanShot%2B2026-05-11%2Bat%2B14_49_14-402x.png?expires=1779472800&amp;signature=c0b3e725e56e9bb1f3f0597fee94bd5503327f497cd4630c77c0f283e14fb57f&amp;req=diMgFcl9nYVbXPMW3nq%2BgYLsG7U4FNeI0RehLwnoT3gmMuCXyIXainfMV8uY%0APfIUPsFh6czbM%2FspnlKJ699645Y%3D%0A" alt="Use data feeds page with file upload option highlighted." width="2196" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">On Select Upload Method, select File Upload and click Next.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030438/da6cdb4e0c3a042a31e42b602490/CleanShot%2B2026-05-11%2Bat%2B14_50_57-402x.png?expires=1779472800&amp;signature=7c336511929a37c764bee08ef542e885296e5fa13aed4ecf5348ffa2af9c0990&amp;req=diMgFcl9nYVcUfMW3nq%2BgR4r%2FmghcrCF80j%2Fv%2BHh93hRCfnAvEFdPcdCYQ6Z%0AWIv%2BsrwzDgchTxMm8lB0MSDISUI%3D%0A" alt="Facebook data feeds page with File Upload option highlighted" width="2106" height="1098" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Upload the exported file to Facebook as your catalogue feed, name the data source, set default currency, and finish Facebook’s upload steps.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030440/d2c379a67180a01b212b658e9297/CleanShot%2B2026-05-11%2Bat%2B14_53_03-402x.png?expires=1779472800&amp;signature=471a8b17fe61ae61c612a91303010bb5cb5dbc90a61ebb0b5021f5b9513cf59f&amp;req=diMgFcl9nYVbWfMW3nq%2BgRQAU11tqTDayay4hhDKZWRsPBZuSyIfqynnZwz5%0A2JcSBMAmYgKbpCQwIe6NO0kD8zs%3D%0A" alt="Facebook data feeds page with file upload option highlighted." width="2108" height="1076" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Remember that Facebook catalogue content does not auto-update when you change products in StoreHub. Re-export and refresh your feed when you need Facebook to match your current list.</p><p class="no-margin"></p>
<p class="no-margin">5. To create the Shop experience, follow <a href="https://www.facebook.com/business/help/1397367397077286?id=725943027795860" target="_blank" class="intercom-content-link">Meta’s Shop setup flow</a> and select "to buy your items on an external website" so checkout happens on your Webstore.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_6784b9874b"><b>Facebook Pixel in BackOffice</b></h2><p class="no-margin"></p>
<p class="no-margin">You need a Facebook Ad Account to use Pixel. Create one in <a href="https://business.facebook.com/settings/ad-accounts/" target="_blank" class="intercom-content-link">Facebook Business Manager</a> if you do not have one yet.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_2807914503"><b>Create or Open a Pixel</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In Facebook Events Manager, open the '<a href="https://www.facebook.com/ads/manager/pixel/facebook_pixel" target="_blank" class="intercom-content-link">Pixels</a>' area.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030452/791774e556d627083de25bf961db/CleanShot%2B2026-05-11%2Bat%2B14_59_53-402x.png?expires=1779472800&amp;signature=3859ccc078e3785c791b644a470130d160ee26766aacb7114207311143d2a9cb&amp;req=diMgFcl9nYVaW%2FMW3nq%2BgR9CNy9HthEXiL3QAXtAM9U6My6PGjzcqbVvHSB2%0A1aptcOxTbYZlJ%2BFvMxiuEH1Zh%2Fs%3D%0A" alt="Facebook Events Manager Pixels section." width="2210" height="962" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Click 'Create a Pixel'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030451/6fd8cfb6f3b15eedba1629842aa2/CleanShot%2B2026-05-11%2Bat%2B15_01_41-402x.png?expires=1779472800&amp;signature=b423cec5302a0d1784f77b1f35e9e5bf3d3873a66c075232e373e7da481e1641&amp;req=diMgFcl9nYVaWPMW3nq%2BgR460%2BlzGYPu5pzvqKqFQeFgUBKRnOzZlf%2BKoKF%2F%0AXr0JJnt6gXAgodXhs9JmGLrY1dY%3D%0A" alt="Facebook Events Manager showing Create a Pixel button." width="2206" height="1086" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. A pop-up box will appear. Update the Pixel Name and then click Create to finish creating your pixel.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030462/29ec24c257c229d4b8f48ba56fb2/CleanShot%2B2026-05-11%2Bat%2B15_03_39-402x.png?expires=1779472800&amp;signature=155b02b293ec3daaf595f22c1b70d348611506703468f45a7a04df6aac2318c4&amp;req=diMgFcl9nYVZW%2FMW3nq%2BgYbO2W4hVZ2Pr%2BqNTOcYDlMF0ci4PvJyXAStwQSW%0A%2BZlcvpS8i0pQawkE2Fz8caKju5s%3D%0A" alt="Facebook Events Manager showing Pixel details." width="1854" height="1402" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Open your Pixel and locate the Pixel ID (often top left on the Pixel details view).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030450/a185cd362c084ab7543556b40a65/CleanShot%2B2026-05-11%2Bat%2B15_08_39-402x.png?expires=1779472800&amp;signature=b22fa59693329612499ef78b4b4b2a69a51ae98017ab60945acaf319025a34ea&amp;req=diMgFcl9nYVaWfMW3nq%2BgXe3Vyr7VcDKSu9clH4tlgrSxfm5mYSqAaOCGqyR%0AHsr9uCQvXQdYGEM4mBEOE7VFlCY%3D%0A" width="2210" height="914" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Copy the Pixel ID to your clipboard.</p><p class="no-margin"></p>
<p class="no-margin">6. Sign in to StoreHub BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">7. Go to 'Online Orders', open 'Webstore', open 'Webstore Set Up', then open the 'Tracking' tab.</p><p class="no-margin"></p>
<p class="no-margin">8. Find 'Facebook Pixel ID' and paste the Pixel ID into the field.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030459/fb5d1bc198abd02b7feb23f7033c/CleanShot%2B2026-05-11%2Bat%2B15_11_43-402x.png?expires=1779472800&amp;signature=48c64a3d7435ce1f4a112409833bb8dc3790206abdc414412a021932b525e6b2&amp;req=diMgFcl9nYVaUPMW3nq%2BgbcyDIxhqcmdZsufz4IlrwhJ6zSDCiGJA2763uXa%0AYIJLllH1BKfMVn212N5Sx%2B5Elzo%3D%0A" alt="BackOffice Webstore Set Up with Tracking tab for Facebook Pixel ID field highlighted." width="2194" height="1476" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">9. Click 'Save'.</p><p class="no-margin"></p>
<p class="no-margin">10. Use Facebook’s test tools and Events Manager diagnostics if you need to confirm events after traffic reaches your live Webstore.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_d201ade4b6"><b>Facebook Chat on Webstore</b></h2><p class="no-margin"></p>
<p class="no-margin">Chat lets customers message your Page from the storefront while you reply in Messenger tied to the same Page.</p><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Online Orders', open 'Webstore', open '<a href="http://redirect.storehubhq.com/onlineStore/webstore#store-settings?utm_source=care.storehub.com&amp;utm_medium=referral" target="_blank" class="intercom-content-link">Webstore Setup</a>', then open the 'Contact Detail' tab.</p><p class="no-margin"></p>
<p class="no-margin">2. Scroll to the social section. Under 'Facebook Page ID', turn on 'Enable Facebook Chat'.</p><p class="no-margin"></p>
<p class="no-margin">3. Enter your Facebook Page ID, enable the toggle, then set 'Facebook Language' and 'Facebook Greeting Message' as shown in BackOffice.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030455/11217d1cbf1a328e9648308fcf20/CleanShot%2B2026-05-11%2Bat%2B15_18_29-402x.png?expires=1779472800&amp;signature=263208e9957dc5e3645306665b2c16c4497d90b938083b55c085e06be7da5ab6&amp;req=diMgFcl9nYVaXPMW3nq%2Bgd391Irhg8QIz5fVXDUcE7%2BNMiutbguljk4hXmeO%0ASjcj4QeE4ZZsbxwF3cRX3sM%2B5tY%3D%0A" alt="Webstore Set Up Contact Detail with Facebook Chat toggle and Page ID." width="916" height="958" style="height: auto;"></div><p class="no-margin"><br>​ </p><p class="no-margin"></p>
<h3 id="h_5b8ef61970"><b>Find Your Facebook Page ID</b></h3><p class="no-margin"></p>
<p class="no-margin">4. Open your Facebook Page in a browser.</p><p class="no-margin"></p>
<p class="no-margin">5. Open 'About' and scroll to the Page ID (Meta may adjust exact placement over time).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030454/ace8ae016361a8bf1bbaebd6cfe2/CleanShot%2B2026-05-11%2Bat%2B15_20_21-402x.png?expires=1779472800&amp;signature=4e0e264f7511b48439a731b13c0b5088fd7fc9dcfe2877fd25bb13fd86979a05&amp;req=diMgFcl9nYVaXfMW3nq%2BgbMcu%2Brz%2BKSb2%2F6ZRrkKsc2XHAQe86sHMumNRTbE%0AaVlOA%2FhDqUFBpsC6EJxqdSv2ceQ%3D%0A" alt="Facebook Page About area showing Page ID." width="1936" height="1334" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_d77bb7cdff"><b>Whitelist Your Storefront URL for Messenger</b></h3><p class="no-margin"></p>
<p class="no-margin">6. From the Facebook Page, open 'Settings'.</p><p class="no-margin"></p>
<p class="no-margin">7. Open 'Messenger platform' in the left navigation.</p><p class="no-margin"></p>
<p class="no-margin">8. Under 'Advanced Messaging', find 'Whitelisted domains'. Add your Webstore URL, for example <a href="https://yourstore.storehub.me/" target="_blank" class="intercom-content-link"><code>https://yourstore.storehub.me/</code></a> with the correct protocol and slash.</p><p class="no-margin"></p>
<p class="no-margin">9. If you use a custom domain, add that URL as well, for example <a href="https://yourdomain.com/" target="_blank" class="intercom-content-link"><code>https://yourdomain.com/</code></a>.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2373030453/cd3dc111c8a95ac5166e66307d06/CleanShot%2B2026-05-11%2Bat%2B15_22_06-402x.png?expires=1779472800&amp;signature=c8c8cc5300c22cae53e9439a27b1b025ed52dddc88bbbb6b30c842994fef10e1&amp;req=diMgFcl9nYVaWvMW3nq%2BgTHESWEC0ci7xLUai0GtDEPo4Ie72SuaHMjtvmjj%0AJel2n8q89Ap9dGA9B3fNU3x1d0s%3D%0A" alt="Facebook Messenger platform whitelisted domains for StoreHub Webstore URL." width="1824" height="1360" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_2943ff7254"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 228px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Domain verification never completes</p></td><td><p class="no-margin">Confirm the exact meta tag saved in BackOffice, wait for DNS or Business Manager propagation, then click Verify again in Facebook.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Catalogue items missing on Facebook</p></td><td><p class="no-margin">Check minimum image and online-selling requirements in BackOffice, then re-export CSV and refresh the feed.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Pixel shows no activity</p></td><td><p class="no-margin">Confirm Pixel ID on the Tracking tab, test on the live Webstore URL, and review Events Manager diagnostics.</p></td></tr><tr><td style="width: 228px;"><p class="no-margin">Chat does not load on site</p></td><td><p class="no-margin">Confirm Page ID, Chat toggle, and that your storefront URL is whitelisted including any custom domain.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_7ff903dd8e"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Should I verify the domain before I run paid campaigns?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Verification avoids unnecessary setup friction and matches Meta’s expectations for many web integrations.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Does the Facebook catalogue replace Webstore inventory control?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. StoreHub remains the source of truth. Treat Facebook as a marketing surface that you refresh with exports or tools your team adopts.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Is Pixel the same field as Google Analytics?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Keep each ID in its own field on the Tracking tab.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">contact support</a> for further assistance.</p><p class="no-margin"></p>
```
