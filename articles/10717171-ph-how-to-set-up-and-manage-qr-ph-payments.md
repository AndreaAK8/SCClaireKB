# [PH] How to Set Up and Manage QR Ph Payments

## Article metadata

| Field | Value |
|---|---|
| Article ID | `10717171` |
| Public URL | https://care.storehub.com/en/articles/10717171-ph-how-to-set-up-and-manage-qr-ph-payments |
| State | **published** |
| Locale | en |
| Created in Intercom | 2025-03-06 03:11 UTC |
| Last updated in Intercom | 2026-03-06 03:28 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **387** |
| Share of all FIN citations | 1.21% |
| Resolution rate (FIN resolved on own) | **59.9%** |
| Routing rate (FIN routed to human) | 22.5% |
| Abandon rate (customer abandoned) | 0.3% |
| Resolved count | 232 |
| Routed count | 87 |
| Abandoned count | 1 |
| Rated by customer | 55 convs |
| Average rating | 4.33 / 5 |
| Bad ratings (1-2) | 5 |
| Good ratings (4-5) | 44 |
| Avg FIN messages per conv | 12.5 |
| Avg customer messages per conv | 8.4 |
| First cited | 2025-11-20 03:05 UTC |
| Last cited | 2026-05-19 16:04 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants in the Philippines who want to accept QR Ph payments on their POS, and backoffice admins who manage payment settings.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_9a9b825127"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540086/6ac7fec889863b697de417429e82/asynccode?expires=1779472800&amp;signature=b14190e0900b9cc230d020fbdf78682ccd82f37c0efcc44356851eae80ee04a0&amp;req=diEkFMx6nYFXX%2FMW3nq%2BgYBRQqQ7ehgZ32B6Gdh0%2BgK5RGE9PKW7wL8%2FGQIw%0AZgexd8Y4mGJOa6U4vaolHVXEUoU%3D%0A" width="1206" height="748" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This article covers everything you need to accept QR Ph payments with StoreHub, from registering for QR Ph and setting it up in BackOffice, to processing payments on your POS, handling refunds and cancellations, tracking manually approved transactions, and editing or removing QR Ph settings. QR Ph is the Philippines' national QR code standard, enabling fast, secure, and contactless payments across banks and e-wallets.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_a146fb7aa3"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">A StoreHub BackOffice account with access to 'Settings'.</p></li></ul><ul><li><p class="no-margin">A stable internet connection.</p></li></ul><ul><li><p class="no-margin">POS devices updated to version 1.83.1 or above (e.g. Sunmi D3 Pro, iMin Falcon 1).</p></li></ul><ul><li><p class="no-margin">An Activation Code from your QR Ph registration (you will get this via email after approval. See the registration steps below).</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>QR Ph does not support direct refunds or cancellations. Refunds must be processed through a different payment method, such as cash.</i></p></li></ul><ul><li><p class="no-margin"><i>If you choose to test transactions with QR Ph, an MDR charge will apply and the payment cannot be refunded. For this reason, testing is strongly discouraged.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_71e61e2995"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_18107a2b80"><b>Register for QR Ph</b></h2><p class="no-margin"></p>
<p class="no-margin">1. Visit the <a href="https://lp.storehub.com/qrph-bo-onboarding/" target="_blank" class="intercom-content-link">QR Ph Landing Page</a> to sign up.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540114/00127edda99b2497bc42327d8b4c/asynccode?expires=1779472800&amp;signature=f5cb1743a777d0bcefc5929e1a19a1bea7a61a3cddc7ee9363e20d95a66a0e0b&amp;req=diEkFMx6nYBeXfMW3nq%2BgYr3YMBdSSvBhnh0CrB9HPPEc54vt%2F%2BuziCKQv0t%0AVMahKnsQEyOBKwdS8laCcfm3Tic%3D%0A" alt="QR Ph Landing Page with the sign-up option visible." width="2386" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Fill out the registration form with your business details.</p><p class="no-margin"></p>
<p class="no-margin">3. Submit the form for processing.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>KYC processing usually takes up to 3 working days. You will receive your Activation Code via email once your account is approved. If it has been more than 3 days, contact the QR Ph support team (see the Troubleshooting section below).</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_e7307fcf96"><b>Set Up QR Ph in BackOffice</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings', then 'Payment Options'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click 'Add Payment Option'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540083/be706551304ad164f90360d5fc5b/asynccode?expires=1779472800&amp;signature=a1977e05b85f094c9ebfebc93276aa85a080f0edcf9333cbd04b96980819155b&amp;req=diEkFMx6nYFXWvMW3nq%2BgfNAW0y%2B4eNiGhnGn9n%2B4%2BZj%2FyvqzuUzK9QPUXon%0AlquweSQYpvUUoVgA8Y5xDvA2nw8%3D%0A" alt="Payment Options page with the Add Payment Option button visible." width="2370" height="1472" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Select 'QR Code' as the payment type.</p><p class="no-margin"></p>
<p class="no-margin">4. Choose 'Modulus Labs - QR Ph' as the provider.</p><p class="no-margin"></p>
<p class="no-margin">5. Select 'Dynamic QR Code' as the QR type.</p><p class="no-margin"></p>
<p class="no-margin">6. Select the stores and registers where you want QR Ph to be available.</p><p class="no-margin"></p>
<p class="no-margin">7. Enter your Activation Code (the code you received by email after registration).</p><p class="no-margin"></p>
<p class="no-margin">8. Click 'Save' to finish the setup.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540050/d66bdecd56d1dcc83fb07c7a7367/asynccode?expires=1779472800&amp;signature=977db4e9dec729cf6b9f188c15cf0bc20253fbecc3e3758e52d53c507542f2bc&amp;req=diEkFMx6nYFaWfMW3nq%2BgXdsN5Or%2FgqQJSuFzxkjTyWkDdnFPexluqFp%2BuYR%0AbOgxJh7pFxUjRaTW3BTlUiaP%2Fi8%3D%0A" alt="QR Ph payment setup form in BackOffice showing QR Code as payment type, Modulus Labs - QR Ph as provider, Dynamic QR Code as QR type, store and register selection checkboxes, Activation Code input field, and the Save button." width="1250" height="818" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>You can enable QR Ph for multiple stores and registers at the same time.</i></p></li></ul><ul><li><p class="no-margin"><i>You cannot save without entering an Activation Code.</i></p></li></ul><ul><li><p class="no-margin"><i>If you have not received your code, contact <a href="https://care.storehub.com/en/articles/5727105-contact-us-how-to-contact-us-via-live-chat" target="_blank" class="intercom-content-link">StoreHub Customer Care</a> or the QR Ph support team.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">9. On your POS, sync the device to pull in the new payment option.</p><p class="no-margin"></p>
<p class="no-margin">10. Confirm that the QR Ph payment option now appears on the POS checkout page.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540089/afbaeeb6fba8aefff86a9f8652d0/asynccode?expires=1779472800&amp;signature=645c7b5fd4a22b8c83f1c987c58ea9843d8570952b95d7c6a19e11b7caa87c62&amp;req=diEkFMx6nYFXUPMW3nq%2BgTLiRP0DvPFjfWzvm0QIBzE6VFSLjUEihqRYY2vP%0Aa66j9Ue0tlZ%2Bshl4qwzGJHOkh%2Bc%3D%0A" alt="POS checkout page with QR Ph listed as a payment method." width="2074" height="1178" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_a92569e30d"><b>Accept a QR Ph Payment on POS</b></h2><p class="no-margin"></p>
<p class="no-margin">1. At checkout, select 'QR Ph' as the payment method.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540092/e0a8abdec835884c3c9ce0563acd/asynccode?expires=1779472800&amp;signature=b08cdc5861f431ef6502d075e877bbba6f3d194771965cab9bcf59d260f4c098&amp;req=diEkFMx6nYFWW%2FMW3nq%2BgQj8UKgYDiqu%2F26cuLQNdEcNIcc%2FC9yFXrC5BIQu%0AhrAB%2B8SQKuEVp8c4Jn3ueZbXHGY%3D%0A" alt="POS checkout screen with QR Ph selected as the payment method." width="2074" height="1178" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. A dynamic QR code will appear on your screen. The display differs depending on your setup:</p><p class="no-margin"></p>
<p class="no-margin">a. On the Cashier-Facing Screen:</p><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540072/58c2362c77e5a2a4ee541ee8fd9b/asynccode?expires=1779472800&amp;signature=73d66acdda56d0644d48336a2bcdd17dbe42f4f6c0e991ac2074e2a93b6d8d5e&amp;req=diEkFMx6nYFYW%2FMW3nq%2BgTT8nFQYkz7%2BUIWpV2JA7%2FXyQsnPomtsLMPYk1w1%0AzBxV89KkXvboU4HOlzn63C7UnnE%3D%0A" alt="Dynamic QR code displayed on the cashier-facing POS screen for the customer to scan." width="2306" height="1292" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">b. On the Customer-Facing Display App:</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540061/d6d130ec171485ccdab2a6e676bc/asynccode?expires=1779472800&amp;signature=d2b59a5edc7191713a0ef63606f8b45d692f3a70c5c32d6d1d4bf3f2a0226e42&amp;req=diEkFMx6nYFZWPMW3nq%2BgU7HUWUWwrL3BPeSzCuWQ%2B5Q9pMituGE9kcrY%2Fa4%0AYQNHT5t8%2FZLEDJHwasRHWzxNUjQ%3D%0A" alt="Dynamic QR code displayed on the customer-facing display app for the customer to scan directly." width="1558" height="988" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. The customer scans the QR code using their banking or e-wallet app.</p><p class="no-margin"></p>
<p class="no-margin">4. Once payment is successful, the transaction is automatically marked as complete.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>To find out which banks and e-wallets QR Ph supports, check the Sender section of the official QR Ph participants list <a href="https://www.bsp.gov.ph/PaymentAndSettlement/QR%20Ph%20P2M%20Participants.pdf" target="_blank" class="intercom-content-link">here</a>.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_3325a6f60e"><b>Manually Approve a QR Ph Payment</b></h2><p class="no-margin"></p>
<p class="no-margin">If the payment status is not confirmed (for example, due to internet issues), you can manually approve the transaction on the POS.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Before manually approving, always check the payment status on the customer's phone or payment app to confirm the payment went through. Incorrect approvals can lead to financial discrepancies.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">1. On the POS transaction screen, tap the '...' menu at the top right.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap on 'Approve Manually'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540079/ccd422839cf139220a378ca12096/asynccode?expires=1779472800&amp;signature=18580e99c2156a89b855be4b521d97f64599fcff72efcfd7dc2ff4744d9c2373&amp;req=diEkFMx6nYFYUPMW3nq%2BgWnDEtbEZYp99fpcoeMT33UrBnQxsWaCsH7r9OzP%0AYH8%2FcFh9Kux0ioAfz9vGhLLoGe4%3D%0A" alt="Dropdown menu showing the Approve Manually option." width="658" height="498" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Add a note and reason for manual approval (this is required for audit purposes).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540035/c35f15accb5a98d3989e3a0b477b/asynccode?expires=1779472800&amp;signature=bb2d64b53382df2e66102246d877b000e82350780ffd11038930d0b37ac61fc3&amp;req=diEkFMx6nYFcXPMW3nq%2Bgfzl4CDV1Rr5SjFsfrrhO%2BI8KvLoty3NhUiN0a9t%0AQO2J2YMK4332IVS31jVQhQMt1%2FU%3D%0A" alt="Manual approval form with note and reason fields for audit purposes." width="658" height="498" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>We recommend including the payment reference number from the customer's payment app or bank confirmation in your note. This makes it easier to verify and trace the transaction later.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">4. Confirm the approval.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_9e1426ebb1"><b>Track Manually Approved Transactions</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Offline Transactions'.</p><p class="no-margin"></p>
<p class="no-margin">2. Find the manually approved QR Ph transaction in the list.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540084/8374f600eb9b583f921aa89e4e0e/asynccode?expires=1779472800&amp;signature=24a520486826fd865981c1b096ecbd75efc231a95b0df7ff9bca0e05cdfc6589&amp;req=diEkFMx6nYFXXfMW3nq%2BgUeNKkG8sLcbXUyTAnWgREz0dG%2FpD0fxr5V1r1%2Fq%0AnsNoj4tb3vnFbmCLRkJ15jXoP7M%3D%0A" alt="Offline Transactions list showing a manually approved QR Ph transaction." width="2370" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Open the transaction to view the details. The following fields are shown:</p><ul><li><p class="no-margin">Approved Manually At: the date and time the transaction was manually approved.</p></li></ul><ul><li><p class="no-margin">Approved Manually By: the name or ID of the staff member who approved it.</p></li></ul><ul><li><p class="no-margin">Reason for Manual Approval: the explanation given during approval.</p></li></ul><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540065/14ae67050328afea41df84765f9e/asynccode?expires=1779472800&amp;signature=600dbc91ab34ff0958a2af4aab961dc357d82f56c93ee93bcef1741f61ed1ca0&amp;req=diEkFMx6nYFZXPMW3nq%2BgcyawW9QFIR04qqecCQiN0EOxwIJ%2BkXwOQav8q73%0Ah5Qnu83lUwtf%2B7Z8vrNHecaulrc%3D%0A" alt="Transaction detail view showing Approved Manually At, Approved Manually By, and Reason for Manual Approval fields." width="2304" height="1316" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_1cea64727d"><b>Cancel a QR Ph Transaction</b></h2><p class="no-margin"></p>
<p class="no-margin">Since QR Ph does not support direct refunds, cancellations are processed with a cash refund.</p><p class="no-margin"></p>
<p class="no-margin">1. On POS, open the transaction you want to cancel.</p><p class="no-margin"></p>
<p class="no-margin">2. Select the reason for the cancellation.</p><p class="no-margin"></p>
<p class="no-margin">3. A prompt will appear: "QR Ph does not support refunds of transactions to customer's e-Wallet, you will have to refund by cash. Proceed to cancel?"</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540075/13ac4aa71239436ea75bedb54e2b/asynccode?expires=1779472800&amp;signature=84ae671f788fda9c6d269df35e0eef9237d2de7cf0d67fdf22e8abcf033fc2d3&amp;req=diEkFMx6nYFYXPMW3nq%2BgafQFhvUKVGXRMhBWlZXAD7GMu01D1FUMbCXNXdm%0A8s6fjEEtuf7BBc7ynUgj4pY%2BUJ4%3D%0A" alt="Prompt confirming that the QR Ph refund will be processed as cash." width="1770" height="1336" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'OK' to confirm the cancellation and proceed with a cash refund to the customer.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>The 'Cancel Transaction' feature is available on the POS but blocked in BackOffice for QR Ph transactions.</i></p></li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132578118/691bc605f3bea4d1eeddab868132/asynccode?expires=1779472800&amp;signature=9780e4f468910c68583955df38b0d7e2497f288ab7dc1626af523d7c16496046&amp;req=diEkFMx5lYBeUfMW3nq%2BgWMhH3wn5QJ%2FJxiXAAuKdpOq6Ja5JLrsiRs9%2FseJ%0AXFP3YOIX9Q7OxXilUX0oNgQK%2F%2FM%3D%0A" width="2370" height="1470" style="height: auto;"></div><p class="no-margin"></p>
<ul><li><p class="no-margin"><i>When issuing a refund, QR Ph will not be available as a refund payment method. Refunds must be processed through cash or another payment method.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_72de306fb5"><b>Edit QR Ph Settings</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Settings', then 'Payment Options'.</p><p class="no-margin"></p>
<p class="no-margin">2. Find the QR Ph payment option and click 'Edit'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540090/ef9732ae14f90c7292f43a849ce3/asynccode?expires=1779472800&amp;signature=3a6927a9fafb61c8070c4b12a0f4e1aa3a12b932716ca639ff0f28da14279ce9&amp;req=diEkFMx6nYFWWfMW3nq%2BgbGE%2FxZIHMPGKLtsvxDWSIARQo7aLHAq62td%2BVBA%0AfZd%2BIzQgbokbu%2BNIT9zbuloLtuo%3D%0A" alt="Payment Options list showing the QR Ph entry with the Edit button." width="2370" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Update the Activation Code, store selection, register selection, or other settings as needed.</p><p class="no-margin"></p>
<p class="no-margin">4. Click 'Save' to apply your changes.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ea05545e25"><b>Delete QR Ph Settings</b></h2><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Settings', then 'Payment Options'.</p><p class="no-margin"></p>
<p class="no-margin">2. Find the QR Ph payment option and click 'Delete'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2132540134/dfe59a670f48bc20166db5d0ccc0/asynccode?expires=1779472800&amp;signature=17aeb7861cfc73525a9c3ec8c856f2aafa60f6b38b82bb0cb6ee2d590f13d0dd&amp;req=diEkFMx6nYBcXfMW3nq%2BgdK0AePtAoK8wBVWsC7TSPq5sHyIyNBknmT%2FGElV%0AVk227p3VHyvh%2BX6UvJywCMisvUQ%3D%0A" alt="Payment Options list showing the QR Ph entry with the Delete button." width="2370" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Confirm the deletion when prompted.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_544d604413"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e1eaff; width: 225px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e1eaff;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Dynamic QR code fails to generate</p></td><td><p class="no-margin">Check your internet connection. Verify that the Activation Code is correctly entered in BackOffice. Make sure your POS device is on version 1.83.1 or above.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Payment status not confirmed after customer scans</p></td><td><p class="no-margin">Check the payment status on the customer's phone first. If the payment went through, manually approve the transaction on the POS (see 'Manually Approve a QR Ph Payment' above).</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">QR Ph not showing on POS</p></td><td><p class="no-margin">Confirm that QR Ph is enabled for the correct store and register in BackOffice. Sync your POS device after making changes.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Customer scans the QR code but the transaction does not complete</p></td><td><p class="no-margin">Check the payment status on the customer's phone. If the payment is not confirmed on their end, ask the customer to try again. If the issue continues, contact the QR Ph support team.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Error code 10000001:</p><p class="no-margin">Account Locked</p></td><td><p class="no-margin">Contact the QR Ph support team to unlock your account.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Error code 10000002:</p><p class="no-margin">Account is not active</p></td><td><p class="no-margin">Contact the QR Ph support team to activate your account.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Error code 10000003:</p><p class="no-margin">Account not found</p></td><td><p class="no-margin">Verify that your registration was completed and approved. Contact the QR Ph support team if the issue persists.</p></td></tr><tr><td style="width: 225px;"><p class="no-margin">Activation Code not received after 3 working days</p></td><td><p class="no-margin">Contact the QR Ph support team: Call, SMS, Viber, or WhatsApp at +63 968 391 3872 (service hours: 9:30 AM – 9:30 PM).</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f97dbabaf3"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. What is QR Ph and how does it work?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>QR Ph is the Philippines' national QR code payment standard. It lets customers scan a QR code using their banking or e-wallet app to pay, no cash or card needed. When enabled on your StoreHub POS, a dynamic QR code is displayed at checkout for the customer to scan.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Which banks and e-wallets support QR Ph?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Here's a list of QRPh Supported Banks and E-wallets for your easier reference.</i></p><p class="no-margin"></p>
<p class="no-margin"><b><i>Banks</i></b></p><ol><li><p class="no-margin"><i>Asia United Bank Corporation (AUB)</i></p></li><li><p class="no-margin"><i>Bank of the Philippine Islands (BPI)</i></p></li><li><p class="no-margin"><i>BDO Unibank Inc.</i></p></li><li><p class="no-margin"><i>Metropolitan Bank and Trust Company (MetroBank)</i></p></li><li><p class="no-margin"><i>Philippine National Bank (PNB)</i></p></li><li><p class="no-margin"><i>Rizal Commercial Banking Corporation (RCBC)</i></p></li><li><p class="no-margin"><i>Robinsons Bank Corporation</i></p></li><li><p class="no-margin"><i>Security Bank Corporation</i></p></li><li><p class="no-margin"><i>Union Bank of the Philippines (UBP)</i></p></li><li><p class="no-margin"><i>China Banking Corporation</i></p></li><li><p class="no-margin"><i>Land Bank of the Philippines</i></p></li><li><p class="no-margin"><i>AllBank (A Thrift Bank), Inc.</i></p></li><li><p class="no-margin"><i>Queen City Development Bank, Inc. or QueenBank, A Thrift Bank</i></p></li><li><p class="no-margin"><i>Sterling Bank of Asia, Inc. (A Savings Bank)</i></p></li><li><p class="no-margin"><i>Philippine Savings Bank</i></p></li><li><p class="no-margin"><i>Cebuana Lhuillier Rural Bank, Inc.</i></p></li><li><p class="no-margin"><i>Rural Bank of Guinobatan, Inc.</i></p></li><li><p class="no-margin"><i>SeaBank Philippines Inc. (A Rural Bank)</i></p></li><li><p class="no-margin"><i>GoTyme Bank Corporation</i></p></li></ol><p class="no-margin"><b><i>E-Wallets</i></b></p><ol><li><p class="no-margin"><i>GCash (G-Xchange, Inc.)</i></p></li><li><p class="no-margin"><i>Maya Philippines, Inc.</i></p></li><li><p class="no-margin"><i>ShopeePay Philippines, Inc.</i></p></li></ol><p class="no-margin"><b><i>Other issuers</i></b></p><ol><li><p class="no-margin"><i>GrabPay (Gpay Network PH, Inc.)</i></p></li><li><p class="no-margin"><i>PPS-PEPP Financial Services Corporation</i></p></li><li><p class="no-margin"><i>Starpay Corporation</i></p></li><li><p class="no-margin"><i>TayoCash, Inc.</i></p></li><li><p class="no-margin"><i>Traxion Pay, Inc.</i></p></li><li><p class="no-margin"><i>USSC Money Services, Inc.</i></p></li><li><p class="no-margin"><i>Zybi Tech, Inc.</i></p></li><li><p class="no-margin"><i>CIS Bayad Center, Inc.</i></p></li><li><p class="no-margin"><i>DCPAY Philippines, Inc.</i></p></li></ol></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Can I enable QR Ph for multiple stores and registers?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. During setup in BackOffice, you can select multiple stores and registers to enable QR Ph on all of them at once.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Can I use QR Ph for online orders?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. QR Ph can be selected as a payment option for both offline and online orders on the POS.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Can I refund a QR Ph transaction back to the customer's e-wallet?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. QR Ph does not support direct refunds. Refunds must be processed manually through a different payment method such as cash.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. What should I do if the dynamic QR code fails to generate?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Check your internet connection and try again. If you see an error code, refer to the Troubleshooting section above. Make sure your POS is on version 1.83.1 or above.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. What are the fees for using QR Ph?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>For details on QR Ph fees and MDR charges, contact StoreHub Support or the QR Ph support team.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>8. What should I do if I do not receive my Activation Code?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>KYC processing usually takes up to 3 working days. If you have not received your code after 3 days, contact the QR Ph support team at +63 968 391 3872 (Call, SMS, Viber, or WhatsApp), available 9:30 AM – 9:30 PM.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>9. How are QR Ph transactions shown in Z-Reading and X-Reading reports?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>QR Ph appears as a separate payment method in your Z-Reading and X-Reading reports, similar to how other payment methods are displayed.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>10. What happens if the internet goes down during a QR Ph payment?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The customer can still complete the payment on their end. However, the POS may not receive confirmation automatically. Check the payment status on the customer's phone, then manually approve the transaction on the POS if needed.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via live chat in your StoreHub app or email support@storehub.com.</i></p><p class="no-margin"></p>
<p class="no-margin"><i>For QR Ph-specific issues (error codes, activation, account issues), contact the QR Ph support team:</i></p><ul><li><p class="no-margin"><i>Service hours: 9:30 AM – 9:30 PM</i></p></li></ul><ul><li><p class="no-margin"><i>Call, SMS, Viber, or WhatsApp: +63 968 391 3872</i></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b></p><p class="no-margin"><i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
