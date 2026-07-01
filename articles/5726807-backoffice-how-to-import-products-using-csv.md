# BackOffice: How to Import Products Using CSV

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726807` |
| Public URL | https://care.storehub.com/en/articles/5726807-backoffice-how-to-import-products-using-csv |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:25 UTC |
| Last updated in Intercom | 2026-03-13 03:51 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **43** |
| Share of all FIN citations | 0.13% |
| Resolution rate (FIN resolved on own) | **53.5%** |
| Routing rate (FIN routed to human) | 18.6% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 23 |
| Routed count | 8 |
| Abandoned count | 0 |
| Rated by customer | 6 convs |
| Average rating | 4.17 / 5 |
| Bad ratings (1-2) | 0 |
| Good ratings (4-5) | 5 |
| Avg FIN messages per conv | 13.4 |
| Avg customer messages per conv | 8.3 |
| First cited | 2026-04-07 06:43 UTC |
| Last cited | 2026-05-20 07:10 UTC |

## Description

Import products into your BackOffice using CSV.

## Body

```html
<h1 id="h_bc02e069ba"><b>What You Will Learn in This Guide</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">A guide for you to input your products by using StoreHub's CSV import template.</p></li></ul><ul><li><p class="no-margin">Manage and update existing SKUs and product groups in bulk using CSV templates for advanced functionalities.</p></li></ul><hr><p class="no-margin"></p>
<h1 id="h_01408d813a"><b>Important Notes</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Scanning for multiple barcodes of the same product is now supported.</p></li></ul><ul><li><p class="no-margin">The following features are not supported by inventory import:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Composite Inventory.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Single &amp; Multiple Choice Modifier.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Products that are not Tracking Stock Level; unspecified variants.</p><p class="no-margin"></p>
</li></ul></li></ul><ul><li><p class="no-margin">Price in CSV will follow your Display Price setting in the Settings; General tab. Refer to this <a href="https://care.storehub.com/en/articles/5726849-how-to-set-tax-inclusive-or-tax-exclusive-prices" target="_blank" class="intercom-content-link">article</a> for more information.</p></li></ul><ul><li><p class="no-margin">Please do not delete or hide any columns in the CSV file, as this may affect the upload process.</p></li></ul><ul><li><p class="no-margin">When updating existing SKUs or variants in bulk, ensure the SKU column contains valid and unique entries to prevent overwriting errors.ss.</p></li></ul><hr><p class="no-margin"></p>
<h1 id="h_8184a59911"><b>Setting Up</b><br></h1><p class="no-margin">Before you begin the importing process, you will need to get some information ready:</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_e48ebc2dc9"><b>Information 1:</b></h2><p class="no-margin"><br>Set up your products as one of these three types; Standard, Variant, or Composite. </p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Types of Products</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Clarifications</b></p></td></tr><tr><td><p class="no-margin">Standard</p></td><td><p class="no-margin">A standalone product sold individually or without variants.</p></td></tr><tr><td><p class="no-margin">Variant</p></td><td><p class="no-margin">A product with multiple options, such as size or color, defined by attributes like Variant Name 1, Variant Value 1.</p></td></tr><tr><td><p class="no-margin">Composite</p></td><td><p class="no-margin">A product bundle that combines multiple products into one (e.g., a gift set).</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_e08f01a2b7"><b>Information 2:</b></h2><p class="no-margin"><br>The names of your products and their different variations like size or colour.</p><p class="no-margin"></p>
<h2 id="h_6ce05abdaf"><br><b>Information 3:</b></h2><p class="no-margin"></p>
<p class="no-margin">Check that the prices in your CSV matches your Display Price setting. It is either tax-exclusive or tax-inclusive. Read more about Display Price setting in this article.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Notes<b>: </b></i></p><ul><li><p class="no-margin"><i>Do keep all the decimal numbers.</i> </p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e19e2ad0aa"><b>How to Import Your Products</b></h1><p class="no-margin"></p>
<p class="no-margin">1. Download the StoreHub import CSV template from your BackOffice by going to Products, and clicking on Import CSV. </p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/1176177137/c30b3a91b72ede2cd4432fd7/asynccode?expires=1779408000&amp;signature=d7b2bd3e941c96ba9f89224f8de040e60959399ff81c77948c01dc576184f780&amp;req=dSEgEMh5moBcXvMW3nq%2BgVzF%2BsVzmLvFvzit3M3rQAz1%2B1Ddh5BvKdaU2RnR%0AQxd4rgQgddZy7m%2BpYmE%2FejEc%2FWw%3D%0A" width="1170" height="420" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. Click Download template.<br>​</p><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/1176177152/f3481c8b0280a7b8cbc0c872/asynccode?expires=1779408000&amp;signature=0b66a01454895250b09f51f17f2bbd88b6b18fe59532e0058dfcdd4fcc215e61&amp;req=dSEgEMh5moBaW%2FMW3nq%2BgdC5TG%2B3sUJSzhi46l9KzBnhhVor7xyBi6iiDGCe%0ASwxRe%2FdJhEHhM3oUqLrz3zfAbFA%3D%0A" width="1000" height="436" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">3. Open the CSV file using Microsoft Excel or any spreadsheet software such as Open Office or Google Docs.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: We suggest using Google Docs to decrease any formatting issues that may be caused by Excel.</i></p></div><p class="no-margin"></p>
<p class="no-margin">4. Add your products to the CSV file and save the file. </p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: Refer to <a href="#h_7cb1c11260" target="_blank" class="intercom-content-link">Adding your Products</a> section for more information.</i></p></div><p class="no-margin"></p>
<p class="no-margin">5. Once you've completed your CSV file, upload it to your BackOffice. On Products, click on Manage Products and click on Import CSV. Select File and choose the file you saved and click Import. </p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/1176177163/0ed8dff9ceef4c7179a93827/asynccode?expires=1779408000&amp;signature=0007624d266e75928e0b57fc054a7523bfebc9dbc19ad7587276e67a93c4913d&amp;req=dSEgEMh5moBZWvMW3nq%2BgU2LthPAw4ntgltWmCOok%2BzzBshSQ3QffS3Ttz1O%0A4IjGg1i9bx2TRCsJcXeiUPhPDWk%3D%0A" width="664" height="442" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin">Notes:</p><ul><li><p class="no-margin">Untick Update inventory" &amp; "Update description" options if you do not want to update product inventory &amp; description. </p><p class="no-margin"></p>
</li><li><p class="no-margin"><i>You will be able to see the import status at "Import Tasks" after importing your CSV files. </i></p></li></ul></div><hr><p class="no-margin"></p>
<h1 id="h_7cb1c11260"><b>Adding your Products</b></h1><p class="no-margin"></p>
<h2 id="h_9d5f13abdc"><b>Bulk Updates for SKUs and Variants</b></h2><p class="no-margin"></p>
<h3 id="h_1332ba1e98"><b>Updating SKUs in Bulk</b></h3><p class="no-margin"></p>
<p class="no-margin">1. Export Products to CSV:</p><ul><li><p class="no-margin">Download the CSV file from BackOffice under <code>Products</code> → <code>Export</code>.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">2. Edit and Modify:</p><ul><li><p class="no-margin">Update SKUs in the respective columns without altering essential fields like Product ID to prevent errors.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">3. Save and Import:</p><ul><li><p class="no-margin">Save the changes and upload the modified file using the <code>Import CSV</code> option in BackOffice.</p></li></ul><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_176fbbf6e1">Managing Multiple Product Variants</h2><p class="no-margin"></p>
<p class="no-margin">Follow the steps to create organized product variants in bulk:</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. </b>Modify Variant Columns:</p><ul><li><p class="no-margin">Use <code>Variant Name 1</code> and <code>Variant Value 1</code> columns in the template to define attributes like color or size.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">2. Fill Additional Fields:</p><ul><li><p class="no-margin">Add SKUs, pricing, and other required details.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">3. Import to BackOffice:</p><ul><li><p class="no-margin">Upload the completed template and sync data to apply changes.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">Below is a guide on each field in the CSV template:</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="width: 178px;"><p class="intercom-align-center no-margin"><b>Field </b></p></td><td style="width: 183px;"><p class="intercom-align-center no-margin"><b>Necessity </b></p></td><td><p class="intercom-align-center no-margin"><b>Description</b></p></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">SKU</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Required</p></td><td><ul><li><p class="no-margin">Stock keeping unit for your product. </p><p class="no-margin"></p>
</li><li><p class="no-margin">You use the existing barcode number for your product here if you have one. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Otherwise, it's a good idea to start counting at 10000. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Ensure it only has letters and numbers; it cannot contain spaces or symbols.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Every product must have a unique SKU. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Parent Product SKU</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">Only use if there is a variance in your product. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Product Name</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Required</p></td><td><ul><li><p class="no-margin">You may include letters, numbers and symbols; except these symbols #, $, &amp;. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Category</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">The group of your product; accessories, clothing. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Price Type</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Required </p></td><td><ul><li><p class="no-margin">Either fixed or variable. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin">Unit</p></td><td style="width: 183px;"><p class="no-margin">Required</p></td><td><p class="no-margin">Required if the price type is Unit. Leave this field empty if the price Type is either Fixed or Variable.</p></td></tr><tr><td style="width: 178px;"><p class="no-margin">Tax-Exclusive/Inclusive Price</p></td><td style="width: 183px;"><p class="no-margin">Optional</p></td><td><p class="no-margin">Optional; 0 by default<br>​<br>Ensure that you have set up on your settings page if you want your products to display price inclusive or exclusive. Refer to this <a href="https://care.storehub.com/en/articles/5726849-how-to-set-tax-inclusive-or-tax-exclusive-prices" target="_blank" class="intercom-content-link">article</a> for more information.<br>​<br>Don't include currency sign.</p></td></tr><tr><td style="width: 178px;"><p class="no-margin">Min Price and Max Price</p></td><td style="width: 183px;"><p class="no-margin">Optional</p></td><td><p class="no-margin">Applicable if your pricing type is variable. Price should follow your Display Price settings (Tax inlcusive/exclusive)</p></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Price </p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Required</p></td><td><ul><li><p class="no-margin">The selling price of your product excludes tax. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Don't put a currency sign. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Cost</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional </p></td><td><ul><li><p class="no-margin">The cost of your product excludes tax. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Don't put a currency sign. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Product Tags</p></td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">Lower-level categories your products belong to; casual; men. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Separate each tag with a semicolon [;].</p><p class="no-margin"></p>
</li><li><p class="no-margin">Track Stock Level requires you to set as one if you wish to keep track of the levels. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Usage of barcodes requires you to track inventory. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Barcode</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">Specify your product's barcode number. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Variant Name </p></td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional </p></td><td><ul><li><p class="no-margin">The option for the variant products; such as size, colour, and flavour.</p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Variant Value </p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">The value of the variant option; such as large, orange and vanilla. </p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Quantity</p></td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional </p></td><td><ul><li><p class="no-margin">Current quantity of your products. </p><p class="no-margin"></p>
</li><li><p class="no-margin">For multiple stores, add more columns and change each header to "store name_Quantity" </p><p class="no-margin"></p>
<ul><li><p class="no-margin">Store name is the name inserted on your BackOffice; must be identical. </p></li></ul></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Warning Stock Level</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">Set this to be notified if the quantity of your products reaches below stock level. </p><p class="no-margin"></p>
</li><li><p class="no-margin">For multiple stores, add more columns and change each header to "store name_Warning Stock Level" </p><p class="no-margin"></p>
<ul><li><p class="no-margin">Store name is the name inserted on your BackOffice; must be identical.</p></li></ul></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Ideal Stock Level</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">When reordering, the system will auto-calculate the amount to order based on this setting. </p><p class="no-margin"></p>
</li><li><p class="no-margin">For multiple stores, add more columns and change each header to "store name_Ideal Stock Level" </p><p class="no-margin"></p>
<ul><li><p class="no-margin">Store name is the name inserted on your BackOffice; must be identical.</p></li></ul></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Supplier </p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">The vendor of the product.</p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin"></p>
<p class="no-margin">Tax Name</p><p class="no-margin"></p>
</td><td style="width: 183px;"><p class="no-margin"></p>
<p class="no-margin">Optional</p></td><td><ul><li><p class="no-margin">The tax name rate you would want to use for your product; such as SR and ZRL. </p><p class="no-margin"></p>
</li><li><p class="no-margin">Ensure that the tax name matches your BackOffice. </p><p class="no-margin"></p>
<ul><li><p class="no-margin"><b>"Settings"</b> &gt; <b>"Tax"</b></p></li></ul></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin">Kitchen Printer</p></td><td style="width: 183px;"><p class="no-margin">Optional</p></td><td><p class="no-margin">To enable kitchen printer:</p><ul><li><p class="no-margin">Leave blank for Default Kitchen Printer</p></li><li><p class="no-margin">Enter Printer name</p></li></ul><p class="no-margin"></p>
<p class="no-margin">To disable kitchen printer:</p><ul><li><p class="no-margin">Enter 'Do Not Print Kitchen Docket' to not print kitchen docket</p></li></ul></td></tr><tr><td style="width: 178px;"><p class="no-margin">Classification Code</p></td><td style="width: 183px;"><p class="no-margin">Required</p></td><td><p class="no-margin">Enter the classification code for the product. This is mandatory if e-Invoicing is enabled. Ensure the code follows the standard format (3-digit code). Invalid codes will cause an import error and prevent the product from being updated.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: Classification Code is only required when e-Invoicing has been enabled. To do so, please refer to this <a href="https://care.storehub.com/en/articles/9463916-e-invoice-how-to-set-up" target="_blank" class="intercom-content-link">article</a>.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_1556526aa2"><b>Frequently Asked Questions (FAQ)</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>1. Can I update products by importing the CSV?</b> </p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, you can! If you've uploaded a CSV with SKUs that match the SKUs that are already in the system, the existing SKUs in your BackOffice will be overwritten with the new ones that you uploaded.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>If you have varying quantities of stock throughout your outlets and don't want to overwrite them, you are able to delete the entire Quantity column in the CSV template; doing so will keep your current quantity levels intact.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>2. What happens if the SKUs are new and are not currently assigned to any products in the BackOffice?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Uploading new SKUs will create new products. If you don't want to add new products, ensure the SKUs you upload to match the SKUs that are in the BackOffice.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>3. If my existing product has multiple-choice variants and pictures when exporting the product CSV file to amend the price, will my multiple-choice variants and picture be erased?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Your multiple-choice variant and pictures will still remain. Only the data from the CSV file will overwrite the existing data. (EG. Price, Single-Choice variants, etc.)</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. How do I set my product price to be tax-inclusive or tax-exclusive?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Its simple! Go to your Settings in the BackOffice. On the General tab, scroll down to Display Price and select tax inclusive/exclusive. </i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. How do I organize products with extensive variants (e.g., prescription details)?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Use the CSV template, specifying a Parent SKU and individual SKUs for variants with fields like Variant Name 1 and Variant Value 1.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_01408d813a" target="_blank" class="intercom-content-link">(Back to Top)</a></i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_77294df1c2">Learn how to Import Serial Number using CSV in this <a href="https://care.storehub.com/en/articles/5726798-products-import-serial-numbers-using-csv" target="_blank" class="intercom-content-link">article</a>.</h3>
```
