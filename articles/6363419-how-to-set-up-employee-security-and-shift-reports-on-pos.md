# How to Set Up Employee Security and Shift Reports on POS

## Article metadata

| Field | Value |
|---|---|
| Article ID | `6363419` |
| Public URL | https://care.storehub.com/en/articles/6363419-how-to-set-up-employee-security-and-shift-reports-on-pos |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-07-06 01:57 UTC |
| Last updated in Intercom | 2026-03-24 04:09 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **413** |
| Share of all FIN citations | 1.29% |
| Resolution rate (FIN resolved on own) | **66.1%** |
| Routing rate (FIN routed to human) | 11.6% |
| Abandon rate (customer abandoned) | 0.2% |
| Resolved count | 273 |
| Routed count | 48 |
| Abandoned count | 1 |
| Rated by customer | 64 convs |
| Average rating | 4.39 / 5 |
| Bad ratings (1-2) | 1 |
| Good ratings (4-5) | 55 |
| Avg FIN messages per conv | 12.4 |
| Avg customer messages per conv | 7.4 |
| First cited | 2025-11-20 08:22 UTC |
| Last cited | 2026-05-20 08:25 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants and store managers who need to track employee attendance (clock in/out), enable face capture for attendance verification, require manager PIN for transaction approvals, view or print shift reports, or set up employee discounts on POS.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_4bf071317e"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053822/0a02b9bb278977c06e5af453b924/asynccode?expires=1779472800&amp;signature=b86042a2cbfbcb3ea18a30cce4e1c95266ad4894a736b6416aec158a49424be1&amp;req=diEgEMl7noldW%2FMW3nq%2BgV2e0CIBdoHQPM%2Bf6F%2B8UdUL0sgxSi%2BjplrZ8xwq%0Apag5z0adS0r40GWUnJJMDerIhz0%3D%0A" width="640" height="398" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This article covers employee attendance, security, and related features on POS. You will learn how to clock in and out for attendance tracking, enable face capture for attendance verification, set up manager PIN requirements for manual transaction approvals, view and print shift reports, and offer employee discounts (automated via BackOffice or manual on POS).</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_af046f94c6"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Employees must be added in BackOffice with a 4-digit PIN. Refer to this <a href="https://care.storehub.com/en/articles/5726832-how-to-manage-your-employees-add-edit-delete-and-set-access-controls?q=how+to+set+up+promotions" target="_blank" class="intercom-content-link">article</a> for more details.</p></li></ul><ul><li><p class="no-margin">The POS register must be connected to the internet for clock in/out.</p></li></ul><ul><li><p class="no-margin">More than one employee can be clocked in at a time; only one can be signed in to make transactions at a time. See this <a href="https://care.storehub.com/en/articles/6363457-how-to-sign-in-sign-out-and-manage-shifts-on-pos" target="_blank" class="intercom-content-link">article</a>.</p></li></ul><ul><li><p class="no-margin">For face capture on Android: a compatible webcam must be purchased and plugged into the POS via USB.</p></li></ul><ul><li><p class="no-margin">For manager PIN approval: StoreHub POS app version 1.96.0 or above is required.</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_ef9d50ea4c"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_aca2a54fc0"><b>Clock In and Clock Out (Attendance)</b></h2><p class="no-margin"></p>
<p class="no-margin">Clocking in and out tracks the time an employee starts and ends work. This is separate from opening and closing shifts.</p><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 175px;"><p class="no-margin"><b>Feature</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>What It Tracks</b></p></td></tr><tr><td style="width: 175px;"><p class="no-margin">Clock in/out</p></td><td><p class="no-margin">Employee working hours (attendance)</p></td></tr><tr><td style="width: 175px;"><p class="no-margin">Open/close shift</p></td><td><p class="no-margin">Transaction data, sales figures, refunds, cancelled orders (shift report)</p></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_51f448077d"><b>Clock In</b></h3><p class="no-margin"></p>
<p class="no-margin">1. On the POS register, tap 'Clock In/Out' if you have not logged in.</p><p class="no-margin"></p>
<p class="no-margin">2. Enter your 4-digit PIN to record your attendance. A pop-up will confirm you have clocked in.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053812/a0ac6ef0f4c4924221fcd3ce769a/asynccode?expires=1779472800&amp;signature=a068971b4b1c672964a5227dc8d3ede6798d41fc4e399cc1ae59534c9c756bd3&amp;req=diEgEMl7noleW%2FMW3nq%2BgZR2P43pIWxOoumoywc921s%2BKpxWcuXBtiY1P1OI%0AVoWrC8IlxfQnJjYCJeOXU3DlEnU%3D%0A" alt="PIN entry screen and clock-in success confirmation pop-up." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_f172a25a67"><b>Clock Out</b></h3><p class="no-margin"></p>
<p class="no-margin">1. First, sign out of the register (tap the menu, then 'Sign Out').</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053883/f74662f7e195ec1b6e7aaa3413af/asynccode?expires=1779472800&amp;signature=fc8d94e708abec21a77c2f0b3f41d045522f955ea9394aaefe5d17dc95c8a44c&amp;req=diEgEMl7nolXWvMW3nq%2BgY1KK5loM9DxWmuQ7r6G10aQOPrJoknlrX%2B8YsFa%0Ae4%2FQRrK88ynSWj6c3CZECjCUZiM%3D%0A" alt="POS menu with Sign Out option." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Enter your 4-digit PIN again. A pop-up will confirm you have clocked out.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053836/99654cb2ebc65b002ae8ede66b01/asynccode?expires=1779472800&amp;signature=96a9f0744c9c9d0382b97383f7ba610f52441fdd17901e78c7740216b03ce0d1&amp;req=diEgEMl7nolcX%2FMW3nq%2BgccZPznOnQiqOtGy3GFmxDDU6miFGkEjmwiLi%2BJh%0AC25VRlFAtQxtPycSCEwA%2BXPSwaQ%3D%0A" alt="PIN entry screen and clock-out success confirmation pop-up." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_281030caa1"><b>Enable Face Capture for Attendance Tracking</b></h2><p class="no-margin"></p>
<p class="no-margin">Face capture takes a photo of the employee when they clock in or out. This does not automatically recognise employees. Instead, merchants can review the captured images in BackOffice to verify attendance.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_41adf060c8"><b>Enable in BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings', then tap 'Stores'.</p><p class="no-margin"></p>
<p class="no-margin">2. Click on your store name, then go to the 'Cashier Access Control' tab.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053880/0b269d25190356c9dcf0d26bd023/asynccode?expires=1779472800&amp;signature=d453ea80e89ef21499bffdcc6a1b297290eb0b4dbf5174a05421bcd79655e0b4&amp;req=diEgEMl7nolXWfMW3nq%2BgTHQFOYhJCZF8mItuBqJ9ZI%2BHFxiKCGcpIMqE8lG%0AYchp%2B41pSLQfn0FOE6asodYHiSQ%3D%0A" alt="Store settings with Cashier Access Control tab." width="2316" height="1476" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Security' section and toggle on 'Face Capture'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053793/cfddf139990b1b43f084d19e3a60/asynccode?expires=1779472800&amp;signature=84f75a59f5a87982d11e7abb730c0d00abaaf2484130466cc3f83c1c43a0b49c&amp;req=diEgEMl7noZWWvMW3nq%2BgRIRtXzREveK5z1TMJtJNBSh%2FjgcJzHU%2FZ1HCXmj%0Ax0CXy3CDtjF1gTG9qZ7q1QaRwi8%3D%0A" alt="Cashier Access Control Security section with Face Capture toggle." width="1946" height="536" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save'.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_6fb26bb78c"><b>Use Face Capture on iPad</b></h3><p class="no-margin"></p>
<p class="no-margin">1. When you launch the POS app, a prompt will explain the feature. Tap 'OK'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053917/9f00154e4414db584ce04e4511b1/asynccode?expires=1779472800&amp;signature=723375a019e9ec53b0e375d5115ca15dd02499ced2a4f26f93ca7a0224afa408&amp;req=diEgEMl7noheXvMW3nq%2BgWophAAvG8vNtlpptdUESOB5s3WDnUUH45nmKkTV%0A80FlHQRUYfhxGSQ%2BBOxcGUTBYxM%3D%0A" alt="Face Capture information prompt on iPad POS with OK button." width="1760" height="1328" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Allow the app to access your device's camera when prompted.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053835/9a505d72bf96293577a2b895678e/asynccode?expires=1779472800&amp;signature=5afac25c6e79765efd700fcc58b3fe2a1ab6a4eab7c89fbc7902d83cc591f651&amp;req=diEgEMl7nolcXPMW3nq%2BgRoFqbHKcmJWdiSQ0ixErEAboMx%2FgPKB1CLEgY1h%0AC4EMbjInZWV%2FTzkY%2FmWF4xBPNks%3D%0A" alt="iPad camera permission prompt for the StoreHub POS app." width="1758" height="1326" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. The employee enters their 4-digit PIN.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If there is a camera issue, employees can tap 'Skip Face Capture' to clock in/out without a photo.</i></p></li></ul><p class="no-margin"></p>
<div class="intercom-container intercom-align-center"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176085997/2c87ed2aa928a79dbe9d2c119ffd/asynccode?expires=1779472800&amp;signature=2016e647472a85a95ea2b0838ce8f71e42832f63472d678b998f373cc0e98938&amp;req=diEgEMl2mIhWXvMW3nq%2BgcA%2B38kE8tmt9irCSTCDtQp0bCYKLYlKEKZ7U0uB%0AWtgKPtR37eyY1JIgFEb%2FlQtx6pE%3D%0A" width="400" height="282" style="height: auto;"></div></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. The camera will open for the employee to take a snapshot. The face capture is taken and the employee is clocked in.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053916/4c02bbdcfb5679aafe2b9f475b63/asynccode?expires=1779472800&amp;signature=00afe8e0797f4f6db5ee09c455b4ed901d1be3f27d914629220e86b25a69bb3b&amp;req=diEgEMl7noheX%2FMW3nq%2BgZv%2BX9c9dwDu5eFrOsMz990D0Afk%2FUFOxKV3X0MU%0A2jkoo7Kf4j8qVvqsFFS8zDNvDUE%3D%0A" alt="Camera interface capturing the employee photo for attendance." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_dd1838d6f7"><b>Use Face Capture on Android</b></h3><p class="no-margin"></p>
<p class="no-margin">1. Plug a compatible webcam into your POS system via any available USB port.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Purchase a compatible webcam from the StoreHub merchandise store for your country (<a href="https://merchandise.storehub.me/products/logitech-webcam-c270" target="_blank" class="intercom-content-link">Malaysia</a>, <a href="https://merchandisephilippines.storehub.me/collections/webcam?page=1" target="_blank" class="intercom-content-link">Philippines</a>, or <a href="https://merchandiseth.storehub.me/collections/%E0%B9%80%E0%B8%A7%E0%B9%87%E0%B8%9A%E0%B9%81%E0%B8%84%E0%B8%A1?page=1" target="_blank" class="intercom-content-link">Thailand</a>).</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">2. When you launch the POS app, a prompt will explain the feature. Tap 'OK'.</p><p class="no-margin"></p>
<p class="no-margin">3. Allow the app to access the camera when prompted. Tap 'ALLOW'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053867/90e7d0b97aebb42f1e71cc93eaf1/asynccode?expires=1779472800&amp;signature=ad91b4f9a094484473354f3b102b9d764e9a209b6603a6a8f8fb9b4ea47d5f39&amp;req=diEgEMl7nolZXvMW3nq%2BgfvxOwdtSVW7ECO6RSWOnrPLEGw816j0mX8b3lon%0A55qdQ99lLtSwVJ4qoZhL0cTOmIY%3D%0A" alt="Android camera permission prompt for the StoreHub POS app." width="2100" height="1206" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. The employee enters their 4-digit PIN.</p><p class="no-margin"></p>
<p class="no-margin">5. The camera will open. Tap 'Take Snapshot and Clock In/Out' to capture the photo. The employee is clocked in.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053970/100dbcc729b117d3d14e38624752/asynccode?expires=1779472800&amp;signature=806d26af0dc8e8181d9411aaaf283c9d3e6e0937290a0a592ec950f6c49eff6f&amp;req=diEgEMl7nohYWfMW3nq%2BgdS9n0e1o2iDxp3SQnRe24kWWY5wZuKbtvK69icO%0A%2BjEgXPVT%2BOVCtdERJKvZRAj91RI%3D%0A" alt="Android camera interface with Take Snapshot and Clock In/Out button." width="2102" height="1202" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_b99be6b355"><b>View Employee Face Capture Images in BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Employees', then tap 'Timesheets'.</p><p class="no-margin"></p>
<p class="no-margin">2. Find the employee and tap 'View Image' to see their clock in/out photo in a new tab.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053878/e1a5d2d465752934ba6bd0fc291c/asynccode?expires=1779472800&amp;signature=7f8a59786561441093964a17e62807981e3ad31db56acbbea1994ad6a6f29c3e&amp;req=diEgEMl7nolYUfMW3nq%2BgSOy90J3Mk%2FbQjVDdJhlyur1DmNmpFsnpkXFCJD1%0AT93dGqQO8nNrPAh4%2FLu%2BhNFZgvo%3D%0A" alt="Employee Timesheets page with View Image link for clock-in/out photos." width="2320" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ec7b4e4c35"><b>View and Print Shift Reports</b></h2><p class="no-margin"></p>
<p class="no-margin">Shift reports show sales figures, refunds, cancelled orders, and other transaction data for a shift.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_8e7710dc50"><b>View the Shift Report</b></h3><p class="no-margin"></p>
<p class="no-margin">1. Sign in to the POS app using your 4-digit PIN.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053813/9e8c6ffbe0b9b62bcbcdeeb8af59/asynccode?expires=1779472800&amp;signature=e392ffce8405942fe4e43635add8f4510e876479b2300d43e2d912e4a1f6c88d&amp;req=diEgEMl7noleWvMW3nq%2BgW3AqeNhBr7xspKa6XZdUsuXZS8mWPmsGblsIWtG%0AgFZnRGInQ7cqeMLVvhuRV%2FWRYc0%3D%0A" alt="POS login screen with PIN entry." width="658" height="498" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. Tap the menu icon (three lines) on the top left, then tap 'Sales Report'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053897/56082eac8f2ab140b3d809281eac/asynccode?expires=1779472800&amp;signature=9e20b2cf858417b7a7dc41a5251a208064ef0b2ee295e0dd7e9acd602831aedb&amp;req=diEgEMl7nolWXvMW3nq%2BgYQwveM7jG9JATbtdItJpTCZ8VQcZ8ptY%2Fr1JiPF%0AkXgr4%2BLSXFfPPbMYF9l%2Br7OHIx8%3D%0A" alt="POS menu with Sales Report option." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. You can view the Shift Report and Daily Report. Select the information you want on the left panel.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053904/561ca9ae337ab0899da02405dc2e/asynccode?expires=1779472800&amp;signature=9a408b7e3d990ef4c41633382d5d937750c8c9b7d5c9b0cfd6ca4fa99f4cab18&amp;req=diEgEMl7nohfXfMW3nq%2BgWagIQsHoNW5%2Be02jIXCS9Tmi1VgpQLa%2BpyCEB3n%0AQ9N8UsaYdgbVS123V%2Bcdjkgbq1k%3D%0A" alt="Sales Report page with Shift Report and Daily Report options on the left panel." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_35484ee2a5"><b>Print the Shift Report</b></h3><p class="no-margin"></p>
<p class="no-margin">The shift report can print automatically when you close a shift, or you can reprint it from the Sales Report page.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Auto-print on shift close:</b></p><p class="no-margin"></p>
<p class="no-margin">1. In BackOffice, go to 'Settings', then tap 'Stores'. Click into your store.</p><p class="no-margin"></p>
<p class="no-margin">2. Go to the 'Cashier Access Control' tab. Scroll to 'Print shift report after closing shift' and select 'Yes'.</p><p class="no-margin"></p>
<p class="no-margin">3. Click 'Save'. </p><p class="no-margin"></p>
<p class="no-margin">4. On your POS Register, tap 'Sync' to apply the changes.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053905/8fe91a8808077a3171d06d3edfe9/asynccode?expires=1779472800&amp;signature=b55e8f8886ffc85f49e3365eecf39211675a13ba34f7d76183c87a7ac3866617&amp;req=diEgEMl7nohfXPMW3nq%2BgViMqlbhaE55q8I7uqr0OFhRt5%2B9%2BsTkBTgaarBc%0AVlKkR2AFK%2BQlZqLNo%2BFsQc8whe0%3D%0A" alt="Cashier Access Control showing Print shift report after closing shift set to Yes." width="2316" height="1476" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Reprint from POS:</b></p><p class="no-margin"></p>
<p class="no-margin">1. Go to the 'Sales Report' page in the POS menu.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: Ensure your account has Store Manager access configured in BackOffice to view the Sales Report option. Refer this <a href="https://care.storehub.com/en/articles/5726832-how-to-manage-your-employees#h_37d119c9fa" target="_blank" class="intercom-content-link">article</a> for the access control settings.</i></p></div><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Print Shift Report'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053846/63cf0ffb536e172c1511fa9732b9/asynccode?expires=1779472800&amp;signature=7ea61fbce834b0ee4cfb22a77e6068e1de4ac7535a90539c026c94c2739952e4&amp;req=diEgEMl7nolbX%2FMW3nq%2BgamRc7XlSBe5kKTSbHmap9P3Wn%2BO%2F%2Fe%2BkIFO4iXr%0ABTV%2F7Q%2FDDCMRJR3Py1CiCvdpisE%3D%0A" alt="Sales Report page with Print Shift Report button." width="1316" height="996" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_7a1ffa2a0d"><b>Require Manager PIN for Manual Transaction Approval</b></h2><p class="no-margin"></p>
<p class="no-margin">This feature ensures only managers can manually approve transactions for integrated payment options (GHL Terminal, DuitNow, QR Ph, PromptPay, etc.).</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_60e504852b"><b>Enable in BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Settings'.</p><p class="no-margin"></p>
<p class="no-margin">2. Tap 'Stores', then tap your store name. Go to the 'Cashier Access Control' tab.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053902/df6e425390f8b78239f17a9275a6/asynccode?expires=1779472800&amp;signature=4687bcdda3501f1a84b5fd50576097137dcbffd2c5bf354e701e99836058e546&amp;req=diEgEMl7nohfW%2FMW3nq%2BgfnIg%2FZ43bwrNMDLCz9xCEG1s%2F1RPu0HJ%2Fp5Ce3%2B%0A5VKHbZX4H5LiX00t4C12tgJ2ShM%3D%0A" alt="Store settings Cashier Access Control tab." width="2316" height="1476" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Find the 'Manually Approve Transaction' setting and change it to 'Require Manager Access'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053932/8b0e23a3312ec9587c976d5c18f4/asynccode?expires=1779472800&amp;signature=9344f9d7f0633a4fdefb12f72456eb8db185868572d66a7472b89bcd0cf1ec88&amp;req=diEgEMl7nohcW%2FMW3nq%2Bgfdia50Fc%2FRtix9nK4d7bd4qhpiYohOzQ%2FYgS5Wx%0A1XY1bnuznHXAAJ1yb9SUgolMxIk%3D%0A" alt="Cashier Access Control showing Manually Approve Transaction set to Require Manager Access." width="2316" height="1478" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">4. Tap 'Save'. Then sync your POS register.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_ad2ebab738"><b>How It Works on POS</b></h3><p class="no-margin"></p>
<p class="no-margin">1. When a cashier tries to manually approve a transaction, the system will prompt them to 'Enter Manager PIN'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053929/05560958f318a03bf04278e7acc0/asynccode?expires=1779472800&amp;signature=931e699db839bf6f07f6d95dac7945b94f663a842318b0ccde04148a3c3a0190&amp;req=diEgEMl7nohdUPMW3nq%2BgQpzYSRzAfZuZcCrjVhLL2KXuGBhcf8vXIPTaWgB%0AXNYq8%2Baj7Xl9Hga4hIb7UZ2Z4nM%3D%0A" alt="POS prompt asking the cashier to enter a Manager PIN." width="1298" height="949" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Notes:</i></b></p><ul><li><p class="no-margin"><i>If a non-manager PIN is entered, a message will appear: 'Employee does not have manager access'.</i></p></li></ul><ul><li><p class="no-margin"><i>If an incorrect PIN is entered, an error message will display.</i></p></li></ul><ul><li><p class="no-margin"><i>If a manager is already signed in, they can approve without re-entering their PIN.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">2. After the correct manager PIN is entered, add a note and reason for manual approval (this is required for audit purposes).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053856/1636ae95877530ee1df3b71de379/asynccode?expires=1779472800&amp;signature=3847aea5bd97cf65b73a44e1962804424c38ca42740ed82e76ae1b6078e55662&amp;req=diEgEMl7nolaX%2FMW3nq%2BgSusUdu1kuiky%2FjenGUaJhWmP5CAmI7B9488a4ZO%0A7qYrAcYlHontfUdAXUrRMOLqc8E%3D%0A" alt="Manual approval form with note and reason fields for audit purposes." width="658" height="498" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Enter a note and tap 'Confirm' to complete the approval.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>We recommend including the payment reference number from the customer's payment app or bank confirmation in your note. This makes it easier to verify and trace the transaction later.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_e446a5f901"><b>Check Manager Approvals in BackOffice</b></h3><p class="no-margin"></p>
<p class="no-margin">1. In your BackOffice, go to 'Offline Transactions' and tap the completed transaction.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053842/31c8b7d87700aa4342d4fbc06e59/asynccode?expires=1779472800&amp;signature=d0e4b530a393ab6aa4fcdf24409aa129be0748114c3e3280072e2d8874ad0544&amp;req=diEgEMl7nolbW%2FMW3nq%2BgRcsbhYK1arVJA66lIx%2FNINdXB6i6JHX23BiLMTE%0Amjpg7FHLqHgokSchV8phu7UICrE%3D%0A" alt="BackOffice transaction details for a manually approved transaction." width="2316" height="1478" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">2. The Activity Log will show both the cashier who performed the transaction and the manager who authorised the approval.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053814/c704637b098cca39353bcb52f1fb/asynccode?expires=1779472800&amp;signature=421948ae1a5948a518b96fb05d2d38f817d23ace142ddb2345d0f467f6093999&amp;req=diEgEMl7noleXfMW3nq%2BgVe%2BHplP1lHNzODCbWSqR6%2FdEZPDsRU1kRbShRx8%0AfIDBNOS5h%2BiWgn75wenhJ1%2FaKtY%3D%0A" alt="Transaction Activity Log showing the cashier and the approving manager." width="1954" height="2194" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. You can also check this under Employees, then Activity Log. The manager approval details appear in the description column.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2176053831/23a87a8a2419e798eae826dd2d57/asynccode?expires=1779472800&amp;signature=2e8b1df004167f43ae07d683ef0753ce4382d1b3b501b5551062873b68aff134&amp;req=diEgEMl7nolcWPMW3nq%2BgShz5je8VWW4NYYbGsCWkpSZeDDqcjyxJUjSJ6PX%0Azm6sZK6BbwhpD8cKGW64D8necSM%3D%0A" width="2320" height="1476" style="height: auto;"></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_0c005e9961"><b>Restrict Cashier Access to Customer Information</b></h2><p class="no-margin">This feature lets you control whether cashiers can see customer phone numbers and email addresses on POS. When disabled, cashiers see masked data (e.g. +6xxxxxxx78, <a href="mailto:axxxxx@gmail.com" target="_blank" class="intercom-content-link">axxxxx@gmail.com</a>). Store managers can reveal full details at any time using their Manager PIN.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">This is especially useful for businesses with high staff turnover or multiple branches, where protecting customer data from misuse by front-line staff is a priority.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_096e0e1322"><b>Enable or Disable in BackOffice</b></h3><p class="no-margin">1. In your BackOffice, go to the 'Stores' page.</p><p class="no-margin"></p>
<p class="no-margin">2. Click on the store you want to edit.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441043/d93cc25bb16b11020fcb1782446f/asynccode?expires=1779472800&amp;signature=da43f21d7c905bc2a508f04a5796b1a903d46528c58b2f38e959f73e902d1dac&amp;req=diEuEs16nIFbWvMW3nq%2BgSSNO5vrJZn5cQX1BeJwhze9wUUhx982zHeHckPi%0Ajiob100tqdteGBcXUVotu7tfQiM%3D%0A" alt="Store settings page with Edit button." width="2322" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">3. Scroll down to the 'Cashier Customer Access Control' section. Find the 'View Customer Info' dropdown.</p><p class="no-margin"></p>
<p class="no-margin">4. Set 'View Customer Info' to 'No' to restrict access. Set it to 'Yes' to allow full access (this is the default).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441038/d332fcad3250155c0a98023957d2/asynccode?expires=1779472800&amp;signature=fcaa242ec0a5a8ed31420cbc4f3874edeff802b67e05d64f01ae330d39a26520&amp;req=diEuEs16nIFcUfMW3nq%2BgbVVUSO9tYOan4OAJTVOjmcWVlVNWO1jUS1mmqZR%0A1m7SDamYYZpzRkyMH0ddoY18EcM%3D%0A" alt="View Customer Info dropdown set to No" width="1850" height="1408" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">5. Tap 'Save'. The change takes effect on POS after syncing.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><i>Note: Below the setting, you will see a recommendation: "For increased customer data protection, we also recommend going to your Receipt Templates and disabling 'Show Customer Info on Receipt'." The link takes you directly to your receipt settings.</i></p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_9e44734a04"><b>What Cashiers See When 'View Customer Info' Is Set to 'No'</b></h2><p class="no-margin">Once this setting is disabled, here is what changes for cashiers on the POS:</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Adding a customer to a transaction:</b></p><p class="no-margin"></p>
<p class="no-margin">1. When a cashier taps 'Add Customer', the customer list opens but all phone numbers are masked (e.g. +6xxxxxxx78).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441037/975512cef4ddd73328305170e9f5/asynccode?expires=1779472800&amp;signature=13f952bba5fedcc3d6ea7b1e7c0b610ab77c0d1a46473b2b2018e2cc93040df8&amp;req=diEuEs16nIFcXvMW3nq%2BgdlzmXp0qwZNTEsBilY%2FbwzXP0hMniby3tSwrn2B%0A0g6m%2BWevRdt8juPOYDDTxU5t0v0%3D%0A" alt="Add Customer screen showing customer list with masked phone numbers." width="2916" height="1484" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. The cashier can still search for customers using the search bar. Results appear, but phone numbers remain masked.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441042/0b22f076c4dc6cf70e95e372e469/asynccode?expires=1779472800&amp;signature=9778f2021ad9fa62dd5fb685528af4ea3c4f9f66e8ea730ac40b9d6264d7d28a&amp;req=diEuEs16nIFbW%2FMW3nq%2BgRE0BFHCfGcFzNRZTSz1859v3KtAF%2BbEpHMGK69R%0An48F32%2FeKVYqblfceIU7lBrXCXo%3D%0A" alt="Customer search results showing masked phone numbers." width="2912" height="1484" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">3. Creating a new customer on POS is not affected. Cashiers can still add new customers as usual.</p><p class="no-margin"></p>
<p class="no-margin"><b>Viewing a customer profile:</b></p><p class="no-margin"></p>
<p class="no-margin">1. When a cashier opens a customer profile, all personal information is masked:</p><p class="no-margin"></p>
<ul><li><p class="no-margin">Phone number is masked (e.g. +6xxxxxxx78)</p></li><li><p class="no-margin">Email address is masked (e.g. <a href="mailto:axxxxx@gmail.com" target="_blank" class="intercom-content-link">axxxxx@gmail.com</a>)</p><p class="no-margin"></p>
</li></ul><div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441046/2b106d9da4e0ef3d825bca6cb937/asynccode?expires=1779472800&amp;signature=e8a5a636d9432843e6343442bad33e980210db4d31d8e602e6920eaf7cbbd0e1&amp;req=diEuEs16nIFbX%2FMW3nq%2Bga%2BndBjGTwy0ZmcEoJBZ0LRr1IA3tybv2CCZdsQy%0ABbVIkd4Gb5Gx%2BvMtJOk1NAMubAc%3D%0A" alt="Customer profile page showing masked phone number and email address" width="2914" height="1474" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">2. An eye icon is available on the profile. Tapping it will prompt for a Manager PIN.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441047/3c19a78617f547b05425433383ad/asynccode?expires=1779472800&amp;signature=0e48ce359abd16cbf926377829a3938b036a1de1a9280d6a5b76cc9af3bd1769&amp;req=diEuEs16nIFbXvMW3nq%2BgXq738YP8ECtPMr1qyAPVMTNoDzMSSoxG3Xcm%2BLj%0A9Wbb%2Ftx4VTdjCQ0dL3SCi%2FYMzrg%3D%0A" alt="Manager PIN prompt to reveal full customer details." width="2910" height="1472" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">3. If the correct Manager PIN is entered, the full phone number and email address become visible.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441039/a774d273612fa7104fa6ab564357/asynccode?expires=1779472800&amp;signature=a5b17dd9ab9748bbc30ddaa4b5a0f70f85d379e09412d3726723361212f4bec1&amp;req=diEuEs16nIFcUPMW3nq%2BgQkbn4ZhPIssA7CAvR1cK3fKU%2Bfaq1TXyNsimYaG%0AJt6Z8UaUW1vUBxwq6foFzfuYfzo%3D%0A" alt="Customer profile showing full phone number and email after Manager PIN entry" width="2916" height="1478" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">4. If the PIN is entered incorrectly, an error message appears and the cashier can retry or dismiss the prompt.</p><p class="no-margin"></p>
<p class="no-margin"><b>Updating a customer profile:</b></p><p class="no-margin"></p>
<p class="no-margin">When a cashier taps the 'Update Profile' on a customer's profile, the POS displays a Manager PIN prompt.</p><p class="no-margin"></p>
<ul><li><p class="no-margin">If the correct Manager PIN is entered, the profile update form opens with full (unmasked) customer data visible.</p></li><li><p class="no-margin">If the cashier dismisses the prompt or enters an incorrect PIN, the update form does not open.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note: </i></b><i>If 'View Customer Info' is set to 'Yes', or the signed-in user is a store manager, tapping 'Update Profile' opens the form directly without asking for a PIN.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>Viewing the Transactions page:</b></p><p class="no-margin"></p>
<p class="no-margin">When a cashier views the Transactions page, any customer phone numbers shown are masked (e.g. +6xxxxxxx78).</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2194441054/87051b32d2ea6bdb7b62bc12083d/asynccode?expires=1779472800&amp;signature=526c3ce1008ac3cee6cc7da6aa79fc961d5f86d5c8171998eda4c3050a65924a&amp;req=diEuEs16nIFaXfMW3nq%2BgYZSTIVCh6oEEIwPIZG%2Bj3g%2B8n6ApAIneC18mBGZ%0AzeMlaH1HujCwPN94utyVAeMJ%2BVI%3D%0A" alt="Transactions page showing a masked customer phone number." width="1954" height="1472" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">An eye icon is available next to the masked phone number. Tapping it will prompt for a Manager PIN.</p><ul><li><p class="no-margin">If the correct Manager PIN is entered, the full phone number becomes visible.</p></li></ul><ul><li><p class="no-margin">If the PIN is entered incorrectly, an error message appears and the cashier can retry or exit.</p><p class="no-margin"></p>
</li></ul><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note: </i></b><i>Store managers or users with unrestricted access will always see the full phone number on the Transactions page, regardless of this setting.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_9a585cf2bb"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 218px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Face capture camera not working</p></td><td><p class="no-margin">On iPad, allow camera access in device settings. On Android, make sure the webcam is plugged into a USB port and the app has camera permission. Employees can tap 'Skip Face Capture' to clock in/out without a photo.</p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Shift report not printing automatically</p></td><td><p class="no-margin">In BackOffice, go to Settings, Stores, Cashier Access Control. Set 'Print shift report after closing shift' to Yes.</p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Manager PIN prompt not appearing</p></td><td><p class="no-margin">Make sure 'Manually Approve Transaction' is set to 'Require Manager Access' in BackOffice. Update the POS app to version 1.96.0 or above. Sync the POS after changing settings.</p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Non-manager employee able to approve transactions</p></td><td><p class="no-margin">The setting may be set to 'Any Cashier'. Change it to 'Require Manager Access' in BackOffice, then sync.</p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Customer data is still visible to cashiers after disabling</p></td><td><p class="no-margin">Ask the cashier to sync their POS. The setting takes effect after sync.</p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Manager PIN prompt not appearing when tapping Update Profile</p></td><td><p class="no-margin">If 'View Customer Info' is set to 'Yes', no PIN is required. Check the setting in BackOffice. Also, ensure the POS app is up to date.</p></td></tr><tr><td style="width: 218px;"><p class="no-margin">Cashiers can still create new customers with full details</p></td><td><p class="no-margin">This is expected. The setting only controls visibility of existing customer data. Creating new customers is not affected.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_b7e31703b7"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. What is the difference between clocking in/out and opening/closing shifts?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Clocking in/out tracks when an employee starts and ends work (attendance). Opening/closing shifts is about the till and shift report (sales, refunds, cancelled orders).</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can more than one employee be clocked in at the same time?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Multiple employees can be clocked in, but only one can be signed in to make transactions at a time.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Where can I view employee timesheets?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>In BackOffice, go to Employees, then Timesheets. You can view clock in/out times and face capture images.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. Does face capture automatically recognise employees?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. It captures a photo for merchants to review in BackOffice. It does not perform facial recognition.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>5. What if the camera is not working during clock in/out?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Employees can tap 'Skip Face Capture' to clock in/out without taking a photo. Check your camera permissions or webcam connection.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. Can I print a shift report without closing the shift?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Shift reports can only be printed after the shift is closed. Once you open a new shift, the previous shift report is no longer available on the POS. You can still view past shift reports in BackOffice under Reports.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>7. Can any cashier approve manual transactions?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>It depends on your setting. If set to 'Any Cashier', any employee can approve. If set to 'Require Manager Access', only a manager PIN will work.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>8. Where can I see which manager approved a transaction?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>In BackOffice, go to Offline Transactions and tap the transaction. The Activity Log shows both the cashier and the approving manager. You can also check under Employees, then Activity Log.</i></p></div><p class="no-margin"><br>​<b>9. What does the 'View Customer Info' setting do?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>It controls whether cashiers can see customer phone numbers and email addresses on POS. When set to 'No', this information is masked.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>10. Which parts of the POS are affected by customer info restriction?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>The customer list (when adding a customer to a transaction), customer profile view, the Update Profile flow, and the Transactions page.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>11. Can store managers still see full customer details?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Store managers can see full customer data at any time. They can also enter their Manager PIN to reveal masked data for cashiers.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>12. Can cashiers still create new customers when the setting is off?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. Creating a new customer on POS is not affected by this setting. It only controls visibility of existing customer data.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>13. Does this setting affect customer information on receipts?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Receipt content is controlled separately. For full data protection, also disable 'Show Customer Info on Receipt' in your Receipt Templates.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via live chat in your StoreHub app or email <a href="mailto:support@storehub.com" target="_blank" class="intercom-content-link">support@storehub.com</a>.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b></p><p class="no-margin"><i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
