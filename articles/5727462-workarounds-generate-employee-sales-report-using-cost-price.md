# Workarounds: Generate Employee Sales Report Using Cost Price

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727462` |
| Public URL | https://care.storehub.com/en/articles/5727462-workarounds-generate-employee-sales-report-using-cost-price |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:34 UTC |
| Last updated in Intercom | 2026-03-13 03:56 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<p>The Employee Performance report only shows the latest cost price for past sales transactions, so customers can use the below workaround to <b>generate the employee sales report by extracting the cost from the Best Selling report to the All Transaction report:</b><br><br>First of all, please download the <b>All Transactions report</b> (download with <b>Sold Item </b>ticked) and the <b>Best Selling report </b>from the BackOffice.<br><br><b>Step 1. </b><br>Open the <b>All</b> <b>Transactions</b> <b>report</b> &gt; Highlight first row &gt; Apply a filter.<br><br>​</p><p>​<br><br><b>Step 2.</b><br>Move to the Item column to untick (Blanks):<br><br>​</p><p>​​<br><br><br><b>Step 3.</b><br>Select the entire Excel sheet and perform <b>Custom</b> <b>Sort</b> &gt; <b>Sort by Column J</b> or Items.<br><br>​</p><p>​​<br><br><br><b>Step 4.</b><br>Copy the entire sheet &gt; Go to a new Sheet &gt; Right click &gt; <b>Paste Special &gt; Value:<br></b><br>​</p><p>​<br><br><b>Step 5.</b><br>On the same sheet (Sheet 1), insert a new column next to the 'Item' column and name it as <b>Cost. </b>After that, <b>add another new sheet:</b> Sheet 2.<br><br><b>Step 6. </b><br>Open the <b>Best Selling report. </b>Copy Column B (Product Name) until Column I (GP%) to Sheet 2 of the All Transaction report:<br>​</p><p>​<br><br><b>Step 7. </b><br>Go back to Sheet 1 &gt; find the newly added Cost column &gt; put in this formula: <b>=VLOOKUP(J2,Sheet2!A:H,4,FALSE)<br></b><br>Meaning of the formula: <br><b>J2</b> = the Item column on Sheet 1, <br><br><b>Sheet2!A:H =</b> highlighting the entire sheet of Sheet 2 <br><br><b>4</b> = match the 4th column of Sheet 2 with the Cost/Item column.<br><br><b>Step 8. </b><br>If the formula is inserted correctly, you will see the cost being extracted from the Best Selling report. In order to apply the formula to all the items, just drag the small green box all the way to the bottom:<br><br>​</p><p>​<br><br>Since you won't be offering any discount to customers, you can use the data in <b>Sheet 1 </b>to generate the sales report of employees by comparing the Cost Column and Subtotal column. <br><br>In order to see the report arranged by employee name alphabetically, you may select the entire sheet 1 and select Custom Sort &gt; Sort by Employee or Column F.</p>
```
