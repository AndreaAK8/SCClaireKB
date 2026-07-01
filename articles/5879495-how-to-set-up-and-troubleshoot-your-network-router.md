# How to Set Up and Troubleshoot Your Network Router

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5879495` |
| Public URL | https://care.storehub.com/en/articles/5879495-how-to-set-up-and-troubleshoot-your-network-router |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-01-12 06:55 UTC |
| Last updated in Intercom | 2026-04-14 04:22 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

| Metric | Value |
|---|---|
| Times cited by FIN | **119** |
| Share of all FIN citations | 0.37% |
| Resolution rate (FIN resolved on own) | **40.3%** |
| Routing rate (FIN routed to human) | 49.6% |
| Abandon rate (customer abandoned) | 0.0% |
| Resolved count | 48 |
| Routed count | 59 |
| Abandoned count | 0 |
| Rated by customer | 18 convs |
| Average rating | 4.00 / 5 |
| Bad ratings (1-2) | 4 |
| Good ratings (4-5) | 14 |
| Avg FIN messages per conv | 14.3 |
| Avg customer messages per conv | 16.8 |
| First cited | 2025-11-27 08:40 UTC |
| Last cited | 2026-05-20 11:28 UTC |

## Body

```html
<div class="intercom-interblocks-callout" style="background-color: #e8e8e880; border-color: #73737633;"><p class="no-margin"><b>Who Is This For?</b></p><p class="no-margin"></p>
<p class="no-margin">StoreHub merchants who need to identify, set up, reset, or troubleshoot the WiFi router used with their POS system.</p></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h1 id="h_b797d3cb4d"><b>Overview</b></h1><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978436/43d8ebc8262ec8357e8f8d934789/asynccode?expires=1779408000&amp;signature=162248c489d7f6e17e1c80fda520ea6d2530cf7b6a9062d3dae5881a05b96e26&amp;req=diIgF8B5lYVcX%2FMW3nq%2BgUeA3jAcqCsx3qv2qEzGfJt%2BYBPxJT1H2b9%2Boi6n%0A8EtzfGHLb3EJ%2FZ%2B02%2BsWZ7M%2F81s%3D%0A" width="602" height="374" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin">This article covers all StoreHub-supported routers: Mikrotik and TP-Link. You will learn how to identify your router model, reset and reconfigure it, and fix weak WiFi signal issues. Your router connects your POS register, receipt printer, and other devices to the network. </p><p class="no-margin"></p>
<p class="no-margin">For connecting your register to the router, see <a href="https://care.storehub.com/en/articles/5727081-how-to-set-up-your-pos-register" target="_blank" class="intercom-content-link">here</a>. For setting a static IP address on your register, see <a href="https://care.storehub.com/en/articles/6364094-how-to-set-up-and-manage-pos-hardware" target="_blank" class="intercom-content-link">here</a>.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5d7852a6fe"><b>Before You Begin</b></h1><p class="no-margin"></p>
<ul><li><p class="no-margin">Your router is connected to a power source and turned on.</p></li></ul><ul><li><p class="no-margin">You have access to a computer or device with a web browser (for TP-Link configuration).</p></li></ul><ul><li><p class="no-margin">You have the WiFi password provided by StoreHub (or contact StoreHub Support if you do not have it).</p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f96044dccc"><b>Step-by-Step Guide</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_177509726f"><b>Identify Your Router</b></h2><p class="no-margin"></p>
<p class="no-margin">StoreHub provides several router models. Use the images below to identify which router you have.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_704544b323"><b>Mikrotik Routers</b></h3><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 219px;"><p class="no-margin"><b>Model</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Image</b></p></td></tr><tr><td style="width: 219px;"><p class="no-margin">Mikrotik hAP AC Lite</p></td><td><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2271996604/9cce4a87dfd8db7ab1f66819f870/asynccode?expires=1779408000&amp;signature=ffe0eb3fd59a04d85593c92c467137eaf1021e624ad096632abfb02ab6a78603&amp;req=diIgF8B3m4dfXfMW3nq%2BgT4lJSXnhzWfO80q2G5NYR8bJJBlfpqTpxsa1YPz%0AgnJI4LE2jdSfs1EPtfIY63UY4Ic%3D%0A" alt="Mikrotik hAP AC Lite router." width="2186" height="1052" style="height: auto;"></div></td></tr><tr><td style="width: 219px;"><p class="no-margin">Mikrotik M-hAP ac3-R</p></td><td><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2271996671/1b3a6c4d532ba6ea25852032cf25/asynccode?expires=1779408000&amp;signature=9789c0d01c293108c3ccd1c98934f9b2bd652bf7e489b6801c6730468af92261&amp;req=diIgF8B3m4dYWPMW3nq%2BgW9V8Xcj%2F0RajWrcoICD0Y5krcKFh0yQpOCB2toL%0AS4RbTTYI0A5KvnjFEynpCvwMXXM%3D%0A" alt="Mikrotik M-hAP ac3-R router." width="1624" height="1216" style="height: auto;"></div></td></tr><tr><td style="width: 219px;"><p class="no-margin">Mikrotik hAP ac2-R</p></td><td><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2271996715/5dec7cadea87e79dd9c18b711b2d/asynccode?expires=1779408000&amp;signature=0b06b2a0fb3db82eb814ae13765d4732c5e19eeac19dd272c91d22cb80e917f6&amp;req=diIgF8B3m4ZeXPMW3nq%2BgXhNWvm8OHXzRYeZCnyULi02BmYrSnjDL14gitTD%0AraHJ3pfrH19JlSIA2TCqBsHbtrM%3D%0A" alt="Mikrotik hAP ac2-R router." width="864" height="1098" style="height: auto;"></div></td></tr><tr><td style="width: 219px;"><p class="no-margin">Mikrotik hAP ax2-R</p></td><td><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2271996761/8c0037ce52a43c7f10d913675c2e/asynccode?expires=1779408000&amp;signature=c52875f95f5361728a7b3ec5240ba24b481d360dcbe9546100a789f3aad75db6&amp;req=diIgF8B3m4ZZWPMW3nq%2BgcANOOPfPH1QBtSSbDM2oQvuIYKbXEbsAibn2BbO%0AerzFrQakdOdFin%2FuyAHQJ8KCkCQ%3D%0A" alt="Mikrotik hAP ax2-R router." width="1080" height="712" style="height: auto;"></div></td></tr></tbody></table></div><div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>For the Mikrotik M-hAP ac3-R, make sure the antenna is tightened to the device before switching on.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_fa0e031248"><b>TP-Link</b></h3><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 210px;"><p class="no-margin"><b>Model</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Image</b></p></td></tr><tr><td style="width: 210px;"><p class="no-margin">ER706W TP-Link Omada</p></td><td><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2271996811/50b205095809fc924ba87d382f13/asynccode?expires=1779408000&amp;signature=0050d5aa3b31b22ce66099c39562e0ffdb8cff4b004aa8649a1c4f2e765fadf9&amp;req=diIgF8B3m4leWPMW3nq%2BgSWCARYBbcaY4%2FFinc%2FZV9JXDXMKHfz6UywIVZpy%0AgHDew2TafUfWM82UHgNdTWcpy9w%3D%0A" alt="ER706W TP-Link Omada Router." width="1246" height="920" style="height: auto;"></div></td></tr><tr><td style="width: 210px;"><p class="no-margin">Archer C6</p></td><td><div class="intercom-container"><img src="https://storehub-293747855b00.intercom-attachments-7.com/i/o/v2axofpf/2271996868/e8c7932b04cc74a48c4a030e104c/asynccode?expires=1779408000&amp;signature=ef16d4fcb1dc1c036d59fd0960628d938abc7433cddb6d60b6e515c74496c70f&amp;req=diIgF8B3m4lZUfMW3nq%2BgeUJSYSSo3wZLe2a6cRXMlhBjFfMQukCRV9xeH%2Fv%0Abe2zzjilWMulzf79tcyIP6UX1w8%3D%0A" alt="TP-Link Archer C6 router." width="928" height="904" style="height: auto;"></div></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_ef30f89478"><b>Set Up or Reset a Mikrotik Router</b></h2><p class="no-margin"></p>
<p class="no-margin">Mikrotik router configuration and resetting must be done by StoreHub Support.</p><p class="no-margin"></p>
<p class="no-margin">1. Contact StoreHub Support via live chat for help with configuring or resetting your Mikrotik router.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<h3 id="h_b50cc4e5b6"><b>WiFi Name and Password (Mikrotik)</b></h3><p class="no-margin"></p>
<ul><li><p class="no-margin">WiFi name (SSID): .StoreHub_CloudPos</p></li></ul><ul><li><p class="no-margin">If you are unsure about the WiFi password, contact StoreHub Support to retrieve it.</p></li></ul><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Do not attempt to reset or reconfigure a Mikrotik router on your own. StoreHub Support will guide you through the process remotely.</i></p></li></ul></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h2 id="h_fa4d7eac9f"><b>Set Up or Reset a TP-Link Router</b></h2><p class="no-margin"></p>
<p class="no-margin">Follow these steps to reset and reconfigure your TP-Link router.</p><p class="no-margin"></p>
<p class="no-margin">1. While the router is powered on, press and hold the reset button with a pen. When the power light on the front blinks, let go of the button.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978423/133d2c2e621288734634db511aac/asynccode?expires=1779408000&amp;signature=06634393acb90209b26350639162757d1ecbc08580d023d614247dfd927ccc07&amp;req=diIgF8B5lYVdWvMW3nq%2BgWxH1uyj1WHY73RJSt01O3XSXbMfJo69O8UBXMsu%0Aba%2FBmXdj3whNNosR2XGqiU5XYwE%3D%0A" alt="TP-Link router showing the reset button being pressed with a pen." width="1980" height="876" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Resetting the router takes approximately 3 minutes.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">2. After 3 minutes, reconnect to the router. The default WiFi name (SSID) and password are printed on the bottom of the router.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978470/ffb3956533b1582e01c7527e2f7f/asynccode?expires=1779408000&amp;signature=e18eaa3a31d00ca7f09e9f3ff9235b929861f7e97c65bf063ee940f97b8e0e3e&amp;req=diIgF8B5lYVYWfMW3nq%2BgVt9s6m9AnMJy0PLaBtEqWOqf05rca7vsRZzFvDF%0Al1QdVPiQn0%2Fvvi1JtNmmcNIIL0g%3D%0A" alt="Bottom of the TP-Link Archer C6 router showing the default SSID and password label." width="1668" height="984" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">3. Open a web browser and go to http://tplinkwifi.net.</p><p class="no-margin"></p>
<p class="no-margin">4. Type the password in both fields and click 'Let's Get Started'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978464/479a964ce9243df9e5f4ac50aa14/asynccode?expires=1779408000&amp;signature=815229fb754d5d352fcdd1790bdddf3510e0b9ae6fc51fa336c0c66030f63c35&amp;req=diIgF8B5lYVZXfMW3nq%2BgRMLzDe6yfNVMxCkUcYSJJW5jHDCyO3Ma7aN4RTL%0AQXxqm%2FqNu2ludE1e%2B8QHqKo%2BbRA%3D%0A" alt="TP-Link setup page with password fields and the Let's Get Started button." width="2328" height="748" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>If you are unsure about the password, contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a>.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">5. Click 'Advanced'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978427/e98cd6a243566013a305e6d092ee/asynccode?expires=1779408000&amp;signature=e120262f91e555bff8236f62397643a6746fabb5d3b82c9eff25fc71513ae601&amp;req=diIgF8B5lYVdXvMW3nq%2BgVa1MgBMdU7eExB6NkKMt0lU27VZld4MFGhyQMvO%0AjCqRKVycUXDmE9jOsTghG9naAls%3D%0A" alt="TP-Link configuration page with the Advanced option." width="2154" height="618" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">6. On the bottom left of the page, click 'System Tools'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978454/802ef72504e191936ab44a89ffcb/asynccode?expires=1779408000&amp;signature=75b888bb6c1b7d2f3f5dca7f4938a8d5bfd496360b0cdcaa94a5592bb7a0dbea&amp;req=diIgF8B5lYVaXfMW3nq%2BgaXlhILm6m0T927L%2FI8OJl3hHQmZ%2F6n7GiRW4x9f%0AshGQ0QM%2Bfhj72Tz%2FkBrE45hg7QI%3D%0A" alt="TP-Link Advanced page showing System Tools in the left menu." width="1572" height="1468" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">7. In the drop-down menu, click 'Backup and Restore'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978457/6ea74437ab7f242c9b68ae3cc520/asynccode?expires=1779408000&amp;signature=7bb35f2e29f20443ba8674e41239d19c559685f3bc595eb5f7078a9ab31ae1b3&amp;req=diIgF8B5lYVaXvMW3nq%2BgXLhfvQUei8AKV9LxJLRPp9eRN4NYGw8xfU9NZl2%0AGakMGR%2B%2FCofbNNtp3gh5Ruv6w4M%3D%0A" alt="System Tools menu showing Backup and Restore option." width="1612" height="1462" style="height: auto;"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin">8. Click 'Browse', select the recovery file, then click 'Restore'.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://downloads.intercomcdn.com/i/o/v2axofpf/2271978449/9b1ae75f51716a602e6ffbb6cb9f/asynccode?expires=1779408000&amp;signature=038c6d7f948a544b5f49584d55bc3b850a210f80f3a6c1f095c06206c9173c45&amp;req=diIgF8B5lYVbUPMW3nq%2BgdmOoUSJz7ZCQEzTAx4A15oVtezxZOvgeHNC0rmy%0A6gqPSat0nLmFiT7C3rZsGXqf%2F64%3D%0A" alt="TP-Link Backup and Restore page with Browse button to select the recovery file and Restore button." width="1556" height="910" style="height: auto;"></div><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Contact StoreHub Support if you do not have the recovery file.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">9. The router will automatically update with the new configuration. The new WiFi name will be 'Storehub'.</p><p class="no-margin"></p>
<div class="intercom-interblocks-callout" style="background-color: #fed9db80; border-color: #fd3a5733;"><p class="no-margin"><b><i>Note:</i></b></p><ul><li><p class="no-margin"><i>Make sure the router is turned on in order to find the 5G StoreHub network.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin">10. If you are unsure about the WiFi password, contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a>.</p><p class="no-margin"></p>
<p class="no-margin">11. Connect your POS register to the newly configured WiFi. See this <a href="https://care.storehub.com/en/articles/5727081-how-to-set-up-your-pos-register" target="_blank" class="intercom-content-link">article</a> for connection steps.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_66e7bf845b"><b>Troubleshooting</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<h2 id="h_40a332bed3"><b>Weak WiFi Signal</b></h2><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 221px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 221px;"><p class="no-margin">WiFi signal is weak at the register</p></td><td><p class="no-margin">Move the router closer to your POS register if possible.</p></td></tr><tr><td style="width: 221px;"><p class="no-margin">Interference from other devices</p></td><td><p class="no-margin">Make sure the router is not near devices with electromagnetic fields, such as TVs or microwaves.</p></td></tr><tr><td style="width: 221px;"><p class="no-margin">Metal objects blocking signal</p></td><td><p class="no-margin">Remove or move any metal or magnetic materials close to the router.</p></td></tr><tr><td style="width: 221px;"><p class="no-margin">Large store with poor coverage</p></td><td><p class="no-margin">Consider installing a mesh WiFi device to extend the signal range.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<h2 id="h_ed98c5eb59"><b>Connection Issues</b></h2><div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td style="background-color: #e3e7fa80; width: 222px;"><p class="no-margin"><b>Issue</b></p></td><td style="background-color: #e3e7fa80;"><p class="no-margin"><b>Solution</b></p></td></tr><tr><td style="width: 222px;"><p class="no-margin">Register cannot connect to WiFi after router reset</p></td><td><p class="no-margin">Make sure you are connecting to the correct WiFi name (.StoreHub_5G or Storehub). Double-check the password.</p></td></tr><tr><td style="width: 222px;"><p class="no-margin">Printer not found after router reset</p></td><td><p class="no-margin">Reconnect the printer LAN cable to the router. Restart the printer and register. See this <a href="https://care.storehub.com/en/articles/5727081-how-to-set-up-your-pos-register" target="_blank" class="intercom-content-link">article</a> for steps.</p></td></tr><tr><td style="width: 222px;"><p class="no-margin">Router page not loading in browser</p></td><td><p class="no-margin">Make sure you are connected to the router's WiFi. Try a different browser. For TP-Link, use http://tplinkwifi.net.</p></td></tr><tr><td style="width: 222px;"><p class="no-margin">Internet connected but POS not syncing</p></td><td><p class="no-margin">Check that the WAN cable from your internet service provider is connected to the WAN port on the router. Restart the router and wait for it to fully boot before testing.</p></td></tr></tbody></table></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_897537a624"><b>FAQs</b></h1><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>1. How do I find my WiFi password?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Contact StoreHub Support via live chat. They can retrieve the password for your router.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>2. Can I reset my Mikrotik router myself?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>No. Mikrotik router configuration and resetting must be done by StoreHub Support. Contact them via live chat for assistance.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>3. Do I need to reconnect my printers after resetting the router?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Yes. After a router reset, your printers may lose their network connection. Reconnect the printer LAN cable and restart the printer. You may also need to search for the printer again in the StoreHub POS app.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>4. What is the default WiFi name after resetting?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><ul><li><p class="no-margin"><i>For TP-Link: Storehub.</i></p></li></ul><ul><li><p class="no-margin"><i>For Mikrotik: .StoreHub_CloudPos.</i></p></li></ul></div><p class="no-margin"></p>
<p class="no-margin"><b>5. Where do I get the configuration or recovery file for my router?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a>. They will provide the correct file for your router model.</i></p></div><p class="no-margin"></p>
<p class="no-margin"><b>6. How do I set a static IP address on my register?</b></p><div class="intercom-interblocks-callout" style="background-color: #feedaf80; border-color: #fbc91633;"><p class="no-margin"><i>See this <a href="https://care.storehub.com/en/articles/6364094-how-to-set-up-and-manage-pos-hardware" target="_blank" class="intercom-content-link">article</a> for static IP setup instructions for iPad and iMin devices.</i></p></div><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><i>Need Help?</i></p><p class="no-margin"><i>Contact StoreHub Support via <a href="https://care.storehub.com/en/articles/5727105-contact-us-via-live-chat" target="_blank" class="intercom-content-link">live chat</a> in your StoreHub app or email support@storehub.com.</i></p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<p class="no-margin"><b>Was This Article Helpful?</b></p><p class="no-margin"><i>Let us know below or contact support for further assistance.</i></p><p class="no-margin"></p>
```
