# How to Set Up Variable Pricing and Price Books

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726844` |
| Public URL | https://care.storehub.com/en/articles/5726844-how-to-set-up-variable-pricing-and-price-books |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:25 UTC |
| Last updated in Intercom | 2026-04-20 09:05 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **465** |
| Share of all FIN citations | 1.45% |
| Resolution rate (FIN resolved on own) | **69.5%** |
| Routing rate (FIN routed to human) | 12.9% |
| Abandon rate (customer abandoned) | 0.6% |
| Resolved count | 323 |
| Routed count | 60 |
| Abandoned count | 3 |
| Rated by customer | 57 convs |
| Average rating | 4.56 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 56 |
| Avg FIN messages per conv | 13.4 |
| Avg customer messages per conv | 8.6 |
| First cited | 2025-11-20 02:02 UTC |
| Last cited | 2026-05-20 08:30 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"><br>StoreHub merchants who need to set variable pricing with minimum and maximum limits, or create price books to offer different prices for different stores, customer groups, or purchase quantities.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_02586fe904"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859686/42c2d1e322d5b0152dfc4af2a205/image.png?expires=1779472800&amp;signature=fad0da14190854445d8960020332c29458dc6707bc767e51054d954a9b4d0e06&amp;req=diIuEcF7lIdXX%2FMW3nq%2BgZsvBj3Z73ABC%2FaeP5%2FLj9CWIvbNYAGiYiLSrm1O%0AepZ6RVMo%2FNdr4gZ9O4OVxP4J%2B8I%3D%0A" width="645"></div><p class="no-margin"></p>
<p class="no-margin">This article covers two pricing features in BackOffice.</p><ul><li><p class="no-margin">Variable pricing lets you set a price range (minimum and maximum) for products where the final price is entered at the register, such as negotiated or weigh-based items.</p></li></ul><ul><li><p class="no-margin">Price books let you set different prices for the same product across different stores, for different customer groups (using tags), or based on the quantity purchased.</p></li></ul><p class="no-margin">This guide covers setting up both features, how they appear on POS, and how to manage price book sequence and duplication.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_45364bc124"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Access to BackOffice (log in at your StoreHub BackOffice URL).</p></li></ul><ul><li><p class="no-margin">Products already added in BackOffice. If not, see this <a href="https://care.storehub.com/en/articles/5726791-how-to-manage-your-products" target="_blank" class="intercom-content-link">article</a> first.</p></li></ul><ul><li><p class="no-margin">For customer-based pricing: customer tags set up in BackOffice. See How to Manage Customers and Store Credits in BackOffice.</p></li></ul><ul><li><p class="no-margin">A stable internet connection.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>Variable pricing (min/max) only applies to the Variable pricing type.</i></p></li></ul><ul><li><p class="no-margin"><i>Variable pricing requires StoreHub POS app V1.61 or above.</i></p></li></ul><ul><li><p class="no-margin"><i>Min/max pricing does not apply to Online Stores.</i></p></li></ul><ul><li><p class="no-margin"><i>Price books apply to offline pricing only, including QR Order and Pay.</i></p></li></ul><ul><li><p class="no-margin"><i>Make sure your product pricing, price books, and promotions do not overlap or have the same criteria.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_d211e02f55"><b>Pricing Types at a Glance</b></h1><p class="no-margin"></p>
<p class="no-margin">StoreHub supports several pricing models. Use this table to pick the right one before diving into the step-by-step instructions:</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 140px;"><p class="no-margin"><b>Pricing Type</b></p></td><td style="background-color: #e3e7fa80; width: 177px;"><p class="no-margin"><b>What it does</b></p></td><td style="background-color: #e3e7fa80; width: 168px;"><p class="no-margin"><b>Best for</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Where to set it up</b></p></td></tr><tr><td style="width: 140px;"><p class="no-margin">Fixed Price</p></td><td style="width: 177px;"><p class="no-margin">One price per product, applied everywhere.</p></td><td style="width: 168px;"><p class="no-margin">Standard retail where every customer pays the same.</p></td><td><p class="no-margin">Product page → Pricing field.</p></td></tr><tr><td style="width: 140px;"><p class="no-margin">Variable Price (Min/Max Range)</p></td><td style="width: 177px;"><p class="no-margin">Cashier enters the price at checkout, bounded by a min/max you set.</p></td><td style="width: 168px;"><p class="no-margin">Weighed items, service jobs, negotiated pricing.</p></td><td><p class="no-margin">Product page → tick Variable Price, set Min/Max.</p></td></tr><tr><td style="width: 140px;"><p class="no-margin">By-Unit Price</p></td><td style="width: 177px;"><p class="no-margin">Price per gram, millilitre, or piece for fractional stock.</p></td><td style="width: 168px;"><p class="no-margin">Ingredients, bulk goods, deli, butcher, liquor.</p></td><td><p class="no-margin">Product page → Pricing type → By Unit.</p></td></tr><tr><td style="width: 140px;"><p class="no-margin">Price Book</p></td><td style="width: 177px;"><p class="no-margin">Different prices for different stores, customer tags, or quantity tiers.</p></td><td style="width: 168px;"><p class="no-margin">Multi-outlet pricing, wholesale vs retail, member pricing, bulk discounts.</p></td><td><p class="no-margin">Products → Price Books → New Price Book.</p></td></tr><tr><td style="width: 140px;"><p class="no-margin">Online Price / Online Discounted Price</p></td><td style="width: 177px;"><p class="no-margin">Separate price shown only on your Online Store or Beep channels.</p></td><td style="width: 168px;"><p class="no-margin">Covering delivery fees or running online-only promotions.</p></td><td><p class="no-margin">Product page → Online Price fields (requires Sell Online).</p></td></tr><tr><td style="width: 140px;"><p class="no-margin">Supplier Price</p></td><td style="width: 177px;"><p class="no-margin">Fixed cost price used when creating Purchase Orders (not customer-facing).</p></td><td style="width: 168px;"><p class="no-margin">Locking cost prices so staff can’t adjust them during POs.</p></td><td><p class="no-margin">See <a href="https://care.storehub.com/en/articles/5726803-stock-management-how-to-enable-fix-supplier-price" target="_blank" class="intercom-content-link">here</a>.</p></td></tr><tr><td style="width: 140px;"><p class="no-margin">Modifier Add-to-Price</p></td><td style="width: 177px;"><p class="no-margin">Extra charge when a customer picks a modifier option.</p></td><td style="width: 168px;"><p class="no-margin">Size upgrades, add-ons, toppings.</p></td><td><p class="no-margin">See <a href="https://care.storehub.com/en/articles/6243111-product-settings-how-to-set-up-product-modifiers" target="_blank" class="intercom-content-link">here</a>.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_765397ce96"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_986bd10aca"><b>Set Up Variable Pricing with Min/Max Price Range</b></h2><p class="no-margin"></p>
<p class="no-margin">Variable pricing lets cashiers enter a custom price at the register within a minimum and maximum range you define.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_eb8c521377"><b>Set Up in BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products' and click '+ Add Product' (or select an existing product).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859687/778dd2298badf87ae83289c58a1b/CleanShot%2B2026-04-14%2Bat%2B14_23_33-402x.png?expires=1779472800&amp;signature=8da5f4558d76cabe7ae6cdcc3c26d55f804c0d08871283baaf48a0ac6a854824&amp;req=diIuEcF7lIdXXvMW3nq%2BgS70ratgYrmgHC6cHY3lrqCJWwwBT8Dx%2FomEOiTF%0A9RE3gThz8%2Bm%2B1XFQltW%2F3iOuTHg%3D%0A" alt="BackOffice Products page with the Add Product button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Enter the product name. Under 'Pricing', select 'Variable' as the pricing type.</p><p class="no-margin"></p>
<p class="no-margin">3. Fill in the 'Price', 'Minimum Price', and 'Maximum Price' fields.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859688/110a324ccdb6d14d756730f74ced/CleanShot%2B2026-04-15%2Bat%2B11_52_08-402x.png?expires=1779472800&amp;signature=033243bf0e5e220a50ee3fc1a5813532740b01acb02029af82a72414aabc0e11&amp;req=diIuEcF7lIdXUfMW3nq%2BgXKx%2BtcbaGk%2FPWIj3XIzvHK4vd1Sl3K%2BRQYlFw%2Fu%0ANj5%2FUp5KuECM9OHf6WnLG2wppbE%3D%0A" alt="Product pricing section with the Variable pricing type selected and price range filled in."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Fill in any other product details and click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>The maximum price cannot be the same as the minimum price.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_994ebeae19"><b>Set Up Min/Max on Products with Variants</b></h3><p class="no-margin"></p>
<p class="no-margin">If the product has variants, set the min/max pricing on each child product instead of the parent.</p><p class="no-margin"></p>
<p class="no-margin">1. After adding variant options on the parent product, click into the child product.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859685/c8148e12e6137b09ae2f537bf8ef/CleanShot%2B2026-04-15%2Bat%2B14_05_13-402x.png?expires=1779472800&amp;signature=7a0f019285975e168e0634c6cf7d7176e5588c27a4e50e325e4f22014f71a18a&amp;req=diIuEcF7lIdXXPMW3nq%2BgXFamEny71TJpku8iDMD%2BT75eNyaRUMOmPQ%2FMG%2BH%0A7Nj0ufSP2z2T34Ju1aMUpZ63Wms%3D%0A" alt="Variant table showing child product links."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. On the child product page, set the 'Minimum Price' and 'Maximum Price'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859701/922231a048a84a8377050bb249ec/CleanShot%2B2026-04-15%2Bat%2B14_08_31-402x.png?expires=1779472800&amp;signature=43a5b5f191240882e0a843915476a2a977f2d4b7baec6d7458db288072e3e8e1&amp;req=diIuEcF7lIZfWPMW3nq%2Bgdp%2BSFDHBz7xWOZW8G5QJL7Qabodq1nme%2Bvm1DMU%0AeFqNcNaZTHbECHSHNtmGqvpJSI4%3D%0A" alt="Child product page with Minimum Price and Maximum Price fields."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Click 'Save'. Repeat for all child products.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_1a2886117d"><b>How Variable Pricing Works on POS</b></h3><p class="no-margin"></p>
<p class="no-margin">1. On the POS, long press on the product to view its stock and price range (minimum and maximum).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859699/ad0436b9ccdb1da008e21c8af4c2/IMG_0039%2BLarge.jpeg?expires=1779472800&amp;signature=d505d04cccbd6c72e501b8f59e637ff1f82fc96a202e42cd60a3d71291d9d231&amp;req=diIuEcF7lIdWUPMW3nq%2BgZnhXGIpxnyy3jVMCTKMdgqBbrb8OKt0sUDXJlI%2B%0AEIPYldqhoKzXytmzuDHvN3P%2BWKY%3D%0A" alt="POS Register with item highlighted"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859692/c1cdca8571e5997cfe3a31f0fd76/IMG_0040%2BLarge.jpeg?expires=1779472800&amp;signature=3189f87fdbc3a54d098625403ab8a70037752a83e67d5d79b134d890cc422899&amp;req=diIuEcF7lIdWW%2FMW3nq%2BgdJXRAWEaDsnzQjeKdk%2FB1xRpcNixfNWYCXpVBPg%0AGleLRoQdYAmDy2XuFQQI8gjFzt8%3D%0A" alt="POS register showing the product details pop-up with minimum and maximum price displayed"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Enter the agreed price and confirm.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859694/db111878b516458582f1de00f8eb/IMG_0041%2BLarge.jpeg?expires=1779472800&amp;signature=a309ac2bd3853805710027c143f51a2a5c5f45d8d29d45546e9820cdeacfa84d&amp;req=diIuEcF7lIdWXfMW3nq%2BgZoFssOiEi2HPV%2FDrUsZQLOzO%2BxskPSo7gw0L17f%0A%2FDrbHHONbZqPlX%2FlnUPFyOrYeeQ%3D%0A" alt="POS register with a price entry field for a variable-priced product."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>If the cashier enters a price below the minimum, an error will appear.</i></p></li></ul><ul><li><p class="no-margin"><i>If the cashier enters a price above the maximum, an error will appear.</i></p></li></ul><ul><li><p class="no-margin"><i>Cashiers can add manual discounts that may bring the price below the minimum.</i></p></li></ul><ul><li><p class="no-margin"><i>The receipt will only display the final price, not the range.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">You can also search for the product using the search icon and view the price range from the search results.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_d97008c7c2"><b>Create a Price Book</b></h2><p class="no-margin"></p>
<p class="no-margin">Price books let you set different prices for the same product in different scenarios: by store, by quantity purchased, or by customer group.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products', then click 'Price Books'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click 'New Price Book'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859704/4e34f2b4e5fc9cac54d9217c7bd5/CleanShot%2B2026-04-15%2Bat%2B11_32_29-402x.png?expires=1779472800&amp;signature=f2a71c0e85b7e64fbc53c0bf583c53de990994bb73802f6bbe51d24640dd9d51&amp;req=diIuEcF7lIZfXfMW3nq%2BgSFZTmN92ry0xK%2B0WNPep9wIF1eVsGR%2B0FqxM8E%2F%0AjfoPCBuKfiPoJq%2Ft2d9Wjxg5oh8%3D%0A" alt="Price Books page with the New Price Book button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Enter a name for your price book.</p><p class="no-margin"></p>
<p class="no-margin">4. Select the store(s) where this price book will apply, then click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859695/2a3f14dee83e92c7f19ff98532bf/CleanShot%2B2026-04-15%2Bat%2B14_28_53-402x.png?expires=1779472800&amp;signature=708231b144411a6ea303e604b73bc3e10435ce90b1194e964030a8a7c7d3505c&amp;req=diIuEcF7lIdWXPMW3nq%2BgTC351U6OCmwL0SjmWI1IyuOBfhyoku1D7sjT3vy%0ACTqFhnTACxxY8juF0qHHcS7ecTw%3D%0A" alt="New price book form with the name field, the store selection dropdown and Save button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. A 'Price List' will appear. Click 'Add item' and search for a product.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859697/51d27400de97354b64ee24dac830/CleanShot%2B2026-04-15%2Bat%2B14_31_26-402x.png?expires=1779472800&amp;signature=fab4d0defbfd515bbe0c113ccaf663655ea9f8fc83d67c81f9d73b13a1b750eb&amp;req=diIuEcF7lIdWXvMW3nq%2BgZjNktbvHHNWolYPH%2Bi5XZ68L6mUkVPD0I%2B1n3tT%0AAvVHknKdaexr9jJa25sBEtpTi7Q%3D%0A" alt="Price book page showing the Price List section with the Add item button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">6. The current price and tax will appear. Adjust the price and tax as needed, then click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859693/e6c84e011f10a9bca4947e70ef6e/CleanShot%2B2026-04-15%2Bat%2B14_34_12-402x.png?expires=1779472800&amp;signature=5302439b39b44345666c99a878ca9654a82b97841cd4ce40c268bd61dc04d376&amp;req=diIuEcF7lIdWWvMW3nq%2BgXniNPRWd6fQdt2UwqlbUUEkVVySOABrEIzuCoRc%0AIBl%2FaRCbC4xwzPpjzTmyZflH%2FbU%3D%0A" alt="Price book item showing editable price and tax fields."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Tax 'Inherited' means the original tax code of the product is being used.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_017173978a"><b>Set Different Pricing for Different Stores</b></h2><p class="no-margin"></p>
<p class="no-margin">If your stores have different operational costs or cost of goods, you may need different pricing per store.</p><p class="no-margin"></p>
<p class="no-margin">Follow the steps above to create a price book. When selecting the store in step 4, choose the specific store where this pricing should apply. Add items and set the prices for that store. Create separate price books for each store that needs different pricing.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_3293daa04b"><b>Set Different Pricing Based on Quantity Purchased</b></h3><p class="no-margin"></p>
<p class="no-margin">You can set pricing that applies when customers buy a minimum or maximum quantity of a product.</p><p class="no-margin"></p>
<p class="no-margin">1. Create a price book and add an item (follow the steps above).</p><p class="no-margin"></p>
<p class="no-margin">2. In the price list, set the quantity fields to define the range.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859700/75e66f72b008893015a7a659b910/CleanShot%2B2026-04-15%2Bat%2B14_34_12-402x.png?expires=1779472800&amp;signature=58e3218d859957f7d33f5b57f600b9b7ff78c55c4f3d17c522ed6731eb1da3bc&amp;req=diIuEcF7lIZfWfMW3nq%2BgaCb3AFf07Dsd8HQkydnmTnKT3bXMPtn8iXkiggl%0AY4ISKz%2FamYuXSn0ui7n%2BFvXyocQ%3D%0A" alt="Price book item showing quantity range fields and adjusted price."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>This lets you require a minimum purchase for a discounted rate, or cap the number of items a customer can buy at the special price.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">3. Click 'Save'.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_dd7c10d6a4"><b>Set Different Pricing for Different Customers</b></h3><p class="no-margin"></p>
<p class="no-margin">You can create pricing that only applies to customers with specific tags (e.g., 'Gold Member', 'Wholesale').</p><p class="no-margin"></p>
<p class="no-margin">1. Create a price book and add an item (follow the steps above).</p><p class="no-margin"></p>
<p class="no-margin">2. In the 'Apply to Customer with Tags' field, enter the customer tag(s) that qualify for this pricing.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859703/3351aeb2ef55c2831760b2cee3c6/CleanShot%2B2026-04-15%2Bat%2B14_38_29-402x.png?expires=1779472800&amp;signature=c7da8e2485d19f8f5774ef990770c969311fb54f2bcb1a88de362cf673ad5a76&amp;req=diIuEcF7lIZfWvMW3nq%2BgQLj7U1iNMguHQbsiwQ6nAj%2BwAz7o8rLeQRoPdtK%0A01DVyhD2yj0qGOG7y9OjRnVFzQU%3D%0A" alt="Price book item showing the Apply to Customer with Tags field with a tag entered."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Customers must have all the required tags to be eligible for the pricing. See How to Manage Customers and Store Credits in BackOffice for how to add tags to customers.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">3. Click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example: Staff meal pricing</i></b></p><p class="no-margin"><br>​<i>Offer your team a special price on a selection of menu items:</i></p><p class="no-margin"></p>
<p class="no-margin"><i>1. In BackOffice, add each team member as a customer and tag them as 'Staff'. See this <a href="https://care.storehub.com/en/articles/5726811-how-to-manage-customers-in-backoffice" target="_blank" class="intercom-content-link">article</a> for how to add customer tags.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>2. Create a price book, add only the items staff are eligible for, set the staff price, then enter <b>Staff</b> in the 'Apply to Customer with Tags' field and save.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>3. On the POS, add the 'Staff' customer to the order before ringing up items.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>4. Add the eligible items. The staff price is applied automatically.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_124d60f355"><b>Manage Price Book Sequence</b></h2><p class="no-margin"></p>
<p class="no-margin">If a product appears in more than one price book, only the highest-placed price book applies. This is important when you have overlapping rules.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>If you have:</i></p><ul><li><p class="no-margin"><i>'Promo for Gold Members': Baking Wear Set at RM 30.00</i></p></li></ul><ul><li><p class="no-margin"><i>'Buy 3 for RM 99': Baking Wear Set at RM 33.00 each (when buying 3)</i></p></li></ul><p class="no-margin"><i> </i></p><p class="no-margin"><i>If the Gold Members price book is placed above the 'Buy 3' price book, a Gold Member buying 3 sets will pay RM 30.00 per set (not RM 33.00).</i></p></div><p class="no-margin"></p>
<p class="no-margin">To reorder your price books:</p><p class="no-margin"></p>
<p class="no-margin">1. Go to 'Products', then 'Price Books'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click and drag the list icon next to a price book to move it up or down.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859706/7abaa82350149dc4c836e33ed71b/CleanShot%2B2026-04-15%2Bat%2B14_42_23.gif?expires=1779472800&amp;signature=9cf8e63bebf57cc310aee92890e78fa85a95859531a4f8e02e1c90f015d80acb&amp;req=diIuEcF7lIZfX%2FMW3nq%2BgfP1jIEoMXbv8%2BBM83kQs2xghM9%2BMldjOgPMaG84%0APyQw1Q9iscl1qY7K%2BviSGhPOR%2Fw%3D%0A" alt="Price Books list with the drag handle icon for reordering."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>Price books are arranged in chronological order by default.</i></p></li></ul><ul><li><p class="no-margin"><i>The 'Default' price book is a list of all your existing products at their original prices.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ec45fd76f8"><b>Duplicate or Delete a Price Book</b></h2><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_b5794b22e9"><b>Duplicate a Price Book</b></h3><p class="no-margin"></p>
<p class="no-margin">1. On the 'Price Books' page, click the 'Copy' button next to the price book you want to duplicate.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859709/d5ba93a7447652ecdec2e226d58e/CleanShot%2B2026-04-15%2Bat%2B14_48_08.gif?expires=1779472800&amp;signature=4fa88c70133cee2b73342135d8510f4c72c8b6c85893317f9d853b1572133efc&amp;req=diIuEcF7lIZfUPMW3nq%2BgXhpFEweAIbzGYHapUQiomc3U0MQwJTiJHyGGoO%2B%0AXlSLle7aAI2uwtJ5TgjTfR1ZBYo%3D%0A" alt="Price Books list with the Copy button next to a price book."></div><p class="no-margin"></p>
<p class="no-margin">An identical price book will be created with the word 'copy' at the end of its name.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you want to set different pricing for most of your products, you can copy the Default price book and edit the prices in the copy.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_401b7c5609"><b>Delete a Price Book</b></h3><p class="no-margin"></p>
<p class="no-margin">1. On the 'Price Books' page, click the trash can icon next to the price book you want to delete.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297859702/255e34d1f2c24c747222b30843c9/CleanShot%2B2026-04-15%2Bat%2B14_51_43.gif?expires=1779472800&amp;signature=2cc07781eb40bf56134ea9cb59d7b8319a2bb09227b1a13539751a97be6f55e7&amp;req=diIuEcF7lIZfW%2FMW3nq%2BgcMifGxki36izeG5RmUswRGLXoLYFFrgaLRIJOOA%0A0k6TgR2ZRJ25WS2gPUHMehWUXgg%3D%0A" alt="Price Books list with the trash can delete icon next to a price book."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_ded5d99a1d"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 224px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 224px;"><p class="no-margin">Cashier gets an error when entering a price</p></td><td><p class="no-margin">The price is outside the minimum or maximum range. Check the product's min/max settings in BackOffice.</p></td></tr><tr><td style="width: 224px;"><p class="no-margin">Price book pricing is not applying on POS</p></td><td><p class="no-margin">Check that the price book is assigned to the correct store and is placed above other price books that might override it.</p></td></tr><tr><td style="width: 224px;"><p class="no-margin">Customer-based pricing is not applying</p></td><td><p class="no-margin">Make sure the customer has all the required tags. The customer must be added to the transaction before the pricing applies.</p></td></tr><tr><td style="width: 224px;"><p class="no-margin">Min/Max pricing is not appearing on POS</p></td><td><p class="no-margin">Make sure you are using POS app V1.61 or above. Update your POS app if needed.</p></td></tr><tr><td style="width: 224px;"><p class="no-margin">Default price showing instead of price book price</p></td><td><p class="no-margin">Check the price book sequence. If another price book is placed higher and also applies to the product, it will override yours.</p></td></tr><tr><td style="width: 224px;"><p class="no-margin">My modifier add-on price conflicts with my price book price</p></td><td><p class="no-margin">Modifier add-on prices are separate from price book line prices. Decide whether the promotion lives in the price book item base price or in the modifier table. See <a href="https://care.storehub.com/en/articles/6243111-product-settings-how-to-set-up-product-modifiers" target="_blank" class="intercom-content-link">here</a> for modifier pricing.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_373d0fc374"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Can I use both variable pricing and price books on the same product?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, but be careful not to create conflicts. The price book will override the base price, but the min/max range from variable pricing will still apply at the POS.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Does price book pricing apply to QR Order and Pay?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Price books apply to offline pricing, which includes QR Order and Pay. Update your offline price in BackOffice to reflect the correct amount.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Can I set a price book for all stores at once?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. When creating a price book, select all stores in the store selection field.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. What happens if I delete a price book?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The products in that price book will revert to their original prices (or the next applicable price book in the sequence).</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Can cashiers override price book pricing at the register?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Cashiers can add manual discounts, which may bring the price below the price book amount. The receipt will show the final discounted price.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. I have wholesale and retail counters. Can I use two price books?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, if your workflow uses different stores or customer tags. Create one price book per channel or customer group, then order them so the correct book wins. You may also use separate stores for wholesale and retail if that matches how you operate.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. Does the parent product need a price if I only sell variants?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>See How to Set Up Product Variants, Barcodes, and Serial Numbers for parent versus child pricing behaviour on POS.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?<br>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b><br>​<i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
