# How to Use QR Order and Pay (Order Flow Overview)

## Article metadata

| Field | Value |
|---|---|
| Article ID | `9680165` |
| Public URL | https://care.storehub.com/en/articles/9680165-how-to-use-qr-order-and-pay-order-flow-overview |
| State | **published** |
| Locale | en |
| Created in Intercom | 2024-07-31 09:29 UTC |
| Last updated in Intercom | 2026-05-06 05:47 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **182** |
| Share of all FIN citations | 0.57% |
| Resolution rate (FIN resolved on own) | **70.9%** |
| Routing rate (FIN routed to human) | 17.0% |
| Abandon rate (customer abandoned) | 1.1% |
| Resolved count | 129 |
| Routed count | 31 |
| Abandoned count | 2 |
| Rated by customer | 18 convs |
| Average rating | 4.17 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 16 |
| Avg FIN messages per conv | 14.6 |
| Avg customer messages per conv | 9.2 |
| First cited | 2025-11-27 11:57 UTC |
| Last cited | 2026-05-20 16:35 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">F&amp;B merchants who want to understand how QR Order and Pay works end-to-end, from the customer scanning a QR code to the order appearing on the POS and BackOffice.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_1e5b934706"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161171/3e0bb64394d7feb4d9592c309b2c/image.png?expires=1779408000&amp;signature=4f206813746eac5161ff8c956d30c24000cfb3045b36d2ecc9735e65530e0007&amp;req=diMiE8h4nIBYWPMW3nq%2BgQ2j%2BPn6yOpuph90Fs%2B7a3RURREMFm7Ss%2BWWH65c%0AzenJ1aWg9PkHfNn3nLedE7%2By5dc%3D%0A" alt="QR Order and Pay order flow screen" width="671"></div><p class="no-margin"></p>
<p class="no-margin">Read the Introduction section next for what QR Order and Pay is, the difference between static and dynamic codes, and how guest checkout plus Pay Now, Pay Later, and Pay at Counter fit together.</p><p class="no-margin"></p>
<p class="no-margin">Then follow 'How the customer journey looks' for dine in and takeaway, and use 'How you manage orders on POS' as a bridge to day to day cashier tasks.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b><i> </i></p><ul><li><p class="no-margin"><i>To set up QR Order and Pay for your store, see <a href="https://care.storehub.com/en/articles/9680177-qr-order-pay-2-how-to-set-up-storehub-store" target="_blank" class="intercom-content-link">here</a>.</i></p></li></ul><ul><li><p class="no-margin"><i>To create your tables and QR codes, see <a href="https://care.storehub.com/en/articles/9684912-qr-order-pay-7-how-to-print-dynamic-qr-codes" target="_blank" class="intercom-content-link">here</a>.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_411b25772f"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">QR Order and Pay must be enabled and configured in your BackOffice. See <a href="https://care.storehub.com/en/articles/9680177-qr-order-pay-2-how-to-set-up-storehub-store" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><ul><li><p class="no-margin">Your store must be online to receive orders. See <a href="https://care.storehub.com/en/articles/9691021-qr-order-pay-how-to-go-online-and-offline" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><ul><li><p class="no-margin">For Dine In, your tables and QR codes must be created. See <a href="https://care.storehub.com/en/articles/9684912-qr-order-pay-7-how-to-print-dynamic-qr-codes" target="_blank" class="intercom-content-link">here</a>.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_7636381498"><b>Introduction</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_775cac867f"><b>What is QR Order and Pay?</b></h2><p class="no-margin"></p>
<p class="no-margin">QR Order and Pay lets your customers order and pay from their phones by scanning a QR code at the table, counter, or entrance. It replaces paper menus for many stores and keeps the order, payment, and kitchen ticket flow digital.</p><p class="no-margin"></p>
<p class="no-margin">When you are ready to configure the feature, follow the numbered tabs in BackOffice under 'Online Orders', then open 'QR Order and Pay'. See <a href="https://care.storehub.com/en/articles/9680177-qr-order-pay-2-how-to-set-up-storehub-store" target="_blank" class="intercom-content-link">here</a> for the full setup path (Store Settings, Collection, Featured Products, General).</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_4a491708af"><b>Static and dynamic QR codes</b></h2><p class="no-margin"></p>
<p class="no-margin">Every dine in order needs to be tied to a table (or a clear service point). You can use:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">'Static QR' uses fixed QR stickers or standees, usually one per table, supplied by StoreHub.</p></li></ul><ul><li><p class="no-margin">'Dynamic QR' uses temporary QR codes you print from the POS receipt printer when a guest sits down, with a validity window you control.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">Takeaway only stores can use a single shared takeaway QR instead of per-table codes. For setup steps, printing, and when to pick static versus dynamic, see <a href="https://care.storehub.com/en/articles/9684912-qr-order-pay-7-how-to-print-dynamic-qr-codes" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>You can run static and dynamic QR on the same table. The customer can scan either code without losing or duplicating an open order.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_b6af110df0"><b>Guest checkout and payment options</b></h2><p class="no-margin"></p>
<p class="no-margin">'Guest checkout' lets customers complete an order without creating a Beep account. They can still choose to sign in if they want order history or cashback.</p><p class="no-margin"></p>
<p class="no-margin">You can also mix three payment behaviors. The labels below are how they appear in reporting and training:</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 131px;"><p class="no-margin"><b>Mode</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>When the customer pays</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Best for</b></p></td></tr><tr><td style="width: 131px;"><p class="no-margin">'Pay Now' (default)</p></td><td><p class="no-margin">Before the order is sent to the kitchen, payment first, then food.</p></td><td><p class="no-margin">Quick service, takeaway, busy outlets that want guaranteed payment.</p></td></tr><tr><td style="width: 131px;"><p class="no-margin">'Pay Later'</p></td><td><p class="no-margin">After the customer finishes dining. The order is sent to the kitchen on 'Place Order', then paid in the Beep app or at the counter at the end.</p></td><td><p class="no-margin">Full service dine in where guests add rounds of drinks or dishes.</p></td></tr><tr><td style="width: 131px;"><p class="no-margin">'Pay at Counter'</p></td><td><p class="no-margin">The customer places the order in the Beep app and pays at the cashier with your usual POS methods.</p></td><td><p class="no-margin">Cash heavy stores or guests who do not want to pay on a phone.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>To turn guest checkout, Pay Later, or Pay at Counter on or off, use the 'General' tab inside 'QR Order and Pay'. For step by step toggles, see this <a href="https://care.storehub.com/en/articles/9680177-qr-order-pay-2-how-to-set-up-storehub-store" target="_blank" class="intercom-content-link">article</a>, section on checkout options, then return to this article for the customer experience.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_79fb146a58"><b>How the customer journey looks</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_49d7ba5dc7"><b>How Customers Place an Order</b></h2><p class="no-margin"></p>
<p class="no-margin">1. The customer scans the QR code at the table, counter, or entrance.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161174/d1e651b434351005801d59643010/CleanShot%2B2026-04-23%2Bat%2B11_06_21-402x.png?expires=1779408000&amp;signature=52c34a9059576b276e8c6adfacfd4fe79b89cdc59d1b94d1b83fecae3e206653&amp;req=diMiE8h4nIBYXfMW3nq%2BgWVPbt9d5VH1Lnya8OEs9dIVuSx1E51k99Eobz%2FE%0AdgSPBHhzjidWWSyGb0AlSiJgM%2Fk%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. The customer chooses their order type, Dine In or Takeaway.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161173/d57e9a6c0d6b318d18617a4624e9/CleanShot%2B2026-04-23%2Bat%2B11_07_17-402x.png?expires=1779408000&amp;signature=2a785fb77203a8ddaa09f7999d948bc7869d3b4728be0b4374b58f17f09fd54c&amp;req=diMiE8h4nIBYWvMW3nq%2BgYcSPVolNOQmY2eb5uTwwacTYfGlpfxll6frPQF6%0ANuAaRsFT74QtVjJsJP2OdiZgTBE%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. The customer browses the digital menu, adds items to the cart, and proceeds to payment.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161175/6d209de49d4301733e81b144eff3/CleanShot%2B2026-04-23%2Bat%2B11_07_57-402x.png?expires=1779408000&amp;signature=11f43419548d85cd3809c461aee0c1904bec83bf3c9bc6420802a75cdea6e4cf&amp;req=diMiE8h4nIBYXPMW3nq%2BgR80I5j6cIJa61FoA09BogMV%2BlRvAMTRS%2FUwGKJj%0ASpLhbkqN7GFI861AloYFupwRmP0%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Before paying, the customer can sign up for or sign in to a Beep account to track their order and payment history. Sign-up is optional, guest checkout is supported.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161176/6fc237a82f479387d306d3809977/CleanShot%2B2026-04-23%2Bat%2B11_08_33-402x.png?expires=1779408000&amp;signature=408c14f547852f69e1aa61120bb2b0c62e98e04eadf790f68aafe73dbec2b872&amp;req=diMiE8h4nIBYX%2FMW3nq%2Bga1oSTElpBKpig5GdIcY0eFLbv8qOHgJB%2FLYmcGB%0AbXGdYXcGMr%2BlBr1LLqaNGIxqiMo%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Customers must use the Beep app (not Beep web) for the best experience. See <a href="https://care.storehub.com/en/articles/9691021-qr-order-pay-how-to-go-online-and-offline" target="_blank" class="intercom-content-link">here</a> for what to do if customers report issues placing an order.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_2d8deb0bdd"><b>How Restaurants See an Order</b></h2><p class="no-margin"></p>
<p class="no-margin">1. Restaurants will receive a notification for every new order.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161179/dc616712df323429ac73726abc98/CleanShot-2B2026-04-23-2Bat-2B11_10_46-402x.png?expires=1779408000&amp;signature=aaaaf647fe28612b9abc3ade929db99a5f81adc27e9d95c081f74a32f622e639&amp;req=diMiE8h4nIBYUPMW3nq%2BgQT4s5mEsiviYXcBR8HgFBVBuxU%2Fpt5r41aQRZkf%0ArYESwYDIOlSl6%2FIsA6qTMlbwZeI%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. To view all orders, go to 'Transactions' tab on your POS register.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161177/b95e08118d24ad1ee3b446e88665/CleanShot-2B2026-04-23-2Bat-2B11_11_33-402x.png?expires=1779408000&amp;signature=ec7589590d9548f2d26db6f0cfc78ec6807d88967991e91128f8187327d9c307&amp;req=diMiE8h4nIBYXvMW3nq%2BgZ%2Bdgpq1KhKV2N%2Fkv%2FGgjnf2r7DM%2FCkfgQTu8oJ7%0Asf%2BQ%2B4hqT7Gwq94VXGRIkgV1AFA%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_09ebe2ec1e"><b>Dine In Flow</b></h2><p class="no-margin"></p>
<p class="no-margin">When a customer places a Dine In order, the order is tied to the table they scanned.</p><p class="no-margin"></p>
<p class="no-margin">1. The customer scans the static QR code at their table, places their order, and pays (or chooses Pay Later if enabled, see <a href="https://care.storehub.com/en/articles/9680177-qr-order-pay-2-how-to-set-up-storehub-store" target="_blank" class="intercom-content-link">here</a>).</p><p class="no-margin"></p>
<p class="no-margin">2. The order is sent to your POS register and the kitchen printer simultaneously.</p><p class="no-margin"></p>
<p class="no-margin">3. Receipts and kitchen dockets are printed with the order or table number so your team knows where to deliver the food.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161184/439334ad4777f2d50da01db55bd9/CleanShot-2B2026-04-23-2Bat-2B11_17_30-402x.png?expires=1779408000&amp;signature=966c6747f047a4af33487e7713c935b63b3d0511a29efc33a0836982068290c1&amp;req=diMiE8h4nIBXXfMW3nq%2BgWZZCcFBrLKnFwy3pzzaCacOyACFSjpMqgsNQagd%0AqRMF%2F7OrFi%2BoHViejqpyPXBq%2FPc%3D%0A" alt="Takeaway QR Order and Pay flow from customer scanning to picking up the order."></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161183/7d4c5c9a0ade9e34b8850472b3cb/CleanShot-2B2026-04-23-2Bat-2B11_17_59-402x.png?expires=1779408000&amp;signature=93f5ba7849411cd13740f37c27ba4d5ef72aa52b4b61df468f581697be3cdaea&amp;req=diMiE8h4nIBXWvMW3nq%2BgfPJJ0JNL34omuKyZG6uOiKddYr0teQM67IjPVsy%0AVmlU7B943Iha0MNh9vIMlgkmvt0%3D%0A" alt="POS register Online tab showing an incoming takeaway order with the Order Ready button highlighted."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_f368c47467"><b>Takeaway Flow</b></h2><p class="no-margin"></p>
<p class="no-margin">For Takeaway, the customer scans a takeaway QR code (typically displayed at the counter or entrance) and the order is queued for self-pickup.</p><p class="no-margin"></p>
<p class="no-margin">1. The customer scans the takeaway QR code, places the order, and pays.</p><p class="no-margin"></p>
<p class="no-margin">2. A queue number is generated and shown to the customer.</p><p class="no-margin"></p>
<p class="no-margin">3. The order appears on your POS register under the 'Online' tab. Your kitchen prepares the order.</p><p class="no-margin"></p>
<p class="no-margin">4. When the order is ready, your cashier taps 'Order Ready' on the POS to notify the customer (if Self-Pickup Alerts are enabled, see <a href="https://care.storehub.com/en/articles/9691002-qr-order-pay-how-to-import-register-layout-to-qr-menu" target="_blank" class="intercom-content-link">here</a>).</p><p class="no-margin"></p>
<p class="no-margin">5. When the customer collects the order, your cashier taps 'Picked Up' to close out the order.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161182/d64d92c98a2170bffd7889a69a1b/CleanShot%2B2026-04-23%2Bat%2B11_21_35-402x.png?expires=1779408000&amp;signature=06e59bf9bce5e89286522f2f936b22087dd6e19316e289c3aff8e0b7846c0c0a&amp;req=diMiE8h4nIBXW%2FMW3nq%2Bgc8fzh4ILRt8KaJosvrDK70SrTSEIa78UGR4tu8Q%0ALJnyBR4gsDyolSFmt2Hew3PnRTI%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161181/5b2ea677ec34ede1c6e8a4e2f155/CleanShot%2B2026-04-23%2Bat%2B11_24_55-402x.png?expires=1779408000&amp;signature=4e959d254a7ec46b5458645a2a68cb4daafede7de9fbea663b8d50830a4cea8c&amp;req=diMiE8h4nIBXWPMW3nq%2BgZ1SxjHLh0ytoN2eWZXp1p5mJ8%2FfpmxgKafGWdYX%0ArSyvEFgtIo%2Bngj5UkLK9FveTkzQ%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161186/1c5d54c17e6301f4a24f3ffbfcb8/CleanShot%2B2026-04-23%2Bat%2B11_25_21-402x.png?expires=1779408000&amp;signature=272108c0c7273602e3f809a98ce2f75ec30b40c8ce56a437fdc3da4a1391cb88&amp;req=diMiE8h4nIBXX%2FMW3nq%2BgTH%2BZExRxFAyf9dqZv2EbUrpvT9xgXA8Kr1Wcxvw%0AqFFOLyrG72Kb7xPGapBiOeLI9Ow%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>Queue numbers reset daily at midnight. If you need to reset the queue manually, see the troubleshooting section in this <a href="https://care.storehub.com/en/articles/9691021-qr-order-pay-how-to-go-online-and-offline" target="_blank" class="intercom-content-link">article</a>.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ea823010fc"><b>How you manage orders on POS</b></h2><p class="no-margin"></p>
<p class="no-margin">Once a QR order is live, cashiers work from the POS. Typical tasks are:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">'Add items' to a Pay Later table when the guest orders another round.</p></li></ul><ul><li><p class="no-margin">'Remove or adjust items' before payment when the kitchen cannot fulfil something (follow your store policy).</p></li></ul><ul><li><p class="no-margin">'Cancel a QR order' when the whole bill must be voided within the allowed window.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">For full screenshots, permissions, and refund timelines, see <a href="https://care.storehub.com/en/articles/6379145-qr-order-pay-how-to-add-items-to-qr-pay-later-orders" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161185/e1cfb85f3693428e2d534ba88e13/CleanShot-2B2026-04-23-2Bat-2B11_19_45-402x.png?expires=1779408000&amp;signature=d30b2afd0d644cfa719c6753abe1533d4b24dfa0b09f33a1c136af88d5bcb7b2&amp;req=diMiE8h4nIBXXPMW3nq%2Bgd6%2F%2F%2FR5sscZuThinkt7z0nW9ZvZPWnhTYdIl676%0AUoEtKjY5hV46OZU1COBd17dp6AI%3D%0A" alt="POS Transactions screen with Online tab selected, displaying incoming QR Order and Pay orders."></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_b26d5fa8c3">How you manage orders from BackOffice</h2><p class="no-margin"></p>
<p class="no-margin">You can also view and manage all QR orders from your BackOffice, useful for desk-based monitoring and historical reporting.</p><p class="no-margin"></p>
<p class="no-margin">1. Sign in to your BackOffice.</p><p class="no-margin"></p>
<p class="no-margin">2. Open 'Online Orders' to view the full list of orders, statuses, and customers.</p><p class="no-margin"></p>
<p class="no-margin">3. From the order detail page you can change order status, view payment information, and see which customer placed the order.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161187/f952468f2cf2f5fc22406576d9f5/CleanShot%2B2026-04-23%2Bat%2B11_29_08-402x.png?expires=1779408000&amp;signature=04e8b918e94943ce0167d0be847c97c7601efda7f18397124423cc1f0d6cb68b&amp;req=diMiE8h4nIBXXvMW3nq%2BgbUo2verF%2FX35%2B3cKeiYoa3eW4gdf1UGFeV6JV3Z%0AbcM5gFvlLpALx%2BymsEommYAPyK4%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2355161188/fd049149f3c4bb7ca0d4e32ed04c/CleanShot%2B2026-04-23%2Bat%2B11_30_14-402x.png?expires=1779408000&amp;signature=b7ae47b39a7e798b3b86581a1b7ddc7116485deceda9d8432fbae3e52239ad1b&amp;req=diMiE8h4nIBXUfMW3nq%2Bgfd2rn4ray3yvrQaijFeT1AiJe8MFfaQAz%2FmYJNK%0AuD0K4R4Twvk1SOea83EFsyesshk%3D%0A" alt="QR Order and Pay order flow screen"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b><i> </i></p><ul><li><p class="no-margin"><i>To find the URL of a customer's QR order receipt (often requested for refund or support), open the order from BackOffice and copy the order detail link.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_3c15af9524"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. Do customers need a Beep account to order?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Sign-in is optional. Customers can complete a guest checkout, but a Beep account lets them track order history and use stored cashback.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can a customer add items after they have already placed an order?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Only Pay Later orders can have items added. The cashier adds them via the POS; see <a href="https://care.storehub.com/en/articles/6379145-qr-order-pay-how-to-add-items-to-qr-pay-later-orders" target="_blank" class="intercom-content-link">here</a>. Pay Now orders are locked once paid.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. What happens if a customer's payment is shown as successful but the order does not appear on POS?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The payment may have failed silently. Do not release the order to the customer. An automatic refund will be issued. See troubleshooting in this <a href="https://care.storehub.com/en/articles/9691021-qr-order-pay-how-to-go-online-and-offline" target="_blank" class="intercom-content-link">article</a>.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can customers order from a takeaway QR code while sitting at a table?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes, the QR they scan determines the order type, not where they are sitting. Make sure your QR codes are clearly labelled "Dine In" or "Takeaway".</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Do I need a separate QR code for every table?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes for Dine In with a static QR setup, so the order is tied to the correct table. Takeaway typically uses one shared QR. See <a href="https://care.storehub.com/en/articles/9684912-qr-order-pay-7-how-to-print-dynamic-qr-codes" target="_blank" class="intercom-content-link">here</a>.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was this article helpful?</b></p><p class="no-margin">Let us know below or <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">contact support</a> for further assistance.</p><p class="no-margin"></p>
```
