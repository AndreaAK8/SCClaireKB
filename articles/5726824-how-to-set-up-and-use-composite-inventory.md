# How to Set Up and Use Composite Inventory

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726824` |
| Public URL | https://care.storehub.com/en/articles/5726824-how-to-set-up-and-use-composite-inventory |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:25 UTC |
| Last updated in Intercom | 2026-04-20 08:59 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **543** |
| Share of all FIN citations | 1.70% |
| Resolution rate (FIN resolved on own) | **69.4%** |
| Routing rate (FIN routed to human) | 7.9% |
| Abandon rate (customer abandoned) | 0.2% |
| Resolved count | 377 |
| Routed count | 43 |
| Abandoned count | 1 |
| Rated by customer | 78 convs |
| Average rating | 4.51 / 5 |
| Bad ratings (1-2) | 3 |
| Good ratings (4-5) | 69 |
| Avg FIN messages per conv | 14.3 |
| Avg customer messages per conv | 8.1 |
| First cited | 2025-11-20 02:02 UTC |
| Last cited | 2026-05-20 10:53 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"><br>StoreHub merchants who want to track ingredients, components, or individual items that make up a finished product, so stock is automatically deducted when the product is sold.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_44f82c252d"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845256/d18bed64acfd3c4efac494acae51/image.png?expires=1779472800&amp;signature=3d3bcefeafca6ba904b4305b4c90725405ece23c8fffdc9bdfe681c7c8aaecb5&amp;req=diIuEcF6mINaX%2FMW3nq%2BgWo0QPC55MDwwFaFOARASHAWDbTlGyrpsrtCCYgk%0AbngWQyBCExyZJW38vfFoSK6%2FQFY%3D%0A" width="662"></div><p class="no-margin"></p>
<p class="no-margin">This article explains how to use composite inventory to track the ingredients or components inside your products. When a customer buys a composite product (like a cup of coffee), the system automatically deducts the right amount of each ingredient (coffee beans, milk) from your stock.</p><p class="no-margin"></p>
<p class="no-margin">This guide covers setting up ingredients, creating composite products, setting usage amounts, tracking ingredients when products have modifiers, and real-world examples for different business types (F&amp;B, retail, and services).</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_0dc6911405"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Access to BackOffice (log in at your StoreHub BackOffice URL).</p></li></ul><ul><li><p class="no-margin">Products already added in BackOffice. If not, see this <a href="https://care.storehub.com/en/articles/5726791-how-to-manage-your-products" target="_blank" class="intercom-content-link">article</a> first.</p></li></ul><ul><li><p class="no-margin">A stable internet connection.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Composite inventory only applies to StoreHub POS. It is not supported for QR Order and Pay or Beep Delivery orders.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_faa569d70e"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_c0cda741ad"><b>What Is Composite Inventory?</b></h2><p class="no-margin"></p>
<p class="no-margin">Composite inventory lets you bundle products or ingredients together so that selling one product automatically deducts stock from its components. It is useful when:</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 415px;"><p class="no-margin"><b>Scenario</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Example</b></p></td></tr><tr><td style="width: 415px;"><p class="no-margin">You want to track ingredients by recipe. Each coffee sold reduces coffee beans and milk.</p></td><td><p class="no-margin">See: <a href="https://care.storehub.com/en/articles/14594446-how-to-set-up-and-use-composite-inventory#h_fa9c8ac8a5" target="_blank" class="intercom-content-link">Track Ingredients for Recipes</a></p></td></tr><tr><td style="width: 415px;"><p class="no-margin">You sell products in sets. A fragrance set sold reduces shampoo, conditioner, and perfume.</p></td><td><p class="no-margin">See: <a href="https://care.storehub.com/en/articles/14594446-how-to-set-up-and-use-composite-inventory#h_1a884fee16" target="_blank" class="intercom-content-link">Track Bundle or Set Products</a></p></td></tr><tr><td style="width: 415px;"><p class="no-margin">You buy in bulk and sell individually. A box of 100 screws sold as loose screws.</p></td><td><p class="no-margin">See: <a href="https://care.storehub.com/en/articles/14594446-how-to-set-up-and-use-composite-inventory#h_1e0ea65a9c" target="_blank" class="intercom-content-link">Track Individual Items from Boxes</a></p></td></tr><tr><td style="width: 415px;"><p class="no-margin">You buy ingredients in one unit and sell in another. Beef (kg) sold as meatballs (pcs).</p></td><td><p class="no-margin">See: <a href="https://care.storehub.com/en/articles/14594446-how-to-set-up-and-use-composite-inventory#h_ba27927dd2" target="_blank" class="intercom-content-link">Track Meat or Produce by Weight</a></p></td></tr><tr><td style="width: 415px;"><p class="no-margin">You sell portions from a whole. A tequila bottle sold as individual shots.</p></td><td><p class="no-margin">See: <a href="https://care.storehub.com/en/articles/14594446-how-to-set-up-and-use-composite-inventory#h_1f3f7a200e" target="_blank" class="intercom-content-link">Track Alcohol or Liquor Shots</a></p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_866d9a289a"><b>Step 1: Add Your Ingredients or Components</b></h2><p class="no-margin"></p>
<p class="no-margin">Before setting up a composite product, you need to create each ingredient or component as its own product with simple inventory tracking.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click '+ Add Product'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845259/cca2b2db488795dfd2c48aef9701/CleanShot%2B2026-04-14%2Bat%2B14_23_33-402x.png?expires=1779472800&amp;signature=4d269a6c320c0c775b032513af155ddbf30bdce7234f022d07c2930bdf4aa1d5&amp;req=diIuEcF6mINaUPMW3nq%2BgXuLkTZao4iqiKCG3jZ%2FxF0tfN0mjE42TIzomTDb%0A8i%2FE7hTKZ47buMXozQ%2BVWK%2B1xq0%3D%0A" alt="Products page with the Add Product button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Enter the product name for your ingredient (e.g., 'Coffee Beans', 'Milk', 'Beef').</p><p class="no-margin"></p>
<p class="no-margin">4. Set the selling price to 0 if you do not sell this ingredient separately.</p><p class="no-margin"></p>
<p class="no-margin">5. Scroll down to the 'Inventory &amp; Variants' section and tick 'Track Stock Level'.</p><p class="no-margin"></p>
<p class="no-margin">6. Select 'Simple' as the inventory type.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845261/556d8c913a12c3bd445f901b599c/CleanShot%2B2026-04-14%2Bat%2B15_44_27-402x.png?expires=1779472800&amp;signature=74fb8b0129262abd952796c295bc3afe14ad731009c81bcf96efdf2a53412dce&amp;req=diIuEcF6mINZWPMW3nq%2BgZJgOofGNqsu39dvPaxpLcf5IIqzaJGHeFkOsbH4%0AbtCuJutm13H4TAH3%2F%2BXcOoGkgYM%3D%0A" alt="Inventory and Variants section with Track Stock Level checkbox ticked and inventory type set to Simple."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Only simple inventory will work here. Other types of inventory will not work.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">7. Enter the stock quantity based on the amount you purchased from your supplier.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845258/2659cc508cba1d9ac3820d66414b/CleanShot%2B2026-04-14%2Bat%2B15_46_32-402x.png?expires=1779472800&amp;signature=fcc9f9f4c027f30a12ee1cc81ed76d338639b26dd8752f26671a5f063d463a2a&amp;req=diIuEcF6mINaUfMW3nq%2BgUqLOdA3JJSv71OBdbqdzjiTBJPinvJl7lLQiMf5%0AKhtDp9SN8sqBP6NiywD3UZzydwQ%3D%0A" alt="Stock quantity field with a value entered."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>Setting Up the Unit Column: </i></p><p class="no-margin"></p>
<p class="no-margin"><i>Make sure to convert your bulk stock units into the smaller units you actually use for recipes.</i></p><ul><li><p class="no-margin"><i>By Piece: For whole items like Eggs, track them as 1 unit (not by weight).</i></p></li></ul><ul><li><p class="no-margin"><i>By Volume: If you stock liquids in Liters (L), convert the unit to ML.</i></p></li></ul><ul><li><p class="no-margin"><i>By Weight: If you stock dry goods like Flour in KG, convert the unit to Grams (G).</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">8. Click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Repeat these steps for each ingredient or component you want to track. Use a consistent unit (e.g., kg, litres, pcs, bottles) so the default usage calculation is accurate.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_9d0647e7cb"><b>Step 2: Create a Composite Product</b></h2><p class="no-margin"></p>
<p class="no-margin">Once your ingredients are set up, create the product that customers will buy and link it to those ingredients.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products' and click '+ Add Product'.</p><p class="no-margin"></p>
<p class="no-margin">2. Enter the product name (e.g., 'Coffee', 'Meatballs - 6pcs', 'Fragrance Set') and set the selling price.</p><p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Inventory &amp; Variants' section, tick 'Track Stock Level', and select 'Composite' as the inventory type.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845276/8838b2f36dba001e7acff4cadae6/CleanShot%2B2026-04-14%2Bat%2B15_48_35-402x.png?expires=1779472800&amp;signature=8f194caee69b5e0f464b0916846e4eb6402cf56c503373846998a7c28992e6a4&amp;req=diIuEcF6mINYX%2FMW3nq%2BgRSMWHf0e70Zv14vW40fKuBOnLEB8i7aqayUOa29%0A9rkGBRgWC%2FESOema15kqlyAT99g%3D%0A" alt="Inventory and Variants section with Track Stock Level ticked and Composite selected as inventory type."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>You must click Save before the component table appears. The component table only shows after the product is saved with the Composite inventory type.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">5. Scroll down to the 'Component Table' that now appears at the bottom of the page. Click 'Add Component'.</p><p class="no-margin"></p>
<p class="no-margin">6. Search for and select each ingredient or component you created in Step 1.</p><p class="no-margin"></p>
<p class="no-margin">7. Set the 'Default Usage' for each component. This is the amount of that ingredient needed to make one unit of the product.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>Default usage does not need to be a whole number. For example, if 1 cup of coffee uses 0.01 kg of coffee beans, set the default usage to 0.01.</i></p></li></ul><ul><li><p class="no-margin"><i>You can set up to 3 decimal places.</i></p></li></ul><ul><li><p class="no-margin"><i>If a component does not appear in the search, you need to add it as a product first (see Step 1).</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">8. Click 'Save' to apply your changes.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845277/711fde939feacffb436f0edda98c/CleanShot%2B2026-04-14%2Bat%2B15_51_14-402x.png?expires=1779472800&amp;signature=4864198cc25ad441b8ed7962d9c04fcb314f840805d60a131f04fba28982131f&amp;req=diIuEcF6mINYXvMW3nq%2BgRFx6e7U7Cmdm67VtkXyvDggBf8z76Q0RRehdWU5%0AN6xfEY48xKsh%2Bf5bQP0FBXS%2BjIg%3D%0A" alt="Save button on the product page after components and default usage have been set."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_3975a987ea"><b>Set Up Composite Inventory with Modifiers</b></h2><p class="no-margin"></p>
<p class="no-margin">If your composite product has modifiers (e.g., a burger with a choice of single, double, or triple patty), you can set ingredient usage per modifier option instead of using only the default usage.</p><p class="no-margin"></p>
<p class="no-margin">1. Create a product and set up modifiers (see <a href="https://care.storehub.com/en/articles/6243111-product-settings-how-to-set-up-product-modifiers" target="_blank" class="intercom-content-link">here</a>).</p><p class="no-margin"></p>
<p class="no-margin">2. Under 'Inventory &amp; Variants', select 'Composite' as the inventory type and click 'Save'.</p><p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Component Table' and click 'Add Component'. Add all ingredients.</p><p class="no-margin"></p>
<p class="no-margin">4. Set the 'Default Usage' for ingredients that are always used in a fixed amount, regardless of the modifier selection. For example, a burger always uses 1 bun.</p><p class="no-margin"></p>
<p class="no-margin">5. For ingredients that depend on the modifier selection, set the usage under each modifier option instead.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><ul><li><p class="no-margin"><i>Single Patty: 1 patty</i></p></li></ul><ul><li><p class="no-margin"><i>Double Patty: 2 patties</i></p></li></ul><ul><li><p class="no-margin"><i>Triple Patty: 3 patties</i></p></li></ul><ul><li><p class="no-margin"><i>Lettuce (optional topping): 0.01 kg</i></p></li></ul><ul><li><p class="no-margin"><i>Tomato (optional topping): 0.05 kg</i></p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297795778/d66b0ef0a3cca2f8d6aef5d8fa3b/CleanShot%2B2026-04-14%2Bat%2B16_02_56-402x.png?expires=1779472800&amp;signature=fce2aafc692f08a14ea97e07c4aca5d49375de4dd538af24a2174717f75908b5&amp;req=diIuEc53mIZYUfMW3nq%2BgU%2FZSIBbl4gWZK80ZMM46OYsD5w8jPiOtH%2FEPM8k%0Ayb4Q5%2Bj%2B0RU%2BHtqZs6LyaS5f5aQ%3D%0A" alt="Component Table showing ingredient usage values entered under each modifier option column."></div></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Do not enter usage for the same ingredient in both the Default Usage column and a modifier option column. This would cause double deductions.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">6. Click 'Save'.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_e206766b16"><b>Real-World Examples</b></h2><p class="no-margin"></p>
<p class="no-margin">The following examples show how to apply composite inventory for common business scenarios. Each follows the same pattern: create the ingredient(s) as simple inventory products, create the composite product, and set the default usage.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_7e6ac92c40"><b>Track Ingredients for Recipes (Coffee Beans and Milk)</b></h3><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b><i>Scenario:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>You sell coffee. Each cup uses coffee beans and milk.</i></p></div><p class="no-margin"></p>
<p class="no-margin">1. Create 'Coffee Beans' and 'Milk' as separate products with simple inventory.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><i>Set selling price to 0 (not sold separately). Set stock quantity based on what you purchased from your supplier.</i></p></div><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 214px;"><p class="no-margin"><b>Ingredient</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Stock quantity example</b></p></td></tr><tr><td style="width: 214px;"><p class="no-margin"><i>Coffee Beans</i></p></td><td><p class="no-margin"><i>1 pack = 5 kg. </i></p><p class="no-margin"><i>100 packs = 500 kg.</i></p></td></tr><tr><td style="width: 214px;"><p class="no-margin"><i>Milk</i></p></td><td><p class="no-margin"><i>1 pack = 1 L. </i></p><p class="no-margin"><i>100 packs = 100 L.</i></p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin">2. Create 'Coffee' as a composite product. Add Coffee Beans and Milk as components.</p><p class="no-margin"></p>
<p class="no-margin">3. Set default usage based on your recipe.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>To make a cup of cofee, we need:</i></p><ul><li><p class="no-margin"><i>Coffee Beans: 0.01 kg per cup</i></p></li></ul><ul><li><p class="no-margin"><i>Milk: 0.2 L per cup</i></p></li></ul><p class="no-margin"><i> </i></p><p class="no-margin"><i>Each time a coffee is sold, 0.01 kg of coffee beans and 0.2 L of milk are deducted from stock.</i></p></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845272/f95245d5e1fb06a040359de184d3/CleanShot%2B2026-04-14%2Bat%2B16_25_44-402x.png?expires=1779472800&amp;signature=4f730cf7619e52e3b06c614e6a4a7eb20b736534633aca06260a8a6265f7818c&amp;req=diIuEcF6mINYW%2FMW3nq%2BgebH0PHnUTr2Ooo4co2dy8cUZySIhTzEM2sqgXZj%0AsLcJOGlgW%2B%2FYHGMQj7dZRl5eIJo%3D%0A" alt="Component Table for Coffee showing Coffee Beans with default usage 0.01 and Milk with default usage 0.2."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_c14021d280"><b>Track Alcohol or Liquor Shots</b></h3><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b><i>Scenario:</i></b><i> </i></p><p class="no-margin"></p>
<p class="no-margin"><i>You sell tequila by the bottle and by the shot. Shots are poured from bottles.</i></p></div><p class="no-margin"></p>
<p class="no-margin">1. Create 'Tequila Bottle' with simple inventory. Set selling price (or 0 if you only sell shots). Set stock quantity by bottles (e.g., 10 bottles).</p><p class="no-margin"></p>
<p class="no-margin">2. Create 'Tequila Shot' as a composite product. Add 'Tequila Bottle' as the component.</p><p class="no-margin"></p>
<p class="no-margin">3. Set default usage.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>If 1 bottle makes 16 shots, set the default usage to 0.063 (1 divided by 16).</i></p><p class="no-margin"><i> </i></p><p class="no-margin"><i>Each time a shot is sold, 0.063 is deducted from 'Tequila Bottle'.</i></p></div><p class="no-margin"></p>
<p class="no-margin">To track by volume (litres) instead of by bottle:</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>If 1 bottle = 0.7 L and total stock is 70 L (0.7 L x 100 bottles), set the default usage to 0.03 L per shot. </i></p><p class="no-margin"></p>
<p class="no-margin"><i>Each time a shot is sold, 0.03 L is deducted from 'Tequila Bottle'.</i></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297797465/d4f9ba1a6be30895f797b5a5d2f6/CleanShot%2B2026-04-14%2Bat%2B16_22_35-402x.png?expires=1779472800&amp;signature=f538aac0a296cb12394c31f0057e3b1851acd1445d120b5b0a890f60c1d3ca6e&amp;req=diIuEc53moVZXPMW3nq%2BgSN6sefkR2qW6naTPe%2FOmRvQduTSzTqzx7VqUgRt%0Azqi02CIO0w6Uwxm77j%2Fgr69DzLE%3D%0A" alt="Component Table for Tequila Shot showing Tequila Bottle with default usage 0.063."></div></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Make sure the unit is the same for both the ingredient and the composite product.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_7378ae93fa"><b>Track Meat or Produce by Weight</b></h3><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b><i>Scenario:</i></b><i> </i></p><p class="no-margin"></p>
<p class="no-margin"><i>You sell meatballs. Beef is purchased by the kg and sold as meatball sets (6 pcs per set).</i></p></div><p class="no-margin"></p>
<p class="no-margin">1. Create 'Beef' with simple inventory. Set selling price to 0. Set stock quantity in kg (e.g., 50 kg).</p><p class="no-margin"></p>
<p class="no-margin">2. Create 'Meatballs - 6pcs' as a composite product. Add 'Beef' as the component.</p><p class="no-margin"></p>
<p class="no-margin">3. Set default usage.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e3e7fa80; border-color: #334bfa33;"><p class="no-margin"><b><i>Example:</i></b></p><p class="no-margin"></p>
<p class="no-margin"><i>If each meatball uses 0.025 kg of beef, and one set has 6 meatballs, the default usage is 0.15 kg (0.025 x 6).</i></p><p class="no-margin"><i> </i></p><p class="no-margin"><i>Each time a set of meatballs is sold, 0.15 kg of beef is deducted from stock.</i></p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297798414/d0b372e42e3c28a41c1253d2f93b/CleanShot%2B2026-04-14%2Bat%2B16_28_22-402x.png?expires=1779472800&amp;signature=e715777240277cdb5abcec514b5a515f6b5b261fb8d39fdbde0a8d4b9b14b935&amp;req=diIuEc53lYVeXfMW3nq%2BgQ%2BvApSokQGysGdBU2Un8Abb%2Fzk7HhamlUXy4NHM%0AuUD60zD%2FPNS2gABDS2cIQdDrQXc%3D%0A" alt="Component Table for Meatballs showing Beef with default usage 0.15."></div></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_4def320a32"><b>Track Individual Items from Boxes</b></h3><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b><i>Scenario:</i></b><i> </i></p><p class="no-margin"></p>
<p class="no-margin"><i>You sell screws from a box. You buy boxes of 100 screws and sell loose screws individually.</i></p></div><p class="no-margin"></p>
<p class="no-margin">1. Create 'Screw - Box' with simple inventory. Set selling price (or 0 if you only sell loose screws).</p><p class="no-margin"></p>
<p class="no-margin">2. Set stock quantity by the number of screws per box (e.g., 1 box = 100 screws).</p><p class="no-margin"></p>
<p class="no-margin">3. Create 'Loose Screw' as a composite product. Add 'Screw - Box' as the component.</p><p class="no-margin"></p>
<p class="no-margin">4. Set default usage to 1 (each sale of a loose screw deducts 1 from the box count).</p><p class="no-margin"></p>
<p class="no-margin">Each time a loose screw is sold, 1 is deducted from 'Screw - Box'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845275/2e515005f1c9f32d685d67ae82c1/CleanShot%2B2026-04-14%2Bat%2B16_30_40-402x.png?expires=1779472800&amp;signature=8213c03d12d68b2c447e29d86b034ff3b0180cdaa85cf16eb383c2547c218a0e&amp;req=diIuEcF6mINYXPMW3nq%2BgeUsmxA%2F6Qpg8XJRMxItaNzo60SLrVsV8HtoFrFI%0AIUmC8f8kzuyhbDFo8A539d51jvQ%3D%0A" alt="Component Table for Loose Screw showing Screw - Box with default usage 1."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_518cd4cd49"><b>Track Bundle or Set Products</b></h3><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b><i>Scenario:</i></b><i> </i></p><p class="no-margin"></p>
<p class="no-margin"><i>You sell a 'Fragrance Set' that includes a shampoo, conditioner, and perfume.</i></p></div><p class="no-margin"></p>
<p class="no-margin">1. Create 'Shampoo', 'Conditioner', and 'Perfume' as separate products with simple inventory. Set selling price (or 0 if not sold separately). Set stock quantity by bottles.</p><p class="no-margin"></p>
<p class="no-margin">2. Create 'Fragrance Set' as a composite product. Add Shampoo, Conditioner, and Perfume as components.</p><p class="no-margin"></p>
<p class="no-margin">3. Set default usage to 1 for each component (each set contains 1 of each item).</p><p class="no-margin"></p>
<p class="no-margin">Each time a fragrance set is sold, 1 shampoo, 1 conditioner, and 1 perfume are deducted from stock.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297845274/d67997c91b14e80c5aab4bab8d02/CleanShot%2B2026-04-14%2Bat%2B16_35_10-402x.png?expires=1779472800&amp;signature=13eb8b121b4387f63a3350811c51ed6d75d472b8095869e13926f05184a59ba1&amp;req=diIuEcF6mINYXfMW3nq%2BgfLwR8I%2BShaORNkg29mpwBVu31d5oDGT%2BVzhSQb2%0Ax9LhGWH9wVi5UYKq1QVqW8yHDCc%3D%0A" alt="Component Table for Fragrance Set showing Shampoo, Conditioner, and Perfume each with default usage 1."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_d1208ed571"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 233px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 233px;"><p class="no-margin">The component table does not appear after selecting Composite</p></td><td><p class="no-margin">Click 'Save' first. The component table only appears after you save the product with the Composite inventory type selected.</p></td></tr><tr><td style="width: 233px;"><p class="no-margin">A component does not appear when I search for it</p></td><td><p class="no-margin">The component must exist as a separate product in your BackOffice with 'Track Stock Level' ticked. Create it first, then try again.</p></td></tr><tr><td style="width: 233px;"><p class="no-margin">Stock is deducting too much or too little</p></td><td><p class="no-margin">Check the default usage values. Make sure the unit matches between the ingredient and the composite product (e.g., both in kg or both in litres).</p></td></tr><tr><td style="width: 233px;"><p class="no-margin">Stock is deducting twice for the same ingredient</p></td><td><p class="no-margin">Do not enter usage for the same ingredient in both the Default Usage column and a modifier option column. Use one or the other.</p></td></tr><tr><td style="width: 233px;"><p class="no-margin">Composite inventory is not deducting stock for QR Order and Pay orders</p></td><td><p class="no-margin">Composite inventory only works with POS orders. It is not supported for QR Order and Pay or Beep Delivery.</p></td></tr><tr><td style="width: 233px;"><p class="no-margin">I sell weighed items (for example, fish by kg) and I am not sure what unit to use</p></td><td><p class="no-margin">Pick one unit per ingredient product and keep composite default usage in the same unit. If you buy in kg and sell in kg, use kg everywhere. If you need piece and weight mixed, plan separate ingredient rows or get help from support to design the cleanest setup.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f87f0de6b9"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. What is the difference between simple and composite inventory?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Simple inventory tracks a product's stock level directly (e.g., 50 bottles of shampoo). Composite inventory tracks the ingredients or components inside a product, so selling the product deducts from the ingredient stock instead.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I use composite inventory for products with modifiers?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. You can set ingredient usage per modifier option. For example, a burger with 'Double Patty' can deduct 2 patties instead of 1. See the <a href="https://care.storehub.com/en/articles/14594446-how-to-set-up-and-use-composite-inventory#h_5e7423a279" target="_blank" class="intercom-content-link">section</a> above.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Does the default usage have to be a whole number?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. You can use decimals up to 3 decimal places. For example, 0.01 kg of coffee beans per cup, or 0.063 bottles per shot.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can I see how stock moved after a sale?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Open the product in BackOffice and use the Audit Trail to see movements by store and date. See full steps <a href="https://care.storehub.com/en/articles/5726821-how-to-set-up-and-track-product-inventory" target="_blank" class="intercom-content-link">here</a>.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Does composite inventory work with QR Order and Pay or Beep Delivery?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Composite inventory only applies to POS orders. Online orders through QR Order and Pay or Beep Delivery do not trigger composite stock deductions.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. Can I track an ingredient across multiple composite products?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. The same ingredient (e.g., 'Milk') can be a component in multiple composite products (e.g., 'Coffee', 'Milkshake', 'Cappuccino'). Each sale deducts from the same milk stock.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. I have two menu items that use the same chicken stock. How do I count stock once?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Create one ingredient product (for example, 'Chicken - raw') with simple inventory. Link that ingredient as a component on every composite sellable item that uses it. Stock take and daily counts happen on the ingredient product.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?<br>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b><br>​<i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
