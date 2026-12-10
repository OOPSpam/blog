---
layout: post
title: 7 Ways to Stop Fake Orders and Card Testing in WooCommerce
date: 2022-07-20
last_modified_at: 2026-12-04T17:30:00.000+04:00
author: onar
hub: ecommerce-fraud
image: /assets/posts/woo-header.png
description: "Stop fake orders, card testing, spam sign-ups and fake reviews in
  WooCommerce with 7 methods, from free built-in settings to a spam filter."
tags:
  - WordPress
  - WooCommerce
  - card_testing
video:
  id: aUte00oZQTg
  title: How to Stop Fake Orders and Card Testing in WooCommerce
  description: "Stop card testing in WooCommerce with checkout rate limiting, guest checkout, selling locations, verified-owner reviews, Cloudflare Turnstile and oopspam."
  upload_date: 2026-12-10T12:00:00+04:00
---
<center>
<img loading="lazy"  width="772" alt="WooCommerce website screenshot" src="/blog/assets/posts/woo/woo.png">
</center>
<br/>

To stop fake orders and card testing in WooCommerce, start with the free settings WooCommerce already has: turn on checkout rate limiting, turn off guest checkout, sell only to the countries you serve and let only buyers leave reviews. Then add a CAPTCHA that protects the Checkout block, and a spam filter like oopspam (that's us 👋) for the bots and fraudsters that get past those.

This guide covers 7 ways to protect your store, starting with the free ones.

Prefer to watch? This video walks through six of them, from the free WooCommerce settings to Cloudflare Turnstile and oopspam. Payment gateway fraud tools are covered below.

<div style="position:relative;width:100%;aspect-ratio:16/9;margin:1.5rem 0;">
  <iframe src="https://www.youtube-nocookie.com/embed/aUte00oZQTg" title="How to Stop Fake Orders and Card Testing in WooCommerce" loading="lazy" style="position:absolute;inset:0;width:100%;height:100%;border:0;" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

{% include toc.md %}

## **Why WooCommerce Stores Get Fake Orders**

![WooCommerce Fake Orders](/blog/assets/posts/multiple-failed-orders.png "WooCommerce Fake Orders")

Most fake orders come from card testing. Fraudsters buy lists of stolen card numbers and need to know which ones still work, so they run small payments through a store's checkout and watch which get approved. Every attempt creates a failed order, and your payment processor may charge a fee for each one. A high decline rate can also get your merchant account flagged or closed. We've written about [the largest card testing attack we've seen](https://www.oopspam.com/blog/the-larget-card-testing-attack), with 450,000 attempts on one store in a week.

Many of these bots never open your checkout page. They send orders straight to the WooCommerce Store API, the endpoint the block-based checkout uses, so anything that only runs on the page, like an older CAPTCHA plugin, doesn't see them. We explain how this works in [Card testing attacks: a new threat vector through WooCommerce block-based checkout](https://www.oopspam.com/blog/card-testing-attacks-a-new-threat-vector-through-woocommerce-block-based-checkout).

Other bots create fake customer accounts or post spam product reviews. Fake accounts fill your customer list and email marketing with junk, and spam reviews hurt the trust your product pages rely on.

Signs that your store is being targeted:

* Many failed or pending orders in a short time, often for the same small amount
* Orders with an unknown origin in WooCommerce's order attribution
* Many new customer accounts with random names or disposable email addresses
* Reviews from people who never bought the product

## **1. Turn On Checkout Rate Limiting**

WooCommerce has built-in rate limiting for the block-based checkout, but it's off by default. Go to *WooCommerce > Settings > Advanced > Features* and check **Rate limit Checkout**.

![WooCommerce Rate limit Checkout setting](/blog/assets/posts/woo/woo-rate-limit-checkout.png "WooCommerce Rate limit Checkout setting")

According to [WooCommerce's developer documentation](https://developer.woocommerce.com/docs/apis/store-api/rate-limiting/), this allows a maximum of 3 place-order requests per 60 seconds. A real customer rarely needs more than one or two tries, but a card testing bot needs hundreds, so this slows attacks down a lot. It won't stop a bot that spreads its requests over many IP addresses, which is why you'll want the other methods too.

A few things to know:

* It only covers the Checkout block. If your store uses the classic shortcode checkout, you'll need a plugin or a rate limiting rule at your host or CDN.
* If your site is behind Cloudflare or another proxy, make sure WooCommerce reads the visitor's real IP address. Otherwise every visitor looks like the same IP and real customers can get blocked.

## **2. Turn Off Guest Checkout and Open Registration**

Bots prefer stores where they can place an order without an account. Requiring an account adds a step for them and gives you an email address to block when an attack starts.

Go to *WooCommerce > Settings > Accounts & Privacy* and uncheck **Enable guest checkout**. Check **Enable log-in during checkout** so returning customers can sign in, and under **Allow customers to create an account**, check **During checkout** so new customers can register as they order.

![WooCommerce guest checkout settings](/blog/assets/posts/woo/woo-guest-checkout-settings.png "WooCommerce guest checkout settings")

This adds friction for real customers too, so weigh it against your conversion rate. Many stores turn guest checkout off during an attack and back on once it's under control.

WordPress has its own registration form, separate from WooCommerce's. If you don't use it, go to *Settings > General* and uncheck **Anyone can register**. This doesn't affect WooCommerce account registration.

![WordPress Anyone can register setting](/blog/assets/posts/woo/wordpress-settings-anyone-can-register.png "WordPress Anyone can register setting")

Bots can still create an account during checkout, since all it takes is an email address, so this works best together with the methods below.

## **3. Sell and Ship Only to the Countries You Serve**

If you only sell in a few countries, this is one of the easiest ways to cut fake orders. Go to *WooCommerce > Settings > General* and use **Selling location(s)** and **Shipping location(s)**.

![WooCommerce Selling Location setting](/blog/assets/posts/woo/WooCommerce-Selling-Location.png "WooCommerce Selling Location setting")

In the example above, the store sells and ships only to the US and Canada. If you sell worldwide, choose **Sell to all countries, except for…** and add the countries your fake orders come from.

These settings only check the billing and shipping country the customer enters, which a bot can fill in with anything. To block by the visitor's actual IP location, see [how to block countries in WooCommerce orders and registrations](https://www.oopspam.com/blog/how-to-block-countries-in-woocommerce-order-registration).

## **4. Let Only Verified Owners Leave Reviews**

Spam reviews are easy to stop with a built-in setting. Go to *WooCommerce > Settings > Products > Reviews* and check **Reviews can only be left by "verified owners"**. Only logged-in customers who bought the product can then leave a review.

![WooCommerce verified owner reviews setting](/blog/assets/posts/woo/woo-verified-owner-reviews.png "WooCommerce verified owner reviews setting")

This setting is off by default. If you want reviews from people who haven't bought from you, leave it off and filter review spam with a spam filter instead.

## **5. Use Your Payment Gateway's Fraud Tools**

Your payment gateway sees every card attempt, so it can stop fraud that your store can't. Most gateways have fraud tools you only need to turn on:

* Stripe Radar scores each payment and blocks the riskiest ones. You can add your own rules, for example to block payments where the card's country doesn't match the IP address.
* WooPayments includes fraud protection rules you can adjust in its settings.
* 3D Secure asks the cardholder to confirm the payment with their bank, which stolen card numbers usually can't pass.
* AVS and CVC checks decline payments where the address or security code doesn't match.

Gateway tools act after the order is created, though. You'll still get the failed orders and may pay a fee for each declined attempt, so it's better to block bots before they reach the payment step.

## **6. Add a CAPTCHA or Honeypot That Supports the Checkout Block**

WooCommerce doesn't include a CAPTCHA or honeypot field, so you'll need a plugin. The free options are:

* [hCaptcha for WordPress](https://wordpress.org/plugins/hcaptcha-for-forms-and-more/), which supports WooCommerce checkout, login, registration and reviews
* A Cloudflare Turnstile plugin with WooCommerce support
* A paid reCAPTCHA extension from the WooCommerce Marketplace

![WooCommerce reCAPTCHA](/blog/assets/posts/woo/WooCommerce-reCaptcha.png "WooCommerce reCAPTCHA")

Before you pick one, check that it protects the Checkout block and the Store API, not just the checkout page. WooCommerce has warned that older CAPTCHA plugins only protected the page, so bots sending orders directly to the Store API skip them.

CAPTCHAs stop simple bots, but advanced bots and paid CAPTCHA-solving services can [bypass them](https://www.oopspam.com/blog/bypassing-captcha). They also add a step for real customers and [can slow down your site](https://www.oopspam.com/blog/recaptcha-performance-analyses). Read more about the trade-offs in [What No One Tells You About Cloudflare Turnstile](https://www.oopspam.com/blog/cloudflare-turnstile).

![hCaptcha example](/blog/assets/posts/bypassing-captcha/hCaptcha.png "hCaptcha example")

A honeypot is a hidden field that people can't see but bots fill in. It's invisible to customers, but many bots now skip hidden fields. Learn more about [how honeypots work and when they fail](https://www.oopspam.com/blog/honeypot-spam-protection-for-wordpress-how-it-works-when-it-fails-and-better-alternatives).

## **7. Use oopspam to Block Fake Orders and Card Testing**

If you still get fake orders after the steps above, the [oopspam WordPress plugin](https://wordpress.org/plugins/oopspam-anti-spam/) checks every order, registration and login before it reaches your store. It works without a CAPTCHA, so customers don't notice it. It protects both the classic and block-based checkout, including orders sent straight to the Store API and the REST API.

Besides scoring each submission's content, email and IP address, the plugin has WooCommerce-specific checks you can turn on:

* **Block orders from unknown origin**: blocks orders with no [order attribution](https://www.oopspam.com/blog/how-to-stop-failed-orders-with-unknown-origin-in-woocommerce), a common sign of bots. You can apply it to specific payment methods only.
* **Max failed payment attempts per IP**: stops card testing from one IP address after a set number of failed payments.
* **Block repeated same-amount orders**: catches bots testing cards with the same amount over and over.
* **Block orders with specific total amounts**: blocks the [exact amounts](https://www.oopspam.com/blog/how-to-block-specific-order-amounts-in-woocommerce) attackers use.
* **Block orders with specific billing addresses**: blocks [addresses from past attacks](https://www.oopspam.com/blog/how-to-block-orders-by-billing-address-in-woocommerce).
* **Minimum session page views** and **Require valid device type**: block bots that go straight to checkout or don't identify their device. Like the unknown origin check, both need WooCommerce's Order Attribution feature turned on.
* **Enable honeypot protection**: adds a hidden field to registration, login and checkout.
* **Disable WooCommerce checkout via REST API**: blocks orders that bots send through the REST API instead of your checkout.

Returning customers with completed orders skip the amount, billing address and same-amount checks, so your regular buyers aren't blocked.

![Block Unknown Origin orders in WooCommerce](/blog/assets/posts/block-unknown-order-woo.png "Block Unknown Origin orders in WooCommerce")

You can also allow orders only from certain countries, block countries by IP address, and block [VPNs and data center IPs](https://www.oopspam.com/blog/how-to-block-vpn-and-data-center-ip-traffic-in-your-woocommerce-shop).

To set it up:

1. Install and activate the oopspam Anti-Spam plugin from *Plugins > Add New Plugin*.
2. [Create an oopspam account](https://app.oopspam.com/Identity/Account/Register) and copy your API key from the dashboard. Go to *oopspam Anti-Spam > Settings*, paste the key into **My API Key** and select **oopspam Dashboard** as the key source.
3. Scroll to the WooCommerce section, check **Activate Spam Protection** and turn on the checks you need.
4. Enter the **WooCommerce Spam Order & Registration Message** shown when an order or registration is blocked, then save.

![oopspam WooCommerce settings](/blog/assets/posts/woo/oopspam-woo-settings-2026.png "oopspam WooCommerce settings")

Blocked orders and registrations show the message you set:

<center>
<img loading="lazy"  width="" alt="oopspam detected spam on WooCommerce checkout form" src="/blog/assets/posts/woo/OOPSpam-WooCommerce-Spam-Checkout.png">
</center>
<br/>

Every blocked submission is logged under *oopspam Anti-Spam > Spam Entries*, so you can review it and report mistakes. From an order's edit screen, you can also use **Block as Spam (oopspam)** to block that customer's email and IP address. See all settings in the [WooCommerce help guide](https://help.oopspam.com/wordpress/woocommerce/).

## **FAQ**

### Why am I getting fake orders in WooCommerce?

Most fake orders come from card testing: bots checking whether stolen card numbers work by running small payments through your checkout. Others are bots creating fake accounts, testing your checkout for vulnerabilities, or targeting a competitor's store.

### How do I know if my store is under a card testing attack?

Look for many failed or pending orders in a short time, often for the same small amount, from guest customers with random names. Your payment gateway dashboard will usually show a spike in declined payments too.

### Does WooCommerce have built-in spam protection?

Partly. WooCommerce has checkout rate limiting for the Checkout block, guest checkout and country settings, and a verified-owner option for reviews. It doesn't include a CAPTCHA, honeypot or spam filter, so you'll need a plugin for those.

### Will a CAPTCHA stop card testing?

It helps against simple bots, but only if it protects the Checkout block and Store API. Bots that send orders directly to the API skip CAPTCHAs that only run on the checkout page, and paid solving services can get past most CAPTCHAs.

### Should I disable guest checkout?

If you're under attack, yes, at least until it stops. Requiring an account slows bots down and gives you an email address to block. If guest checkout matters for your conversion rate, keep it on and rely on rate limiting and a spam filter instead.

## **Final Thoughts**

Start with the free WooCommerce settings: rate limiting, account and country settings, and verified-owner reviews. Turn on your payment gateway's fraud tools, and add a CAPTCHA that protects the Checkout block if you're fine with the extra step. If fake orders still get through, a spam filter like oopspam blocks them before they reach your payment processor.

## Related guides

- [How to Stop Failed Orders with Unknown Origin in WooCommerce](https://www.oopspam.com/blog/how-to-stop-failed-orders-with-unknown-origin-in-woocommerce)
- [How to Block Orders by Billing Address in WooCommerce](https://www.oopspam.com/blog/how-to-block-orders-by-billing-address-in-woocommerce)
- [How to Block Countries in WooCommerce Orders and Registrations](https://www.oopspam.com/blog/how-to-block-countries-in-woocommerce-order-registration)
- [WooCommerce vs SureCart: Which Plugin Should You Use?](https://www.oopspam.com/blog/woocommerce-vs-surecart-which-plugin-should-you-use)
