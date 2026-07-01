# Epson TM-T88V/TM-T82 Connectivity

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727000` |
| Public URL | https://care.storehub.com/sv/articles/5727000-epson-tm-t88v-tm-t82-connectivity |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-07-30 06:44 UTC |
| Last updated in Intercom | 2026-03-13 03:58 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Description

Learn how to resolve connectivity issues on your Epson printer for your iPad POS

## Body

```html
<h1 id="h_ffc0535454"><b>Introduction</b></h1><p class="no-margin"></p>
<p class="no-margin">If your Epson printer isn't connecting and the printer cannot be found by your tablet, AND you've read our <a href="https://care.storehub.com/en/articles/5727023-printer-router-issues" target="_blank" class="intercom-content-link">troubleshooting guide</a>, you may need to change the IP address of the printer. <br><br>Read on and follow the steps below to find out how.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_f0a0b13a8c"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_e23b791aac" target="_blank" class="intercom-content-link">Change your Epson printer's IP Address</a></p></li><li><p class="no-margin"><a href="#h_ef3a4933e8" target="_blank" class="intercom-content-link">Configure the Printer</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_83c3948796"><b>Change your Epson printer's IP Address</b></h1><p class="no-margin"></p>
<p class="no-margin"><i>Before you begin, ensure your app version is the latest to date (or <b>at least</b> 2.12.1 and above), ensure your paper roll is inside the printer and ensure the LAN cable is connected to the back of the printer. <br><br>Remove any cable inside the WAN port (the WAN port is the blue coloured port on the back of the StoreHub ASUS router). <br><br>You can put the cable back into the WAN port later once the final steps are completed and you can search for the printer.<br></i></p><p class="no-margin"><b>Step 1</b>.<br>Disconnect the StoreHub ASUS router from your existing Internet router.<br><br><b>Step 2</b>.<br>Turn the printer OFF.<br><br><b>Step 3</b>.<br>Use a paper clip or the tip of a pen to press and hold the <b>Network</b> <b>Reset</b> button on the back of the printer.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417872099/b958a7b97e142d01121b2bb3/Epson_TM_-_T82_Correction_-_Google_Docs_-_Vivaldi.png?expires=1779408000&amp;signature=86a024e33bdf56487bfdbb776852ccc9d5b3e9d226efbe2f381937376cb8ed23&amp;req=cCEgHs58nYhWFb4V1XW4gTU8Bo8YgeEjS%2FXqod3kJ%2Bp0dgMpllL7jsHS32Ht%0AIX3H%2Bze7kj6hvgGCpRsDGKi5bQ%3D%3D%0A" alt="Epson_TM_-_T82_Correction_-_Google_Docs_-_Vivaldi.png"></div><p class="no-margin"><br><b>Step 4</b>.<br>While holding the <b>Network</b> <b>Reset</b> button, turn the printer ON. Continue to hold the <b>Reset</b> button.<br><br><b>Step 5</b>. <br>After 5 seconds, a network detail sheet will be printed out. Release the <b>Network</b> <b>Reset</b> button.<br>​</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417872115/50118b70f592b835c2953ae7/Epson_TM_-_T82_Correction_-_Google_Docs_-_Vivaldi.png?expires=1779408000&amp;signature=6cd35d5c3c7cc5ee81942236b8b2faeee8f54cd9b63e4f07127a413f8e48b621&amp;req=cCEgHs58nIBaFb4V1XW4gcHztaIEGRa%2BB6%2BZS8dgY%2BgJPEgITfQK0%2BHsFsJY%0AcfHkQSm3ILcn7BfPFHgSL7bDKQ%3D%3D%0A" alt="Epson_TM_-_T82_Correction_-_Google_Docs_-_Vivaldi.png"></div><p class="no-margin"><br><b>Step 6</b>.<br>The factory reset <b>IP Address</b> of the printer will be 192.168.192.168. <br><br>If it shows any other value in the IP address (meaning you do <b>not</b> see 192.168.192.168) and in the DHCP field it says Enable or Auto, it means your printer is already configured. If you still see 192.168.192.168, proceed to Step 7.<br><br><b>Change the iPad IP Address to Communicate with the Router.</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Step 7</b>.<br>On the <b>iPad</b>, navigate to <b>Settings</b> &gt; <b>WiFi</b> and <b>forget</b> all networks.<br><br><b>Step 8</b>.<br>Connect to the <b>StoreHub.com CloudPOS</b> WiFi network (the password is <b>ilovestorehub</b>). <br><br>Cancel the popup message, connect to the StoreHub.com CloudPOS WiFi network again, then cancel the second popup message and select <b>Use Without Internet</b>.<br><br><b>Step 9.</b> <br>Tap on the circular blue ( i ) button and <b>write down</b> the iPad's <b>IP Address </b>because you'll need it later.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 10.</b><br><b>iOS 10</b>: Tap on <b>Static</b> under <b>IP Address</b>.<br><b>iOS 11</b>: Tap on <b>Configure IP</b> and select <b>Manual</b> under <b>IPV4 Address</b>. Tap on <b>Save</b> after completing the below.<br><br>Change the iPad's <b>IP Address</b>, <b>Subnet Mask</b> and <b>Router</b> to match the below:<br><br><b>IP Address</b>: 192.168.192.188<br><b>Subnet Mask</b>: 255.255.255.0<br><b>Router</b>: the iPad's IP Address that you wrote down earlier</p><p class="no-margin"></p>
<p class="no-margin"></p>
<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td><div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417872128/70d60fce15d29ce26118c04c/IMG_022E6D5DE545-1.jpeg?expires=1779408000&amp;signature=d36a7961d38b37c419041015cce3944da60e9fcaf4c74ff317a9e9894e6b9676&amp;req=cCEgHs58nINXFb4V1XW4gYo3NIgpTlfDWVBs3jxqi1GYOrzJiv%2BvMktNLWES%0A56RHPHXq5XGQKqHXDqwom154Xw%3D%3D%0A" alt="IMG_022E6D5DE545-1.jpeg"></div></td></tr></tbody></table></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_5f17e4aca4" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><hr><h1 id="h_19c1f5cfb4"><br><b>Configure the Printer</b><br></h1><p class="no-margin"><b>Step 11</b>.<br>Open a page on your iPad's Safari browser, search for <b>192.168.192.168</b> in the URL search bar. A configuration page will appear.<br><br><b>Step 12</b>.<br>On the configuration page, navigate to <b>Configuration</b> &gt; <b>TCP/IP. </b>Change the settings of the below fields to match with their details as follows:<br><br><b>Get IP Address</b>: Auto<br><b>IP Address</b>: 192.168.192.188<br><b>Subnet Mask</b>: 255.255.255.0<br><b>Default Gateway</b>: the iPad's IP Address that you wrote down earlier.<br><br><br><b>Step 13</b>.<br>Tap on the <b>Submit</b> button.<br><br><b>Step 14</b>.<br>Repeatedly tap on the <b>Reset</b> button until the printer makes a 'click' sound.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 15</b>.<br>On the <b>iPad</b>, navigate to <b>Settings</b> &gt; <b>WiFi</b>, tap on the circular blue ( i ) button.<br><br><b>iOS 10</b>: Tap on <b>DHCP</b> under <b>IP Address</b>.<br><b>iOS 11</b>: Tap on <b>Configure IP</b> and select Automatic under <b>IPV4 Address</b>. Tap on the <b>Save</b> button.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><b>Step 16</b>:<br>Finally, on your Register, search for the Printer and toggle Receipt Printing ON.</p><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_5f17e4aca4" target="_blank" class="intercom-content-link">(Back to top)</a></i></p>
```
