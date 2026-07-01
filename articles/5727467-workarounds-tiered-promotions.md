# Workarounds: Tiered Promotions

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727467` |
| Public URL | https://care.storehub.com/en/articles/5727467-workarounds-tiered-promotions |
| State | **published** |
| Locale | en |
| Created in Intercom | 2021-11-12 09:34 UTC |
| Last updated in Intercom | 2026-03-13 03:56 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Body

```html
<p>This article explains the workaround used to set up tiered promotions for your POS:</p><p><br><b>Tiered Promotions Workaround</b><br><br><i>1 piece: normal price RM35</i><br><i>3 pieces: RM60 (RM20 each)</i><br><i>5 pieces: RM75 (RM15 each)</i></p><p>The steps might seems complicated since<b> 2 promotions with the same item </b>with automated discounts will clash with each other. Hence, the system needs an 'identifier' to identify the discount for 3 pieces RM60, and 5 pieces RM75.</p><p><b>Step 1.</b><br>Create dummy product: go to BackOffice &gt; Products &gt; Manage Product &gt; add 2 new products, give it a name, such as "<b>Bundle of 3</b>" and "<b>Bundle of 5</b>" &gt; price at RM0</p><p><b>Step 2. </b><br>Drag "<b>Bundle of 3</b>" and "<b>Bundle of 5</b>" "<b> </b>into <b>Settings &gt; iPad Layout</b>.</p><p><b>Step 3.</b><br>Set up the promotion: <br>Go to Promotion &gt; Manage Promotions &gt; New Promotion for <b>Bundle of 3</b>&gt; "tick" Required Specific Product Purchase &gt; select the dummy product "Set of 3" as the required purchase. <br><br>According to the setup below, the consumer needs to purchase a minimum of 3 shirts in order to enjoy them at RM20 each.</p><p>​</p><div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417873336/38dd42e767d59c57172b3a2b/image.png?expires=1779408000&amp;signature=bcf732c86c8a6fee910fb8608ad11cc488ac92867ec79fc0053bf03cc782b287&amp;req=cCEgHs59noJZFb4V1XW4gZHDMyIIuGkqwpwQPVhCc9kVnRCf%2FJqdqHIxDMhZ%0AzLZR7sZtYHuIeX%2BeLCdRRK97zQ%3D%3D%0A"></div><p>​</p><p><br>When performing the transaction on the iPad, the cashier needs to manually select '<b>Bundle of 3'</b> in order to trigger the discount.</p><p>​</p><div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417873342/f00c95ca58fe83d5968b96a5/image.png?expires=1779408000&amp;signature=1eed558c70d7c66a704ca3cb722032f09a08ede222d897070adb3deb8ac89694&amp;req=cCEgHs59noVdFb4V1XW4gZiH29w54LoVWh2V16756plXt0MZVTc9oZSkGXUz%0AEUxCiWwsjzDIqgfM4%2BgplnAJsA%3D%3D%0A"></div><p>​</p><p><br><b>Step 4. </b><br>Set up 1 more promotion for <b>Bundle of 5 </b>at RM75 with Bundle of 5 as the <b>Required Product Purchase </b>&gt; put in the individual price as RM15 &gt; set the minimum quantity of Shirt to 5:</p><p>​</p><div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417873350/95f403ca8747924575109dfa/image.png?expires=1779408000&amp;signature=84e92234963b30c1bec00e5dc1d6a3c411ca90d8c9a8756c8e7de1ff41e4af7e&amp;req=cCEgHs59noRfFb4V1XW4gQjqtkcAxgyUe6HjCMJWfPEkRwflNyJSqvXoHDFy%0Apar3iSpz%2F%2BmhVxG5HOtsArp5NA%3D%3D%0A"></div><p>​When performing the transaction for 5 pieces, the cashier needs to manually select '<b>Bundle of 5'</b> in order to trigger the automated discount for 5 pieces.</p><p>*PLEASE ALWAYS TEST YOUR WORKAROUND BEFORE INFORMING CUSTOMERS</p><p>​</p>
```
