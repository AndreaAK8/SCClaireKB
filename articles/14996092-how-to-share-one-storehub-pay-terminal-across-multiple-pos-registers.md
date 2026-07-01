# How to Share One StoreHub Pay Terminal Across Multiple POS Registers

## Article metadata

| Field | Value |
|---|---|
| Article ID | `14996092` |
| Public URL | https://care.storehub.com/en/articles/14996092-how-to-share-one-storehub-pay-terminal-across-multiple-pos-registers |
| State | **published** |
| Locale | en |
| Created in Intercom | 2026-05-06 09:23 UTC |
| Last updated in Intercom | 2026-05-07 16:00 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **5** |
| Share of all FIN citations | 0.02% |
| Resolution rate (FIN resolved on own) | **0.0%** |
| Routing rate (FIN routed to human) | 60.0% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 0 |
| Routed count | 3 |
| Abandoned count | 0 |
| Rated by customer | 2 convs |
| Average rating | 3.50 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 1 |
| Avg FIN messages per conv | 19.4 |
| Avg customer messages per conv | 18.4 |
| First cited | 2026-05-07 02:40 UTC |
| Last cited | 2026-05-19 03:36 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who is this for?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants who have more than one POS register at the counter but only one (or a smaller number of) terminal — for example, a counter with two cashier stations sharing a single payment terminal.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_e2050ea9c3"><b>Overview</b></h1><p class="no-margin"></p>
<p class="no-margin">A single terminal can be shared by multiple POS registers in the same store. You set this up once in BackOffice and then your cashiers follow a simple workflow to coordinate when they use the terminal.</p><p class="no-margin"></p>
<p class="no-margin">This article shows you how to enable a shared terminal in BackOffice and the cashier workflow that prevents two payments from clashing on the same terminal.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_8edf4005a3"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">You have admin access to your StoreHub BackOffice.</p><p class="no-margin"></p>
</li><li><p class="no-margin">The terminal is already set up and working with at least one POS register. If it is not, see 'How to Set Up the AMS1 Terminal and Docking Station' first.</p><p class="no-margin"></p>
</li><li><p class="no-margin">You know the Terminal ID of the — it is printed on the back of the terminal.</p><p class="no-margin"></p>
</li></ul><hr><p class="no-margin"></p>
<h1 id="h_9a53ef4e9a"><b>How a Shared Terminal Works</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">In BackOffice, you set up the StoreHub Pay payment option once, then choose which registers can use it.</p><p class="no-margin"></p>
</li><li><p class="no-margin">After a sync, the StoreHub Pay payment option appears on every selected register.</p><p class="no-margin"></p>
</li><li><p class="no-margin">Any cashier on any of those registers can start a payment to the shared terminal.</p><p class="no-margin"></p>
</li><li><p class="no-margin">The terminal can only handle <b>one transaction at a time</b>. While a payment is in progress, the terminal is busy and other registers cannot use it.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_195745211a"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<h2 id="h_af52ccee6a"><b>Set Up the Shared Terminal in BackOffice</b></h2><p class="no-margin"></p>
<p class="no-margin">1. Log in to your BackOffice and go to 'Settings', then 'Payment Methods'. Some accounts may show this as 'Payment Options'.</p><p class="no-margin"></p>
<p class="no-margin">2. Open the existing 'StoreHub Pay' payment option, or click 'Add Payment Method' to create a new one.</p><p class="no-margin"></p>
<p class="no-margin">3. Fill in the payment option details:</p><p class="no-margin"></p>
<ul><li><p class="no-margin"><b>Type:</b> Payment Terminalb.</p><p class="no-margin"></p>
</li><li><p class="no-margin"><b>Provider:</b> StoreHub Payc.</p><p class="no-margin"></p>
</li><li><p class="no-margin"><b>Terminal ID:</b> the ID printed on the back of your terminal.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">4. Scroll to the 'Available on registers' section. Check the box next to every register that should be able to use this terminal.</p><p class="no-margin"></p>
<p class="no-margin">5. Click 'Save'.</p><p class="no-margin"></p>
<p class="no-margin">6. On each affected POS register, tap 'Sync' to pull the updated payment option down to the device. 'StoreHub Pay' will now appear as a payment method on every selected register.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2359666798/e626c684afb776ed61ad0ffd4182/asynccode?expires=1779408000&amp;signature=500438373d1deaef215a8f511cf5d2368071f32b41a19182ea513b568713361d&amp;req=diMiH894m4ZWUfMW3nq%2BgXqYj0LmH6IGj9oCBIxeMq%2BWK41jzU3BiFIWNgL%2B%0A4d7WYO9zfOzpq1CVd%2BHjbUnwF0s%3D%0A" width="1614" height="1148" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_c443f8a57a"><b>Cashier Workflow When Sharing a Terminal</b></h2><p class="no-margin"></p>
<p class="no-margin">Because only one terminal is shared between registers, your cashiers must coordinate when they use it. Without this coordination, payments will clash and one of them will fail.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note</i></b><i>: Do not start a payment on your POS until you have physically picked up the terminal and confirmed it is free.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">Before each card payment:</p><p class="no-margin"></p>
<p class="no-margin">1. Walk over to the terminal and pick it up. Have it physically in your hand at your register.</p><p class="no-margin"></p>
<p class="no-margin">2. Check the terminal screen — it should be on the idle screen, not in the middle of a transaction started by another cashier.</p><p class="no-margin"></p>
<p class="no-margin">3. Only after the terminal is in your hand and idle, start the payment on your POS.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_89a0c2a1d3"><b>What Happens If Two Cashiers Try to Use the Terminal at Once</b></h2><p class="no-margin"></p>
<p class="no-margin">If another cashier is already in the middle of a payment when you start one:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Their payment <b>continues normally</b> — your action does not interrupt their customer.</p><p class="no-margin"></p>
</li><li><p class="no-margin"><b>Your</b> payment will fail. The POS will show 'Payment processing...' until it times out and shows an error.</p><p class="no-margin"></p>
</li><li><p class="no-margin">You will then need to wait until the terminal is free, walk over to fetch it, and start your payment again.</p></li></ul><p class="no-margin"></p>
<p class="no-margin">To avoid this, always pick up the terminal first.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_4c84ae6197"><b>Quick Do's and Don'ts</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Do</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Don't</b></p></td></tr><tr><td><p class="no-margin">Walk to the terminal, pick it up, then start the payment on your POS.</p></td><td><p class="no-margin">Start the payment on your POS first and then go look for the terminal.</p></td></tr><tr><td><p class="no-margin">Confirm the terminal screen is idle before starting.</p></td><td><p class="no-margin">Start a payment while another cashier is mid-transaction — yours will fail.</p></td></tr><tr><td><p class="no-margin">Tell the customer to tap, insert, or swipe only after the terminal shows the amount.</p></td><td><p class="no-margin">Hand the terminal to the customer before the POS has connected to it.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_7178b64242">FAQs</h1><p class="no-margin"></p>
<p class="no-margin"><b>1. How many registers can share one terminal?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>There is no fixed limit, but the more registers share one terminal, the more often cashiers will clash on it. For busy stores, plan for one terminal per two to three active registers.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can two payments run on the terminal at the same time?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. The terminal handles one transaction at a time. The second payment will fail until the first one is complete.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3.</b> <b>Will my customer's payment be interrupted if another cashier starts a payment on the same terminal?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. The active payment continues normally. The new payment is the one that fails.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can I add a second terminal later?</b></p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Contact StoreHub Support to request a second terminal. Once it arrives, set it up as a separate payment option in BackOffice and choose which registers can use it.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h3 id="h_ed8e077243">Need Help?</h3><p class="no-margin"></p>
<p class="no-margin">Contact StoreHub Support via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</p>
```
