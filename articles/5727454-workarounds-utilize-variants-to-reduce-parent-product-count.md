# Workarounds: Utilize Variants to reduce Parent Product Count

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727454` |
| Public URL | https://care.storehub.com/en/articles/5727454-workarounds-utilize-variants-to-reduce-parent-product-count |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:34 UTC |
| Last updated in Intercom | 2026-03-13 03:55 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<p>This article contains information on offering a good alternative for merchant who has exceeded the number of Product Count (parent product), but want to find a way to reduce the count.</p><p><b>Sample Scenario:</b></p><p>Below are the merchant's criteria:</p><ul><li><p>operating a bookstore</p></li><li><p>creates a single product for each book title</p></li><li><p>tracking simple inventory</p></li><li><p>uses barcode for each book title</p></li><li><p>uses POS system</p></li><li><p>does NOT use Ecommerce feature</p></li></ul><p>Merchant has exceeded more than 10,000 book products, and doesn't want to upgrade to the Pro Plan. With this workaround, merchant can maintain the product count under 10,000 and be subscribed under a lower price Advanced Plan.</p><p><b>Workaround Steps</b></p><p><b>Step 1.</b></p><p>Go to <b>BackOffice &gt; Manage Products &gt; Export CSV</b>, to obtain your list of existing products.</p><p><b>Step 2.</b></p><p>Open the downloaded CSV file. Identify the <b>Publisher</b> for each of book products. Add a <b>new row</b> to create a new “Parent Product” directly in the file. <i>(see example below)</i></p><ul><li><p>Key in the “<b>Publisher Name</b>” in <b>SKU</b> (Column A) and <b>Product Name</b> (Column C)</p></li><li><p>Key in “<b>Fixed</b>” to <b>Price Type</b> (Column E) <i>(you can copy paste for all the products)</i></p></li><li><p>Key in “<b>Simple</b>” to <b>Inventory Type</b> (Column K) and key in “<b>1</b>” to enable Track stock level (Column L) <i>(you can copy paste for all the products)</i></p></li></ul><p><b>Step 3.</b></p><p>Convert the existing book products to “single choice variants” or child product. <i>(see example below)</i></p><ul><li><p>Copy the <b>SKU</b> of the <b>Parent Product/“Publisher Name”</b> (Column A, Row 11) and paste in the “<b>Parent Product SKU</b>” of the Child Products (Column B, Row 12-27)</p></li><li><p>Add “<b>Book Name</b>” to <b>Variant Name 1</b> (Column N)</p></li><li><p>Copy the <b>Product Name</b> (Column C, Row 12-27) and paste in the “<b>Variant Value 1</b>” (Column O)</p></li></ul><p><i><b>What is happening?</b> Here you see there are 16 books under the same Publisher. By converting them to variants (child products), “Frances Lincoln Children’s Books” is now considered 1 parent product only.</i></p><p><b>Step 4.</b></p><p>Proceed to complete all the products in the list. Do not change or remove anything else. Save the file as <b>.CSV format</b>.</p><p><b>Step 5.</b></p><p>Go to <b>BackOffice &gt; Manage Products &gt; Import CSV &gt; Select File &gt; Import</b> the CSV file.</p><p><b>Step 6.</b></p><p>Once it is successful, when visiting <b>Manage Products Page</b>, you should be able to see all your Publishers (Parent Product) and Books (Child Products).</p><p><b>Step 7.</b></p><p>Double check your work. If you click in a Publisher product, you should be able to see your “Books” as variants.</p><p><b>Step 8.</b></p><p>Don't forget to add your “Publishers” product to the <b>iPad Layout</b>.</p><p><i>That’s it! Now use the barcode scanner to scan your products on the register!</i></p>
```
