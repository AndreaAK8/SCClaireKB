# How to Set Up Barcodes and Serial Numbers

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5726806` |
| Public URL | https://care.storehub.com/en/articles/5726806-how-to-set-up-barcodes-and-serial-numbers |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:25 UTC |
| Last updated in Intercom | 2026-04-20 09:24 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **241** |
| Share of all FIN citations | 0.75% |
| Resolution rate (FIN resolved on own) | **65.1%** |
| Routing rate (FIN routed to human) | 14.9% |
| Abandon rate (customer abandoned) | 1.7% |
| Resolved count | 157 |
| Routed count | 36 |
| Abandoned count | 4 |
| Rated by customer | 35 convs |
| Average rating | 4.23 / 5 |
| Bad ratings (1-2) | 3 |
| Good ratings (4-5) | 30 |
| Avg FIN messages per conv | 13.6 |
| Avg customer messages per conv | 8.3 |
| First cited | 2025-11-20 07:02 UTC |
| Last cited | 2026-05-20 11:38 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"><br>StoreHub merchants who want to identify products at checkout with barcodes, or track individual units (e.g., electronics, jewellery) using serial numbers.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_73b68fea20"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906501/0905dd046b2b41a469022c83718a/image.png?expires=1779472800&amp;signature=34f5c55f3f35cf6dab6058788bd0895d3bbd78d304f88970a107ecc69450a854&amp;req=diIuEcB%2Bm4RfWPMW3nq%2BgQCS4cD%2FkiC%2B7uvpna12vQuLQNdeeIJcUh5j5iq8%0AeDBhQ6jaw9kT4CTvUN04R9ouc00%3D%0A" width="672"></div><p class="no-margin"></p>
<p class="no-margin">This article covers two per-unit identification features in BackOffice.</p><ul><li><p class="no-margin"><b>Barcodes</b> let you scan products at the register instead of searching by name. Available on any product with stock tracking enabled.</p></li></ul><ul><li><p class="no-margin"><b>Serial numbers</b> let you track each individual unit of a product (e.g., each phone or appliance by its serial number).</p></li></ul><p class="no-margin">This guide also covers scanning barcodes on your POS register, exporting barcodes for label printing, and importing serial numbers in bulk via CSV.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you sell products with size / colour / flavour options and need to track stock per option, see <a href="https://care.storehub.com/en/articles/6243111-how-to-set-up-product-modifiers-variants" target="_blank" class="intercom-content-link">here</a> instead.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_2880b4840d"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Access to BackOffice (log in at your StoreHub BackOffice URL).</p></li></ul><ul><li><p class="no-margin">Products already added in BackOffice. If not, see this <a href="https://care.storehub.com/en/articles/5726791-how-to-manage-your-products" target="_blank" class="intercom-content-link">article</a> first.</p></li></ul><ul><li><p class="no-margin">For barcode scanning on POS: a barcode scanner connected to your register. See <a href="https://How%20to%20Set%20Up%20and%20Use%20Barcode%20Scanners" target="_blank" class="intercom-content-link">here</a> for hardware setup.</p></li></ul><ul><li><p class="no-margin">For serial number import: a CSV-compatible spreadsheet program (Microsoft Excel, Google Sheets, or similar).</p></li></ul><ul><li><p class="no-margin">A stable internet connection.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Serial number tracking is only available for POS transactions. It is not supported for Webstore orders.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_12b660d592"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<h2 id="h_bace120a9f"><b>Set Up Product Barcodes</b></h2><p class="no-margin"></p>
<p class="no-margin">You can assign barcodes to your products so they are recognized by the StoreHub app, BackOffice, and barcode scanners.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<p class="no-margin">2. Select an existing product or click '+ Add Product'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906504/169d558ead6afef8175c58b0be92/CleanShot-2B2026-04-14-2Bat-2B14_23_33-402x.png?expires=1779472800&amp;signature=dd7f9f0b37da0eaa2490cce56e062487f8bc28cd4a4940a313a9c0fd21778d16&amp;req=diIuEcB%2Bm4RfXfMW3nq%2BgWvD1qATCCZa7VheASsc7GSCFoZKWQKWB5MIq2S4%0AMwZuxt86gpEL63YvLB%2BQm3iaemY%3D%0A" alt="Products page with the Add Product button."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Inventory &amp; Variants' section and tick 'Track Stock Level' to reveal the barcode field.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906514/1017d98672503467f49660c1e18e/CleanShot%2B2026-04-14%2Bat%2B15_01_05-402x.png?expires=1779472800&amp;signature=cdf43acd44ddb0ca7c97b0d5f1cce9ab070a90c1a5db5fc7034c354df07a93eb&amp;req=diIuEcB%2Bm4ReXfMW3nq%2BgQvXAQZnLf0uzPIhXTiLfmZZl3nn%2BgsZ8ij9zSou%0AXK5%2FQfeVaLMs9g%2Bm09wz0tJ5R0E%3D%0A" alt="Inventory and Variants section with Track Stock Level ticked and the Barcode field visible."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Enter, generate, or scan the barcode:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">If the product does not have an existing barcode: <br>​</p><ul><li><p class="no-margin">Click 'Generate Barcode' to let the system create one automatically.<br>​</p></li><li><p class="no-margin">You can also type in your own barcode number manually.</p></li></ul></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906503/58021325f616151a424f2d0d1c72/CleanShot%2B2026-04-14%2Bat%2B15_01_05-402x.png?expires=1779472800&amp;signature=d23610db61a43b1fce882ea00763b784a9a95b8fd29a8b3ec57017e70d48ce6a&amp;req=diIuEcB%2Bm4RfWvMW3nq%2BgeSWcXJru6HuHZ0kYzdnaclGGlarHA72JwaOlg15%0A1DaWqTV1MlpMPkKjmfpdzxDokIE%3D%0A" alt="Barcode field showing the Generate Barcode button"></div><p class="no-margin"></p>
<ul><li><p class="no-margin">If the product already has a barcode: <br>​</p><ul><li><p class="no-margin">Plug your barcode scanner into your laptop or computer<br>​</p></li><li><p class="no-margin">Place your cursor in the 'Barcode' field, and scan the barcode. The number will be entered automatically.</p></li></ul></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906506/f6963c8e1351590480a204e55892/CleanShot%2B2026-04-14%2Bat%2B15_01_05-402x.png?expires=1779472800&amp;signature=24a28ae922cbed451ef902433d5b95ee3621bb9e56c124c4e1a253ca8647f4b4&amp;req=diIuEcB%2Bm4RfX%2FMW3nq%2BgXSv1VzY0jf3yQALZYbjGvyccnCYgBImFmZQ%2FJDv%0A5x6YMbyxOwSwGqDoaGqxLbQXo6w%3D%0A" alt="Barcode field showing the option to enter a barcode manually."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>The system generates barcodes using a running number. If you see a duplicate barcode error, delete the duplicate and click 'Generate Barcode' again to get the next number.</i></p></li></ul><ul><li><p class="no-margin"><i>Even if a product is deleted, the system will continue generating barcode numbers higher than the last one used.</i></p></li></ul><ul><li><p class="no-margin"><i>You can also update barcodes in bulk by adding them to a CSV file under the 'Barcode' column and importing the file back into BackOffice.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">Learn more about Barcode <a href="https://care.storehub.com/en/collections/17940976-label-barcode-printer" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_7586981d4c"><b>Export Barcodes for Printing</b></h3><p class="no-margin"></p>
<p class="no-margin">Once your barcodes are set up, you can export them to a CSV file for label printing.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click 'Export To CSV'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906502/1224ae6882901bbe513ece2ba5dc/CleanShot%2B2026-04-14%2Bat%2B14_23_33-402x.png?expires=1779472800&amp;signature=337764e2059bf8019da9f4f284c6ef097e505a84dffc1ec0c8408eb903604e25&amp;req=diIuEcB%2Bm4RfW%2FMW3nq%2BgYXjOJRfPBT4BCKsLgPVBv1yBno8Puglk4zKMcLr%0AZFnMUJtDN2dzKNgN5yWFvzRnTCY%3D%0A" alt="Products page with the Export To CSV button in the top right corner."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Open the downloaded CSV file and locate the 'Barcode' column.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906499/4e560dfbe4bfa90e33b2d82a88f5/CleanShot%2B2026-04-14%2Bat%2B17_14_51.png?expires=1779472800&amp;signature=12c4fe0bbe1d308f841f654371546e99298361e7b40f057cf316aed5730e74d7&amp;req=diIuEcB%2Bm4VWUPMW3nq%2BgUVCuY4H9LNUEnhEm2rI8y1Div0qaKVTakLlDRY3%0AeyP76W6RE9s7nNXYZ6KxOKO1LQ4%3D%0A" alt="CSV file open in a spreadsheet showing the Barcode column with barcode numbers."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Use label printing software to print the barcodes as labels. Refer to these <a href="https://care.storehub.com/en/collections/17940976-label-barcode-printer" target="_blank" class="intercom-content-link">articles</a> to learn how.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you use a Bixolon Printer, refer to the</i> <i><a href="https://care.storehub.com/en/articles/5719543-hardware-how-to-download-bixolon-label-printer-app" target="_blank" class="intercom-content-link">Bixolon Printer App guide</a> for label printing steps.</i></p></li></ul><ul><li><p class="no-margin"><i>If you have a Socket Mobile S700 Barcode Scanner, learn how to set it up by referring to this <a href="https://care.storehub.com/en/articles/5727010-how-to-set-up-and-use-barcode-scanners" target="_blank" class="intercom-content-link">article</a>.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_98eb2ccd12"><b>Scan Barcodes on Your POS Register</b></h3><p class="no-margin"></p>
<p class="no-margin">Once barcodes are set up in BackOffice, you can scan them on your Android POS register to quickly add items to the cart.</p><p class="no-margin"></p>
<p class="no-margin">1. On the StoreHub app, tap the magnifying glass icon in the top right corner of the register screen.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906500/64895ad59438b816de154cf55412/IMG_0352%2BLarge.jpeg?expires=1779472800&amp;signature=edd8680276bc11cdc652ee8955d5c84be79554362605f46e0f4d71d8d4bdedc8&amp;req=diIuEcB%2Bm4RfWfMW3nq%2BgUQv2DdjPdXW1Zqseho6PWiVimpN8MdiPznIHv4d%0A%2BBTU2I5x5JEfdeSBqBHMQKTTNN4%3D%0A" alt="POS register screen with the magnifying glass search icon in the top right corner."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Scan the product's barcode with your barcode scanner.</p><p class="no-margin"></p>
<p class="no-margin">3. If the barcode exists in your BackOffice, the item is automatically added to the cart.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>If you scan a barcode that does not exist in BackOffice, a prompt will appear to add it as a new item. You can enter the details on the spot.</i></p></li></ul><ul><li><p class="no-margin"><i>When adding a new item by scanning, entering a quantity will also create simple inventory tracking for that product.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_01a8b698e4"><b>Set Up Serialized Inventory</b></h2><p class="no-margin"></p>
<p class="no-margin">Serialized inventory lets you track each individual unit of a product by its unique serial number. This is useful for high-value items (e.g., phones, laptops, electronics).</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products'.</p><p class="no-margin"></p>
<p class="no-margin">2. Select the product you want to track with serial numbers.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906524/6342ed9be0defd872f1b5c707c84/CleanShot%2B2026-04-14%2Bat%2B14_23_33-402x.png?expires=1779472800&amp;signature=62f0191ba745bb7011fc2f47e54a8972150741d3fc943ebcd1d78a2a501307d5&amp;req=diIuEcB%2Bm4RdXfMW3nq%2BgWREnxZ%2Fd0IAu6eRHD3x%2BqwAuULTeeUjO7H4Nhmf%0AuUWosxrYCN7lk7AJKGqOAgUkkVw%3D%0A" alt="Products page with a product selected for editing."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Inventory &amp; Variants' section. Tick 'Track Stock Level', select 'Serialized' as the inventory type, and click 'Save'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906513/01588136e2438d9e1d4ecf6ba9c7/CleanShot%2B2026-04-15%2Bat%2B10_41_55-402x.png?expires=1779472800&amp;signature=d0ad0556a145b980d8e933a31e279c4683e49fba24c929cf29b8f698c5e22195&amp;req=diIuEcB%2Bm4ReWvMW3nq%2Bgf1BcsNFb6aqBfiBeDxcqfX1Ea9DdPxPDXrxBrku%0A%2B9DuI38y8fe3XRIw%2BQSHvcVBYw4%3D%0A" alt="Inventory and Variants section with Track Stock Level ticked and Serialized selected as the inventory type."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>After saving, a table will appear showing the stock quantity for each store. You can also generate a barcode for the product to make it easier for cashiers to find.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">4. In the table, click 'Manage Serial Numbers'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906511/08902dd9ae055ce4ce50a37fd3fa/CleanShot%2B2026-04-15%2Bat%2B10_43_46-402x.png?expires=1779472800&amp;signature=169b9e849feebf122657a4b68487a46d0b2ddeaccc2a8b2b39eb0578ded1e8da&amp;req=diIuEcB%2Bm4ReWPMW3nq%2BgY0fVmMpgOnc8Hu6WcnrTFBhLFX3s%2FFv%2BEGG8vfv%0ABhffVvP80%2FN5UgAMNMBCKqloMZQ%3D%0A" alt="Stock table showing the Manage Serial Numbers link for a serialized product."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Enter the serial numbers for each individual item you have in stock.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906509/36621daa558f4aec3b6883de23ed/CleanShot%2B2026-04-15%2Bat%2B10_45_20-402x.png?expires=1779472800&amp;signature=aadb0d7fb7a3d601655efac8563da3087d55ccea15cb4195a68ad13fe95cf3c7&amp;req=diIuEcB%2Bm4RfUPMW3nq%2BgRfYlZb%2FoU4l9S87QjWVmEX%2FWCd4QQeOIOdyE4Bj%0Au%2FOxglPlxJDpLF6A2pwN4qLw2eE%3D%0A" alt="Serial number management page with serial numbers entered for individual items."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>For example, if you sell an iPhone 20, you would create the product barcode and then add the serial number for each individual phone in stock.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_2b91642d0f"><b>How Serialized Products Work on POS</b></h3><p class="no-margin"></p>
<p class="no-margin">1. When a cashier scans the product's barcode, a pop-up will appear asking them to select the serial number of the specific unit.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906521/3519b9b1994c79f3b2349cb39dd5/CleanShot%2B2026-04-15%2Bat%2B10_48_02-402x.png?expires=1779472800&amp;signature=25a635a203527e08be8e250c55adfd029ff1d57b625c733f1a0be8462b7206b9&amp;req=diIuEcB%2Bm4RdWPMW3nq%2BgR%2BGqU0866VOoBDETGffKD%2BArIePh%2BKvD2HGSmsi%0AEmGP15rjnc7pqWO6TbeERLPAtNA%3D%0A"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. After selecting the serial number, it will appear in the transaction column.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906522/625b4ad45d2b716dd7439a9a1ab1/CleanShot%2B2026-04-15%2Bat%2B10_48_46-402x.png?expires=1779472800&amp;signature=f42ddeb350c0d6111f204cfc0a30644db61cd630188660bee5abe00fa81e7ce7&amp;req=diIuEcB%2Bm4RdW%2FMW3nq%2BgYCYvqBW4%2BWVXbj6jBPs%2B9yP6P2aGZTty7pL3tcG%0A1W4ethJOswip%2F37vjnCljX%2Bsq8Y%3D%0A" alt="POS transaction column showing the selected serial number for the product."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_6f78a33d0d"><b>Import Serial Numbers via CSV</b></h3><p class="no-margin"></p>
<p class="no-margin">If you have many serial numbers to add, you can import them in bulk using a CSV file instead of entering them one by one.</p><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Products', then select 'Import Serial Numbers CSV'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906516/74bf41b6a7e8f101d83396b46c5f/CleanShot%2B2026-04-14%2Bat%2B14_23_33-402x.png?expires=1779472800&amp;signature=37f4d714a5dab81e0b4bb20da70f0ed449f74656f77a649e98bac8e6783c1c51&amp;req=diIuEcB%2Bm4ReX%2FMW3nq%2BgVAgOe9G%2BIO4ONLG%2Bbzkc83CZKNMrLDKytO8Drt1%0AHQvZUU3%2B8yOvf9bfUn8s7lRV%2BoY%3D%0A" alt="BackOffice Products menu with Import Serial Numbers CSV selected."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Click the 'products CSV template' link to download your current product list as a CSV file.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906519/eab8ac8d17593bbe2c77318df7a8/CleanShot%2B2026-04-15%2Bat%2B10_53_00-402x.png?expires=1779472800&amp;signature=6bc059e7f671c5e96674b813ad59f3e1fd1f0a8e0a7c3279d58a6c090dc7651d&amp;req=diIuEcB%2Bm4ReUPMW3nq%2BgVEv0XcPg2lZYSFh%2FbThwtGO09q16dPOUUkZd1me%0ArCX43C7DapKSjT1Bt%2Fz1jBrc%2F6w%3D%0A" alt="Import Serial Numbers page with the CSV template download link."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Open the downloaded file and enter the serial numbers in the 'Serial Number' column. Save the file as CSV.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906517/3e134b4ea91e43dd046a95d9150e/CleanShot%2B2026-04-15%2Bat%2B10_54_34-402x.png?expires=1779472800&amp;signature=bba9c9471bcca7c9f1d41ec07d3de531d5716615dfd2a568890031e8a173ea42&amp;req=diIuEcB%2Bm4ReXvMW3nq%2BgfTYSRuZGgV8L4oWHfssu9sDf0YzyQevCyxKHkC0%0ApWNW6G2LG%2F20gV7Wz%2B4V9ZXThIk%3D%0A" alt="CSV file open in a spreadsheet with serial numbers entered in the Serial Number column."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. If you have more than one store, select the store you want to assign the serial numbers to.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906512/b20f7bad97719db02f4445dc9400/CleanShot%2B2026-04-15%2Bat%2B10_53_00-402x.png?expires=1779472800&amp;signature=c520600c2b26a33cf3263aca1be7333d5903236c90d64cb1e2e877610df6862a&amp;req=diIuEcB%2Bm4ReW%2FMW3nq%2BgaRwtozBQ%2BOxghaZLQQY15cseyuvE0LimqWWU5%2FD%0AJfaEWvjF%2FsHjHy4sQ3x7BMPcSh8%3D%0A" alt="Import page with a dropdown to select which store to assign serial numbers to."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">5. Click 'Select File', choose your CSV file, and click 'Import'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2297906515/3c9896111e5ac26e3a8b271b0902/CleanShot%2B2026-04-15%2Bat%2B10_53_00-402x.png?expires=1779472800&amp;signature=31cf98f008adbed649c87b49d76e8a322e2bdc17fc4c5868484e4de1300d2092&amp;req=diIuEcB%2Bm4ReXPMW3nq%2BgZBnZNsATqkoTty5JiDhZqnKLdpBwgwnfcOrFQkn%0AyJ%2BeXMxyNudBgNcK7scvf3Z6Wb0%3D%0A" alt="Import page with the Select File button and the Import button."></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Make sure the products in the CSV file already exist in your BackOffice before importing. The import will match serial numbers to products based on the template.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_e03cc88a59"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 226px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 226px;"><p class="no-margin">Duplicate barcode error when generating a barcode</p></td><td><p class="no-margin">Delete the duplicate barcode entry and click 'Generate Barcode' again. The system will assign the next available number.</p></td></tr><tr><td style="width: 226px;"><p class="no-margin">Barcode field is not visible on the product page</p></td><td><p class="no-margin">Make sure 'Track Stock Level' is ticked in the 'Inventory &amp; Variants' section. The barcode field only appears when stock tracking is enabled.</p></td></tr><tr><td style="width: 226px;"><p class="no-margin">Scanned barcode not found on POS</p></td><td><p class="no-margin">Check that the barcode is saved correctly in BackOffice. If the product was recently added, sync your POS register.</p></td></tr><tr><td style="width: 226px;"><p class="no-margin">Serial number import fails</p></td><td><p class="no-margin">Make sure the products in your CSV file already exist in BackOffice. Check that the file is saved in CSV format (not Excel .xlsx).</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f3917ee2dd"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Can I generate barcodes for all products at once?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Barcodes are generated per product. However, you can export your product list to CSV, add barcode numbers in the Barcode column, and import the file back to update barcodes in bulk.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Does serialized inventory work with Webstore orders?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Serialized inventory is only available for POS transactions. Webstore orders do not support serial number selection.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Can I use both barcodes and serial numbers on the same product?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. You can assign a barcode to a serialized product. The barcode identifies the product type, and the serial number identifies the specific unit.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. One barcode on the package but three different product names in my shop. How do I set that up?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Each product name usually needs its own SKU and barcode rules in BackOffice. If you truly share one physical barcode across three different products, speak with support to avoid duplicate barcode errors. See the duplicate barcode row in Troubleshooting.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?<br>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b><br>​<i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
