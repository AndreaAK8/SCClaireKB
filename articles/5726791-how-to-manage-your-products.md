# How to Manage Your Products

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726791` |
| Public URL | https://care.storehub.com/en/articles/5726791-how-to-manage-your-products |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:25 UTC |
| Last updated in Intercom | 2026-04-24 08:19 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **3,094** |
| Share of all FIN citations | 9.66% |
| Resolution rate (FIN resolved on own) | **66.2%** |
| Routing rate (FIN routed to human) | 14.1% |
| Abandon rate (customer abandoned) | 0.8% |
| Resolved count | 2,049 |
| Routed count | 435 |
| Abandoned count | 25 |
| Rated by customer | 406 convs |
| Average rating | 4.27 / 5 |
| Bad ratings (1-2) | 30 |
| Good ratings (4-5) | 339 |
| Avg FIN messages per conv | 12.1 |
| Avg customer messages per conv | 7.8 |
| First cited | 2025-11-20 01:57 UTC |
| Last cited | 2026-05-20 13:46 UTC |

## Description

Step by step guideline on how to add products.

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants who need to add, update, or remove products from their inventory, either one by one or in bulk using a CSV file. This guide is for F&amp;B, retail, and service businesses.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_f11c62bb87"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180349/6487f12caf2f782e0277f9eaac86/asynccode?expires=1779472800&amp;signature=a530dcb429f37931ad0149dcb074f76f4f4daf6e72efe210ea6ac9b6d2aa0d53&amp;req=dSgkFsh2nYJbUPMW3nq%2BgRRYuR9lARi7xaWLvBEzT1P9udkTd%2B6V1G8JDKBP%0AiTUkzoOutwL598yTPysQJLSJmm4%3D%0A" width="659"></div><p class="no-margin"></p>
<p class="no-margin">This comprehensive guide will show you how to manage your products in the StoreHub BackOffice. You'll learn how to add individual products, import many products at once using a CSV file, update existing products (both manually and in bulk), and delete products. Proper product management is key to accurate sales, inventory tracking, and a smooth checkout experience.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_80761a7a98"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Product Information: Have all product details ready, such as names, prices, categories, and stock levels.</p></li></ul><ul><li><p class="no-margin">CSV Template (for bulk import): If importing, download the latest StoreHub CSV template from your BackOffice.</p></li></ul><ul><li><p class="no-margin">Display Price Setting: Be aware of your 'Display Price' setting (tax-inclusive or tax-exclusive) as this affects how prices are entered and shown.</p></li></ul><ul><li><p class="no-margin">Unsupported Features for CSV Import:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Composite Inventory (products made of other products).</p><p class="no-margin"></p>
</li><li><p class="no-margin">Single &amp; Multiple Choice Modifiers (e.g., 'add cheese', 'extra sauce').</p><p class="no-margin"></p>
</li><li><p class="no-margin">Products not tracking stock levels, or unspecified variants.</p></li></ul></li></ul><ul><li><p class="no-margin">CSV File Rules: Do not delete or hide any columns in the CSV file. When updating existing products, ensure the 'SKU' column has valid and unique entries to prevent errors.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e3b3822717"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<h2 id="h_afc8cf63f5"><b>Add a Single Product Manually</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In your StoreHub BackOffice, go to 'Products', then tap '+ Add Product'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180399/5f3971e0dd214aad7075cdd9eb45/asynccode?expires=1779472800&amp;signature=296b8a3385cc54e952e1418d475096f5da24714e5009e266750e0d20001e109d&amp;req=dSgkFsh2nYJWUPMW3nq%2BgYHh9cWQ5KvH2A1iHDnJWDQwkKyMsgQBUXkdV9U7%0AoGwpsG24%2F%2B4Rv3iZ0tgpPdZukpw%3D%0A" alt="The StoreHub BackOffice menu showing 'Products' and the 'Add Product' button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Fill in the essential product details:</p><p class="no-margin"></p>
<p class="no-margin">a. 'Product Name': The name of your product (e.g., 'Espresso', 'T-Shirt').</p><p class="no-margin"></p>
<p class="no-margin">b. 'SKU': A unique code for your product (optional, but recommended for inventory tracking).</p><p class="no-margin"></p>
<p class="no-margin">c. 'Category': Assign the product to a category (e.g., 'Coffee', 'Apparel').</p><p class="no-margin"></p>
<p class="no-margin">d. 'Product Tags':<b> </b>Add multiple keywords to group the product (e.g., 'Western', 'Food', 'Promo Item').</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830185449/c373aeed381b86b66a8d99b6f084/asynccode?expires=1779472800&amp;signature=854eeb854da2993e688514f321b505cf0202ddb9c041329aff912a5e8779b6cc&amp;req=dSgkFsh2mIVbUPMW3nq%2BgRboYuPTmoKcFgC1uZRweZcTjP%2Fvc8iLS5zn8tNK%0AHikM5VNeiqT8YDVyCiLKtwXD7fU%3D%0A" alt="The 'Add Product' form showing fields for product name, category, Product Tags and SKU."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Optional Settings:</p><ul><li><p class="no-margin">'Product Image': Upload a clear image of your product. The images should ideally be 800px * 800px.</p></li></ul><ul><li><p class="no-margin">'Supplier': Assign a supplier to the product.</p></li></ul><ul><li><p class="no-margin">'e-Invoice Product Classification Code': For MY only. For more details, read this <a href="https://care.storehub.com/en/articles/9463916-how-to-set-up-manage-e-invoice-settings#h_ebde75b78b" target="_blank" class="intercom-content-link">article</a>.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830187509/e2e86f7d1e6676fceba031aadddc/asynccode?expires=1779472800&amp;signature=19b916dd0377324943be1cd6337b26f56c500d904b4e23da59d5b5c02b1e8563&amp;req=dSgkFsh2moRfUPMW3nq%2BgSbodXgf46qyTAmO1U6NItxIz6yqY6YvTCjqFMqD%0A4M9P1uwhs8UYcqcKDfXwnxxsivc%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Price': The selling price of the product.</p></li></ul><ul><li><p class="no-margin">'Cost Price': The cost you pay for the product (for profit reporting).</p></li></ul><ul><li><p class="no-margin">'Tax Code': Select the applicable tax code for this product.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830188160/f3c5e9be619c5a0745c65d6a8d6d/asynccode?expires=1779472800&amp;signature=4be510e223a81a3e152b2baf0ca286d40a8e33b557d765f34160814286376f4b&amp;req=dSgkFsh2lYBZWfMW3nq%2BgfVZ8kY1Gsgii5ZWBxGntgsG%2B36oEKSRg9a8lTcS%0A1y8WKIqSf6Gsbc02ehHaNxQumVM%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Barcode': Enter or scan the product's barcode. Refer to this <a href="https://care.storehub.com/en/articles/5726806-product-set-up-how-to-set-up-barcodes" target="_blank" class="intercom-content-link">article</a> for more information on how to setup barcodes.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830188536/7323ab4adcb5bb8af33a3ed70205/asynccode?expires=1779472800&amp;signature=d2dd94990f03075f7cc4d7e3cfd910d41ad91beedd7787e0283d9658274c36f9&amp;req=dSgkFsh2lYRcX%2FMW3nq%2BgS2bNo7vpjwIbzB20m47%2FSLjWYMentqQ0108v880%0AJwrAYZ1%2BvxvbXxmLVmUkBO72ZEk%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Modifiers': Tick this box to add customizations or add-ons (e.g., 'Extra Cheese', 'No Onion'). Refer to this <a href="https://care.storehub.com/en/articles/6243111-product-settings-how-to-set-up-product-modifiers" target="_blank" class="intercom-content-link">article</a> for more details.</p></li></ul><ul><li><p class="no-margin">Retail and Wholesale Pricing: Use Modifiers to distinguish pricing options (e.g., for retail and wholesale tiers). Create a Modifier with different price levels for easier customer selection.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830188958/98df7e331c310a02cc8effc09518/asynccode?expires=1779472800&amp;signature=1fd8fd689723d0547176fe9ee01ec28ac2c300a1c2644747910a2f7dde7aa66f&amp;req=dSgkFsh2lYhaUfMW3nq%2BgR3S5y11Dd6E%2B6gUDGZ6sThGWLWwstDv43BAD1r4%0AXe56%2BJHrCG18819LkLWZK%2BOcjiU%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Track Stock Level': Check this box if you want StoreHub to manage the quantity of this product.</p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830189243/1264bee7a3b3c499735475ef616b/asynccode?expires=1779472800&amp;signature=37f1c68234e547cc4820a812c6ffdfd29525221d1798597baa5beb8c3f20804b&amp;req=dSgkFsh2lINbWvMW3nq%2BgeYDvgqf1tCnu7lg6VqXCj6JJbL%2BcDRrp7YMxzU9%0AZV%2BE2PqXMewtHsg59SSdiIM3yq4%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Inventory': Check this box if you want to have the inventory level of your item tracked.</p><p class="no-margin"></p>
<ul><li><p class="no-margin">'Quantity' - Current stock level of product.<br>​</p></li><li><p class="no-margin">'Warning Stock Level' - When your product reaches this Warning Stock Level, it appears in Supply Needs. <a href="https://care.storehub.com/en/articles/5726821-products-set-up-supply-needs" target="_blank" class="intercom-content-link">Supply Needs</a> help you to keep track of items that need to be restocked.<br>​</p></li><li><p class="no-margin">'Ideal Stock Level' - The ideal level of inventory that you wish to have for this item. When creating <a href="https://care.storehub.com/en/articles/5726834-how-to-manage-purchase-orders" target="_blank" class="intercom-content-link">Purchase Orders</a>, StoreHub will suggest the amount to order based on this number.</p></li></ul></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830190441/cbb51a3831b3cd203e6165b0d26d/asynccode?expires=1779472800&amp;signature=378fdf4e39f326484c6e560cbfcdddd527ed358878419bdc4d867072ceb39516&amp;req=dSgkFsh3nYVbWPMW3nq%2BgWVa09%2FNu9gJREReFTfSwxv3h71NE0H19a1hohYV%0A0gFqvtquSwtzJSVGCWgmunQ3U14%3D%0A"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Inventory Types': There are a few different Inventory Types</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 186px;"><p class="no-margin"><b>Inventory Type</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Clarifications</b></p></td></tr><tr><td style="width: 186px;"><p class="no-margin"><b>Simple Inventory</b></p></td><td><p class="no-margin">1. With a Simple Inventory, you can track your stock levels in the simplest and most basic method. This is particularly useful if all you need is to track the particular stock levels of a product.</p><p class="no-margin"></p>
<p class="no-margin">2. For more on setting up a Simple Inventory, click <a href="https://care.storehub.com/en/articles/5726813-products-set-up-simple-inventory" target="_blank" class="intercom-content-link">here</a>.</p></td></tr><tr><td style="width: 186px;"><p class="no-margin"><b>Composite Inventory</b></p></td><td><p class="no-margin">1. With a composite inventory, you can bundle products you already have in the inventory together to make a set. It can be useful for fractional stock tracking. Additionally, you can use it for ingredient/component tracking.</p><p class="no-margin"></p>
<p class="no-margin">2. For more on setting up a Composite Inventory, click <a href="https://care.storehub.com/en/articles/5726824-product-settings-how-to-set-up-composite-inventory" target="_blank" class="intercom-content-link">here</a>.</p></td></tr><tr><td style="width: 186px;"><p class="no-margin"><b>Serialised Inventory</b></p></td><td><p class="no-margin">1. With a Serialised Inventory, you're able to add serial numbers to products that require them. Track serialised items in your inventory, identify sold items for recall and warranty purposes or even use them for vouchers that are numbered.</p><p class="no-margin"></p>
<p class="no-margin">2.For more on setting up a Serialised Inventory, click <a href="https://care.storehub.com/en/articles/5726806-product-set-up-how-to-set-up-barcodes" target="_blank" class="intercom-content-link">here</a>.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<ul><li><p class="no-margin">'Kitchen Station': Set this up if you run an F&amp;B business and need to print order dockets to the kitchen. Refer to this <a href="https://care.storehub.com/en/articles/5726888-how-to-set-kitchen-stations-in-backoffice-and-register" target="_blank" class="intercom-content-link">article</a> for more details.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save'. Your new product has now been added to the BackOffice.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180411/e8a59c3b0c411e0ebe5c4a590a25/asynccode?expires=1779472800&amp;signature=b1023f59004875ab687d2c765562e5811c28d810b889792220bf004516185880&amp;req=dSgkFsh2nYVeWPMW3nq%2BgZsbH36SGb3E7wExQ8N49usBPeF%2Frv2wmXc2jARh%0Av2KXMCf%2FrL0ZrQ%2BKo9A11%2FmX6q4%3D%0A" alt="The 'Save' button at the bottom of the 'Add Product' form."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Tap 'Save and Create Another' to continue adding more products.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_7c7410aa1e"><b>Add Products for QR Order and Pay and Online Sales</b></h2><p class="no-margin"></p>
<p class="no-margin">Only products explicitly marked for QR Order and Pay appear on the customer's menu.</p><p class="no-margin"></p>
<p class="no-margin">1. In 'Products', click 'Add Product' (or open an existing product).</p><p class="no-margin"></p>
<p class="no-margin">2. Fill in the 'Product Name', 'Category', and add an image.</p><p class="no-margin"></p>
<p class="no-margin">3. Enter the 'Price' (used for in-store and QR Order &amp; Pay) and 'Online Price' if it differs (used for Beep Delivery).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2315418571/6a027ee6134298e3597bcab5620f/CleanShot%2B2026-04-23%2Bat%2B11_50_46-402x.png?expires=1779472800&amp;signature=4341948229e10fad5c55cb6bb7c313784614e4ec080d38fafd4b68f6a188bc20&amp;req=diMmE81%2FlYRYWPMW3nq%2Bgc6HMhPmWWsZLwLBBuwT9DtjUD%2B%2B1q0NzVbSmzqA%0AlhCOc9GS8wwSkheokjgUqXhCd1Y%3D%0A" width="1818" height="2523" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>In-store and QR Order &amp; Pay share the same price. Online (Beep Delivery) often has a slight markup to cover transaction fees.</i></p></li></ul><ul><li><p class="no-margin"><i>If you track stock, enter whole numbers. Decimals are not supported for inventory quantity.</i></p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2309711545/1078e27cc7e43a9f715015c5faf4/CleanShot+2026-04-23+at+11_53_58%402x.png?expires=1779472800&amp;signature=cfce8efca7d1ea95adf1506716fb417cc9a6db4b41e79f0c1bb55b40c8603c6c&amp;req=diMnH85%2FnIRbXPMW3nq%2BgfX4eTXQMMqA2jCWiTzD0aH2sPfeWxSMcDDhjAni%0AvEX6As1tGunbuL0T3%2FC4t7ZM1ws%3D%0A" width="1756" height="764" style="height: auto;"></div></div><p class="no-margin"></p>
<p class="no-margin">4. Save the product, then open the 'Online Info' tab.</p><p class="no-margin"></p>
<p class="no-margin">5. Tick 'QR Order and Pay/Delivery' to make the product available on those channels.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2315418575/e9be0747fe3d543ec4804ced9f39/CleanShot%2B2026-04-23%2Bat%2B11_55_04-402x.png?expires=1779472800&amp;signature=1f0b6c42b16fbe1c5fd9277bfe923db6095624d603974d8d58c6c0f46851f243&amp;req=diMmE81%2FlYRYXPMW3nq%2BgcxtgK2zAhyLKBDiOnbY7V7ax1SiYbV2O1sThpf%2F%0A7MO19Q5scVtjSoY0OFkQUQOTFGQ%3D%0A" alt="Product Online Info tab showing the QR Order and Pay and Delivery channel checkbox ticked." width="1822" height="1408" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_83a24064ae"><b>Import Products Using a CSV File (Bulk Upload)</b></h2><p class="no-margin"></p>
<p class="no-margin">This method is ideal for adding many products at once or for making bulk updates.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_d305f9cb98"><b>Download the StoreHub CSV Template</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your StoreHub BackOffice, go to 'Products', then tap 'Import CSV'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180355/0ab728d970608d80e39505c13267/asynccode?expires=1779472800&amp;signature=ae2b131fe56ea845902f3193ffba7268ff03860cf098d8ca53fea01afe38750b&amp;req=dSgkFsh2nYJaXPMW3nq%2BgTA3Vt8DyegGYck1Vy5PHaGWPZneRTsoAj15%2FFaB%0AaGCjZUpCilAaDr0%2FTbl%2FO10738A%3D%0A" alt="The StoreHub BackOffice menu showing 'Products' and the 'Import CSV' button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. On the 'Import CSV' page, tap 'Download template'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180418/0aec0b4656c272d20a5a33e38aba/asynccode?expires=1779472800&amp;signature=ad8261067771b6351a4cd1b8c6202c6ed2b951979e2c5adad96fd86eb2eb14d4&amp;req=dSgkFsh2nYVeUfMW3nq%2BgdsLcSRuUYa3CLTW%2FwCgndhL2dd8c9%2BV5iSUJKBJ%0ANb3K9DGoRkI0kIaNmaDU0vJYFqo%3D%0A" alt="The 'Import CSV' page with the 'Download template' button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_3a97d3c174"><b>Prepare Your CSV File</b></h3><p class="no-margin"></p>
<p class="no-margin">1. Open the downloaded CSV file using spreadsheet software like Microsoft Excel, Google Sheets, or Open Office.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180386/f2d243b5550f15420d227ce76180/asynccode?expires=1779472800&amp;signature=11b1ad4d35ece955c68af41bfc165b5dc4083b27490852e911493e795404cc00&amp;req=dSgkFsh2nYJXX%2FMW3nq%2BgU5Ht6QcMdnsUyk449RPs0zRphrxuaMPFkEhf0o0%0A%2F%2FIu4LLyeEaCe7l%2Bg5Qec9KxZb0%3D%0A" alt="The StoreHub product import CSV template opened in a spreadsheet program."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Add your product information to the CSV file. Each row represents a product or a product variant.</p><p class="no-margin"></p>
<p class="no-margin">a. 'Product Name': Required.</p><p class="no-margin"></p>
<p class="no-margin">b. 'SKU': Unique identifier. Essential for updates.</p><p class="no-margin"></p>
<p class="no-margin">c. 'Price': Selling price.</p><p class="no-margin"></p>
<p class="no-margin">d. 'Category': Product category.</p><p class="no-margin"></p>
<p class="no-margin">e. 'Track Stock Level': '1' or '0'.</p><p class="no-margin"></p>
<p class="no-margin">f. 'Cost Price': Your cost for the product.</p><p class="no-margin"></p>
<p class="no-margin">g. 'Barcode': Product barcode.</p><p class="no-margin"></p>
<p class="no-margin">h. 'Tax Code': Name of the tax code.</p><p class="no-margin"></p>
<p class="no-margin">i. 'Variant Name 1', 'Variant Value 1': Use these columns to define product variants (e.g., 'Size', 'Small'). You can use up to 3 variant sets.</p><p class="no-margin"></p>
<details><summary><p class="no-margin"><b><i>Setting Retail and Wholesale Pricing with Variants (Click to expand)</i></b></p></summary><div class="collapsible-section-content"><p class="no-margin"></p>
<ol><li><p class="no-margin">In BackOffice, go to 'Products', create a product or edit an existing one.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Enable <i>Track Stock Level</i> and <i>Has Variants</i> under Inventory &amp; Variants.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Add a variant group (e.g., 'Retail' or 'Wholesale') in the Variants section and specify distinct pricing.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Save the product to finalize.</p></li></ol></div></details><p class="no-margin"></p>
<p class="no-margin">j. 'Product Type': 'Standard', 'Variant', or 'Composite'.</p><p class="no-margin"></p>
<p class="no-margin">k. 'Description': Product description.</p><p class="no-margin"></p>
<p class="no-margin">l. 'Minimum Stock Level': For low stock alerts.</p><p class="no-margin"></p>
<p class="no-margin">m. 'Reorder Quantity': Quantity to reorder.</p><p class="no-margin"></p>
<p class="no-margin">n. 'Supplier': Product supplier.</p><p class="no-margin"></p>
<p class="no-margin">o. 'Stock Level': Current quantity in stock.</p><p class="no-margin"></p>
<p class="no-margin">p. 'Store': If you have multiple stores, specify which store the stock level applies to.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830197477/7f56f419475445e36ce59f22b9d4/asynccode?expires=1779472800&amp;signature=9308f1c8fdd312f4e84ba1584b32ed4f9a9c9cd91e1562620cabee3e1956a6a9&amp;req=dSgkFsh3moVYXvMW3nq%2BgVHpdGpXToezEOhvXgyZr4u6%2Bkpb0nNNQh0FC7mp%0Ad2wEnd%2FUSGkFPqLOLZWLvMxqERY%3D%0A" alt="A CSV file with example product data, including product names, SKUs, prices, and variant information."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Save the file in CSV format.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_f3f94bc74d"><b>Upload Your CSV File</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your StoreHub BackOffice, go to 'Products', then tap 'Import CSV'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180395/b8c4926e936e37de7f99ebcd4f90/asynccode?expires=1779472800&amp;signature=bdbbb5c7c049f5e1044d1b5c5fc10fbb2754a483c8ff9d1c98a8086f246f3a38&amp;req=dSgkFsh2nYJWXPMW3nq%2BgWMsv77h4SwQtR34e%2Bzcar%2B6x1K8%2BXghvD1wfE22%0AP5nrq3Yrv5Y%2BT6VDS1P6DAGo3%2BY%3D%0A" alt="The StoreHub BackOffice menu showing 'Products' and the 'Import CSV' button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. On the 'Import CSV' page, tap 'Select File' and choose the CSV file you just saved.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180378/d8309a7b486a6aeeefd76345c25f/asynccode?expires=1779472800&amp;signature=7c44964ab7d7efbc8a794fc8efb6620c0f7b69b62833c46263d54f281a359646&amp;req=dSgkFsh2nYJYUfMW3nq%2Bge8RH6V7%2BYJ%2B1nfQZ0RSuaC%2BmYskiJFZQHN44Bhk%0A1egDRj8%2FnMihWw1XOheUOol68B8%3D%0A" alt="The 'Import CSV' page with the 'Select File' button to upload a CSV file."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Tap 'Import' to upload your products. StoreHub will process the file, and your products will be added or updated.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180422/c98a4a3f340668f043cfac34411f/asynccode?expires=1779472800&amp;signature=833e0202fb557eddb1c3d67dc2b31460272eee555430ae05a4d5c2fa502f1964&amp;req=dSgkFsh2nYVdW%2FMW3nq%2BgUpmtSKp%2B%2FNYC6nh88hBWiaRFA%2BIoVpG2DSgD%2FAa%0AaYxAKNuW4D2TmK16CabTyrH5g3Q%3D%0A" alt="The 'Import' button on the 'Import CSV' page to start the product import process."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_38dff8e5ad"><b>Edit Existing Products Manually</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In your StoreHub BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180364/5066a6662b9b762b88867a4934cd/asynccode?expires=1779472800&amp;signature=490b8f2b5aa9276682bcf0f31b64894320cd1dd03e5e839e4160c801f5026292&amp;req=dSgkFsh2nYJZXfMW3nq%2BgadaJZ1Z6yaIlnsq9wetd7PYm4vCgmAVgWe2HwI5%0AK3jBI0yI%2Bpuk3QKkWrTBl0pTD%2F0%3D%0A" alt="The StoreHub BackOffice menu showing 'Products' highlighted."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Find the product you want to edit in the list and tap on its name.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180381/1574910ce6ddb960417b61aa2a00/asynccode?expires=1779472800&amp;signature=a5b7a5c21cdef3abf4d849b9b8ffbb15f08fecd0027a3f6e6bb12f779a7968a1&amp;req=dSgkFsh2nYJXWPMW3nq%2Bgdjza7KIcVli5XbwN1hULdCuW6EbKujyuQ7gqewf%0AhMaZBrUHwJyhTQzHNlOvLKxyrMs%3D%0A" alt="A list of products in the BackOffice, with one product selected to open its details."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Update any of the product details as needed (e.g., 'Price', 'Category', 'Stock Level', 'Description').</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180408/431af4239c41c98f441c937b1aa1/asynccode?expires=1779472800&amp;signature=fc544cafae9375e8ef0f55168697c7c0e038d286cd6a554bad5adb82d9d9b3df&amp;req=dSgkFsh2nYVfUfMW3nq%2BgecEtqIE4yFVYgGvGK9J39DO884cVYNPx8bbnw%2Fr%0A140prWgl%2F1Q%2Ft9E8BSXCKHF25WM%3D%0A" alt="The product details page showing editable fields like price, category, and stock level."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<details><summary><h4 id="h_d0b3b2eef4"><b><i>Changing the Price of an Item (Click to expand)</i></b></h4></summary><div class="collapsible-section-content"><p class="no-margin"></p>
<p class="no-margin">To update the price of an item in StoreHub:</p><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<p class="no-margin">2. Select the specific product you want to edit.</p><p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Pricing' section and adjust the price as needed.</p><p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save' to confirm your update.</p><p class="no-margin"></p>
<p class="no-margin">5. Sync your POS system to reflect the updated pricing.</p><p class="no-margin"></p>
<h4 id="h_5067be2a88">Syncing Updates to POS Systems</h4><p class="no-margin"></p>
<p class="no-margin">To ensure the price update reflects on your POS registers:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">After saving the changes in BackOffice, open the StoreHub app on your POS register.</p></li></ul><ul><li><p class="no-margin">Tap the <b>Sync</b> button. This action fetches all recent changes from BackOffice, including price updates, to your POS system. Once synced, any items added to checkout will reflect the updated price.</p><p class="no-margin"></p>
</li></ul><h4 id="h_d6bedba656">Impact on Connected Systems (Aggregators)</h4><p class="no-margin"></p>
<p class="no-margin">Price updates in BackOffice automatically apply to connected aggregators, such as third-party delivery platforms. Ensure your BackOffice updates are correctly saved and synced to push changes across these systems.</p><p class="no-margin"></p>
</div></details><p class="no-margin"></p>
<details><summary><h4 id="h_41309c94ad"><b><i>Updating Prices via CSV (Click to expand)</i></b></h4></summary><div class="collapsible-section-content"><p class="no-margin"></p>
<p class="no-margin">To update prices using a CSV file:</p><p class="no-margin"></p>
<p class="no-margin">1. Export your product list from StoreHub BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">2. Open the CSV file in a spreadsheet application like Excel or Google Sheets.</p><p class="no-margin"></p>
<p class="no-margin">3. Locate the 'Tax-Exclusive' column for offline prices and the online price column (usually towards the end of the file). Edit only the relevant columns.</p><p class="no-margin"></p>
<p class="no-margin">4. Save the file in CSV format, ensuring the formatting remains intact.</p><p class="no-margin"></p>
<p class="no-margin">5. Re-import the file into StoreHub BackOffice using the 'Update Inventory' option during the import process.</p></div></details><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save' to apply your changes.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180373/63fae8f9ee73403447c1445a4ed8/asynccode?expires=1779472800&amp;signature=9c6a33997b199b5018aa90626d2e2d5605963e1659f2ed0d9254c1636a85125c&amp;req=dSgkFsh2nYJYWvMW3nq%2BgflNeFdlfP60%2BUDCcZh2AjoKRXidJwUybi2TiZoM%0AalnpL1MrA%2BFNYu45uiFpGc0PMnU%3D%0A" alt="The 'Save' button at the bottom of the product details page."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_45f517fbfa"><b>Update Products in Bulk Using CSV</b></h2><p class="no-margin"></p>
<p class="no-margin">This is useful for changing prices, stock levels, or other details for many products at once.</p><p class="no-margin"></p>
<p class="no-margin">1. Export Products to CSV:</p><ul><li><p class="no-margin">In your BackOffice, go to 'Products', then tap 'Export'. This will download a CSV file of your current products.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830204422/7d00215fd97db2ba6394e0196df8/asynccode?expires=1779472800&amp;signature=0a9b0b547c88fddc7af2547b8bb5065fa062319ecda6d5476e9dbbb1e2a347dd&amp;req=dSgkFst%2BmYVdW%2FMW3nq%2BgWVRtPqJO%2B0CYfP5o1tD27t5uHGk7r5445Q4j4YH%0A9tXvez6islAiybIdlBaMZlu9N2w%3D%0A" alt="The StoreHub BackOffice menu showing 'Products' and the 'Export' button to download product data."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Edit and Modify:</p><ul><li><p class="no-margin">Open the exported CSV file. Make your desired changes (e.g., update prices, adjust stock levels).</p></li></ul><ul><li><p class="no-margin">Locate the 'Tax-Exclusive' column for offline prices and the online price column. Edit only the columns corresponding to the prices you want to update.</p></li></ul><ul><li><p class="no-margin">Ensure the 'Update Inventory' option is selected during the import process to apply changes correctly.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830205965/effd0b0a99be74d6deafb90050c1/asynccode?expires=1779472800&amp;signature=32e9e49cfc886a66d7550b56e80e6007bc17d2c12b7d8fd2a12359450df3247d&amp;req=dSgkFst%2BmIhZXPMW3nq%2BgdVmSuUdL9WK68Nd8CDirR8syVARaETdP360cShT%0A4cFHc5LR77JLY2%2FwT1JYqgzSejw%3D%0A" alt="An exported product CSV file with updated prices for several products."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Important Notes:</i></b></p><ul><li><p class="no-margin"><i>Do not change the 'Product ID' or 'SKU' columns for existing products, as these are used to match and update the correct items.</i></p></li></ul><ul><li><p class="no-margin"><i>Avoid duplicate SKUs or barcodes, as these will cause conflicts during the import process.</i></p></li></ul><ul><li><p class="no-margin"><i>Ensure the Product ID column is intact and unaltered to prevent mismatches or errors.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">3. Save the File:</p><ul><li><p class="no-margin">Save the updated file in CSV format, ensuring the formatting remains intact.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">4. Re-import the CSV File:</p><ul><li><p class="no-margin">Import the updated CSV file back into StoreHub BackOffice. Use the 'Update Inventory' option during the import process.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830207647/b35474d28d274e58e52fe049ec76/asynccode?expires=1779472800&amp;signature=32ad4c2999282e97f99241cefac02eaba6902e287c911c8461f8cfe373b106fc&amp;req=dSgkFst%2BmodbXvMW3nq%2Bga%2FViXN15d%2B4tMLHiNldolSO9z2EtFlbT0BE9E4%2B%0AQKrclNZgrfzLEaEqKZQd3%2BaO8lg%3D%0A" alt="The 'Import CSV' page ready to upload the modified product CSV file."></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_f72f1f3f03"><b>Delete Products</b></h2><p class="no-margin"></p>
<h3 id="h_803b64273f"><b>Delete a Single Product Manually</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your StoreHub BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180396/3974be65799689f5f772b5de67db/asynccode?expires=1779472800&amp;signature=b51d169faba588ced7d0e314b8498aea687d051eefa63991df31532034c620f6&amp;req=dSgkFsh2nYJWX%2FMW3nq%2Bga%2FE9Vi6CQjrvcpC9Lyxgbag0TBRqJv4Nc%2ByqyA0%0ABvYpgQvaIKFUo8VaIVFdWXwveGA%3D%0A" alt="The StoreHub BackOffice menu showing 'Products' highlighted."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Find the product you want to delete and tap on its name.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180392/3fe7dfe362e86b09ef6569825736/asynccode?expires=1779472800&amp;signature=04b9da3695c918990ecd2fde59480b268afd2e4e3bfc8246f00f266a3517178d&amp;req=dSgkFsh2nYJWW%2FMW3nq%2Bga338d5QtB74aDCZ12iAnjzvn%2FTKHTDmzHoWyTPv%0AO1yU0mITuwQ9Dr5rWB%2F0L5tQ2hk%3D%0A" alt="A list of products in the BackOffice, with a specific product selected."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the bottom of the product details page. You will find a 'Delete' button. Tap this button.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180370/0f35c73e7bdc0f936734842b8156/asynccode?expires=1779472800&amp;signature=a68c00a133ce9283ecb06e7802494847c74911468f24b845b400eeda3526e133&amp;req=dSgkFsh2nYJYWfMW3nq%2BgY2XXbVrfrzuIRwPpeHp2%2BBzoTzX%2BZ1Eli4f7C4o%0Aq1cDj2dNIQyqRD%2FUj0LJokxz6bk%3D%0A" alt="The bottom of the product details page showing a"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. A confirmation message will appear. Tap on 'Delete' to confirm the deletion.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/1830180365/8981a336c99ad8909651dd7c45aa/asynccode?expires=1779472800&amp;signature=f9babbc6e15f07d63a9eb9682625f7c40c357cc1e3affdbf1f77238941f60a11&amp;req=dSgkFsh2nYJZXPMW3nq%2Bgb7MW6uaC9kZv5TbtfWRFOQNTgufGzC%2Be6PNAl2P%0Ax8L9ClcIdk1qvA67ArCdMWOBdms%3D%0A" alt="A confirmation pop-up asking to confirm product deletion."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Deleting a product is permanent and cannot be undone. Ensure the product is no longer needed before proceeding.</i></p></li></ul></div><p class="no-margin"></p>
<h3 id="h_72fc2572bb"><b>Delete Products in Bulk Using CSV</b></h3><p class="no-margin"></p>
<p class="no-margin">To delete many products at once, export your product list, remove the rows you want deleted, and re-import the file. For full step-by-step instructions, see <a href="https://care.storehub.com/en/articles/6153934-product-set-up-how-to-upload-product-description-online-price-using-csv" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_bba61ae5c8"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 225px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Products not appearing on POS app after adding/importing.</p></td><td><p class="no-margin">After adding or importing products in BackOffice, open your StoreHub POS app, go to the main menu, and tap 'Sync' twice to pull the latest product data.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">CSV import fails or shows errors.</p></td><td><p class="no-margin">Important:</p><p class="no-margin">The system validates the entire file before uploading. If there is even one validation error, no products (including the correct ones) will be uploaded.<br>​</p><p class="no-margin">Check your CSV file carefully: Ensure all required columns are filled, no columns were deleted, and the data format is correct (e.g., 'TRUE'/'FALSE'). Make sure 'SKUs' are unique for new products. Download a fresh template if unsure.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Product prices are incorrect after import.</p></td><td><p class="no-margin">Verify your 'Display Price' setting in 'Settings' &gt; 'General' (tax-inclusive or tax-exclusive) matches how you entered prices in your CSV file.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Prices Not Updating on the POS</p></td><td><p class="no-margin">Check if a Price Book assigned to all customers is active (e.g., a price book set for "All Customers"). If applicable, update the price in this price book or remove it if it duplicates base prices, then sync the POS again to apply changes.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Old Prices Still Showing in Checkout</p></td><td><p class="no-margin">Remove the item from the checkout or cart. Tap the Sync button on the POS to fetch the latest updates, then add the item back to ensure the new price is applied.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Trouble editing product price through the app?</p></td><td><p class="no-margin">Try force restarting the app: Swipe away all running applications, reopen StoreHub, and log in using your PIN before retrying.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Duplicate SKUs or Barcodes</p></td><td><p class="no-margin">Ensure all SKUs and barcodes are unique before re-importing. Duplicates will cause conflicts and prevent the import.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Missing Product ID Column</p></td><td><p class="no-margin">The Product ID column is essential for matching and updating existing products. Do not remove or alter this column.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">General Import Errors</p></td><td><p class="no-margin">Download the error file provided by StoreHub, review the issues listed, and correct them before attempting to re-import.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_385fdc4564"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Can I update products by importing the CSV?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, you can! If you've uploaded a CSV with SKUs that match the SKUs that are already in the system, the existing SKUs in your BackOffice will be overwritten with the new ones that you uploaded.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>If you have varying quantities of stock throughout your outlets and don't want to overwrite them, you are able to delete the entire Quantity column in the CSV template; doing so will keep your current quantity levels intact.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. What happens if the SKUs in my CSV are new and not currently assigned to any products in the BackOffice?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Uploading new SKUs will create new products. If you don't want to add new products, ensure the SKUs you upload to match the SKUs that are in the BackOffice.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. If my existing product has multiple-choice variants and pictures when exporting the product CSV file to amend the price, will my multiple-choice variants and picture be erased?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Your multiple-choice variant and pictures will still remain. Only the data from the CSV file will overwrite the existing data. (EG. Price, Single-Choice variants, etc.)</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. How do I set my product price to be tax-inclusive or tax-exclusive?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Its simple! Go to your Settings in the BackOffice. On the General tab, scroll down to Display Price and select tax inclusive/exclusive.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. How do I organize products with extensive variants (e.g., prescription details)?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Use the CSV template, specifying a Parent SKU and individual SKUs for variants with fields like Variant Name 1 and Variant Value 1.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_relatedarticles">What's Next?</h1><p class="no-margin"></p>
<p class="no-margin">Once your products are set up, use these hubs to tailor them to your business:</p><p class="no-margin"></p>
<ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/6243111-product-settings-how-to-set-up-product-modifiers" target="_blank" class="intercom-content-link">How to Set Up Product Modifiers &amp; Variants</a> – add customisations and add-ons for F&amp;B, or size / colour versions for retail.</p></li></ul><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5726806-product-set-up-how-to-set-up-barcodes" target="_blank" class="intercom-content-link">How to Set Up Barcodes and Serial Numbers</a> – scan products at checkout, print labels, or track individual units by serial number.</p></li></ul><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5726824-product-settings-how-to-set-up-composite-inventory" target="_blank" class="intercom-content-link">How to Set Up and Use Composite Inventory</a> – track ingredients or components that make up a finished product.</p></li></ul><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5726844-product-set-up-how-to-create-price-books" target="_blank" class="intercom-content-link">How to Set Up Variable Pricing and Price Books</a> – create retail, wholesale, or member pricing tiers.</p></li></ul><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/6153934-product-set-up-how-to-upload-product-description-online-price-using-csv" target="_blank" class="intercom-content-link">How to Manage Products in Bulk and Export to CSV</a> – add, edit, or delete many products at once using a spreadsheet.</p></li></ul><ul><li><p class="no-margin"><a href="https://care.storehub.com/en/articles/5726803-stock-management-how-to-enable-fix-supplier-price" target="_blank" class="intercom-content-link">How to Manage Product Suppliers</a> – record supplier info and lock supplier pricing for purchase orders.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">contact support</a> for further assistance.</p><p class="no-margin"></p>
```
