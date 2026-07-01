# Ecommerce: Custom Domain Configuration

## Article metadata

| Field | Value |
|---|---|
| Article ID | `5727048` |
| Public URL | https://care.storehub.com/sv/articles/5727048-ecommerce-custom-domain-configuration |
| State | **published** |
| Locale | en |
| Created in Intercom | 2022-09-28 05:28 UTC |
| Last updated in Intercom | 2026-03-13 03:59 UTC |
| Cached at | 2026-05-21 11:47 UTC |

## FIN performance (last 6 months)

_FIN has not cited this article in the last 6 months._

## Description

How to set up or add a custom domain, and connect a subdomain to your online store.

## Body

```html
<p class="no-margin"></p>
<h1 id="h_47336f2596"><b>Introduction</b></h1><p class="no-margin"></p>
<p class="no-margin">If you prefer to use your own domain rather than using the default '<b>storehub.me</b>' domain, do refer to our guides below on setting up your own custom domain.</p><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_6b807edb5d"><b>Quick Links</b></h1><ul><li><p class="no-margin"><a href="#h_24a506ff29" target="_blank" class="intercom-content-link">Set up a Custom Domain with StoreHub</a></p></li><li><p class="no-margin"><a href="#h_f1ce9f636c" target="_blank" class="intercom-content-link">Connect a Subdomain</a></p></li><li><p class="no-margin"><a href="#h_500618554b" target="_blank" class="intercom-content-link">Add the Domain to your StoreHub Online Store</a></p></li></ul><p class="no-margin"></p>
<hr><p class="no-margin"></p>
<h1 id="h_5a762c5197"><b>Set up a Custom Domain with StoreHub</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>Note</b>: These are <i>general</i> guidelines for the most common third-party domain providers. Each custom domain provider would have more specific steps. If you're unable to find instructions for your provider, then you can follow this general guide to connect your current domain to StoreHub.</p><p class="no-margin"></p>
<p class="no-margin">Here are the steps to get started:</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 1</b>.</p><p class="no-margin">Go to your account which you bought from your domain provider and log in.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 2</b>.</p><p class="no-margin">Find the section on <b>DNS</b> in the Settings, or the main Domain Management settings (or equivalent).</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 3</b>.</p><p class="no-margin">Look for the CNAME in your DNS settings and change your www CNAME record to point to <b>xxx.storehub.me</b> (where xxx is your StoreHub store name). Normally, you would provide the prefix only without the dot, but some domain providers require the whole subdomain. Use the existing entries as a guide, or follow your provider's instructions. CNAME records must always point to a domain name, never to an IP address.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417837217/8bc45a68651bf2d1e270c51c/mceclip1.png?expires=1779408000&amp;signature=40e6e7705f7d734fa098ae9476c6aa3e9d7812045646f2870f11891860d746b6&amp;req=cCEgHsp5n4BYFb4V1XW4gaz5FTvPLzXvdGblmI3pq3H0bZl6ALjIdR%2BMW0Li%0AupwVca3OxjBO9KkBuNgZFxYDiQ%3D%3D%0A" alt="mceclip1.png"></div><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_9e43f40d4c" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><hr><p class="no-margin"></p>
<h1 id="h_235a54916f"><b>Connect a Subdomain</b></h1><p class="no-margin"></p>
<p class="no-margin">A subdomain is a subset for your root domain to be used as a prefix. For example, in the URL shop.johnlouis.com, the subdomain is '<b>shop</b>'. The most popular subdomain is '<b>www</b>'.</p><p class="no-margin"></p>
<p class="no-margin">You can use subdomains to organise your website and make it easier for visitors to find the information they're looking for.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 1</b>.</p><p class="no-margin">Log in to the account you have with your domain provider.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 2</b>.</p><p class="no-margin">Find your DNS settings. Look for your domain management area, DNS configuration, or similar.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 3</b>.</p><p class="no-margin">Find the CNAME record in your DNS settings.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 4</b>.</p><p class="no-margin">Change your subdomain CNAME record to point to <i>xxx.storehub.me</i><br><br>For example, if you want your subdomain <i>shop.johnlouis.com</i> to point to your StoreHub Online Store, then change your CNAME record to point to your StoreHub Online Store site (<i>xxx.storehub.me)</i>.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 5</b>.</p><p class="no-margin">Save the CNAME Record (usually by clicking Save or Add record or similar).</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 6</b>.</p><p class="no-margin">From your <b>BackOffice</b>, click <b>Online Store</b>, <b>Store Setup</b> then click <b>Domain</b>.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 7</b>.</p><p class="no-margin">Connect your existing domain.</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 8</b>.</p><p class="no-margin">Enter your subdomain in the text field (for example, shop.johnlouis.com).</p><p class="no-margin"></p>
<p class="no-margin"><b>Step 9</b>.</p><p class="no-margin">Click Next.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417837222/4e38b089d59268286e2ab1e7/mceclip2.png?expires=1779408000&amp;signature=fc3e01b4bb94f8a83ecb9f8c0eeadb0876e7475f75114af1308bf0d78878cccb&amp;req=cCEgHsp5n4NdFb4V1XW4gY5FMT41R4vJVoXa7TIXI7MHUygMvIjTAoAkrZMq%0AUjhlLsAh9aMlZ2%2Ft3hcFOV1IvA%3D%3D%0A" alt="mceclip2.png"></div><p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_9e43f40d4c" target="_blank" class="intercom-content-link">(Back to top)</a></i></p><hr><p class="no-margin"></p>
<h1 id="h_01a838a174"><b>Add the Domain to your StoreHub Online Store</b></h1><p class="no-margin"></p>
<p class="no-margin"><b>Step 1</b>:</p><p class="no-margin">In your <b>BackOffice</b>, head to <b>Online Store</b> &gt; <b>Store Setup</b> &gt; <b>Domains.</b></p><p class="no-margin"></p>
<p class="no-margin"><b>Step 2</b>:</p><p class="no-margin">At the <b>Add Custom Domain</b> section, enter your domain, then click <b>Verify &amp; Connect</b>.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417837233/4692f6c1cb53a7c3ddd4c715/USE_THIS.png?expires=1779408000&amp;signature=ae1638d64131f02d65dfc96c5b3f75999637a1534cce39f9eba4b9a02ccf114a&amp;req=cCEgHsp5n4JcFb4V1XW4gUB6CRiVGUEj0772lWzyyokn64L97CzXnH7kFu3v%0ARrTlkxmY424SFFGs0Oi8t%2F5tlA%3D%3D%0A" alt="USE_THIS.png"></div><p class="no-margin"><b>Step 3</b>:</p><p class="no-margin">When you do that, you'll see the status. Refresh the page. It should say '<b>Connected</b>' in the status if the connection was successful.</p><p class="no-margin"></p>
<div class="intercom-container"><img src="https://storehub-6d579e8d80eb.intercom-attachments-1.com/i/o/417837243/beb659612bb2b4fafaf35dcf/Screen_Shot_2018-08-01_at_16_45_08.jpg?expires=1779408000&amp;signature=7f58926b355a920906bfdbd5a7583ba4520f095bc30eaf1136fe0a18393d2fd5&amp;req=cCEgHsp5n4VcFb4V1XW4gTK2VcfdbA9cExyWOq4qVaDz6iSe%2FnVDDDvt%2F7l2%0A7Ex41qNy%2BXDuMXuGZtZM7%2BSD9w%3D%3D%0A" alt="Screen_Shot_2018-08-01_at_16_45_08.jpg"></div><p class="no-margin"></p>
<p class="no-margin"></p>
<p class="no-margin"><i><a href="#h_9e43f40d4c" target="_blank" class="intercom-content-link">(Back to top)</a></i></p>
```
