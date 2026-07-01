# Workarounds: Generate Barcodes on Google Sheets

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727460` |
| Public URL | https://care.storehub.com/en/articles/5727460-workarounds-generate-barcodes-on-google-sheets |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:34 UTC |
| Last updated in Intercom | 2026-03-13 03:56 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<p>This article contains information on offering a good alternative for customers who do not want to purchase a Barcode Label Printer. <br><br>With this workaround, customers can just print on an A4 paper, then cut it to use as their product label. <br><br>​</p><p><b>Generate Barcodes on Google Sheets</b></p><p><b>Step 1.</b> <br>Put the 'code' in Column A (example: put BLS-FS-5R-009 in cell A1).</p><p><b><i>Note:</i> </b>The longer the 'code', the longer the strings of barcode generated (keep it short).</p><p><b>Step 2.</b> <br>Put the 'formula' (as shown below) in Column B (example: put in cell B1).</p><p><b>Step 3.</b> <br>If necessary, adjust the width and height of the cells and columns to view the barcode generated.</p><p><b>Formula:</b></p><p><b>=IMAGE("<a href="http://www.barcodesinc.com/generator/image.php?code=" target="_blank" class="intercom-content-link">http://www.barcodesinc.com/generator/image.php?code=</a>" &amp; A1 &amp; "&amp;style=197&amp;type=C39&amp;width=500&amp;height=100&amp;xres=2&amp;font=3", 3)</b></p><p><b><i>What does it mean?</i></b></p><p>A1 is the cell with the Barcode (example: BLS-FS-5R-009)</p><p>500 is the width of the box around the barcode</p><p>100 is the height of the box around the barcode</p><p>font 3 is the font of the code under the barcode string</p><p>Once you print them out, you should be able to scan and read them on the StoreHub App.</p>
```
