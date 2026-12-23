---
layout: post
title: How to Block VPN and Data Center IP Submissions in Bit Form Forms
date: 2026-12-23T10:30:00.000+04:00
author: daniella
hub: vpn-country-rate-limits
image: /blog/assets/posts/meta_bitform_vpn_dc.png
description: Block VPN and data center IP submissions on Bit Form forms with
  Oopspam's IP Filtering or Cloudflare rules.
tags:
  - Bit Form
  - Cloudflare
---
Bit Form has no setting to block VPN or data center IP addresses. The fastest fix is the Oopspam Anti-Spam plugin (that's us 👋). Install it, turn on Bit Form protection, then enable **Block Cloud Providers** and, if needed, **Block VPNs** in the **IP Filtering** tab. For a manual, network-level option, create Cloudflare custom rules that block hosting provider ASNs and Tor traffic.

## **Why VPN and Data Center IPs Are a Problem for Bit Form Forms**

Bit Form powers contact forms, multi-step forms, payment forms and registration forms. Bots that hit them fill your inbox and Bit Form's Entries, and on registration forms they create fake accounts.

Most automated abuse comes from two sources:

* **Data centers and cloud providers.** Bots run on servers at AWS, Google Cloud, DigitalOcean, Hetzner and similar hosts. Real people rarely fill out a form from a server.
* **VPNs and proxies.** Spammers use them to hide their location and switch IP addresses between attempts. That also gets them around per-IP rules like Bit Form's **One entry per IP**, **Submission limits** and **Blocked IP addresses**.

Bit Form doesn't check where a submission comes from. Its IP lists take exact addresses only, so a bot with a fresh IP is never on them. Blocking by IP origin closes that gap, even for a bot with no spam history.

> Not sure where a suspicious IP comes from? Paste it into [IP Reputation Check](https://ipreputationcheck.com/) to see if it belongs to a VPN or data center.

## **Method 1: Block VPN and Cloud IPs with Oopspam**

The [Oopspam Anti-Spam plugin](https://www.oopspam.com/wordpress) supports Bit Form natively. It checks every new submission on the server, after Bit Form's own checks and before the entry is saved. There is no [CAPTCHA](https://www.oopspam.com/blog/best-captcha-alternatives) and no change to your forms.

### **Step 1: Install the Plugin**

In WordPress, go to **Plugins > Add New**, search for **[Oopspam Anti-Spam](https://wordpress.org/plugins/oopspam-anti-spam/)**, then install and activate it.

![Install the Oopspam Anti-Spam plugin](/blog/assets/posts/oopspam-anti-spam-overview.png "Install the Oopspam Anti-Spam plugin")

### **Step 2: Add Your API Key**

[Create a free Oopspam account](https://app.oopspam.com/Identity/Account/Register) and copy your API key. In WordPress, go to **Settings > Oopspam Anti-Spam**. In the **General** tab, select **Oopspam Dashboard** as the source and paste your key into **My API Key**.

![Copy your API key from the Oopspam dashboard](/blog/assets/posts/oopspam-dashboard-api.png "Copy your API key from the Oopspam dashboard")

![Paste your key into the My API Key field](/blog/assets/posts/oopspam-api-key.png "Paste your key into the My API Key field")

### **Step 3: Activate Bit Form Protection**

Scroll to the **Bit Form** section and turn on **Activate Spam Protection**. This covers every Bit Form form on your site.

![Turn on Activate Spam Protection in the Bit Form section](/blog/assets/posts/bitform-section.png "Turn on Activate Spam Protection in the Bit Form section")

### **Step 4: Enable IP Filtering**

Open the **IP Filtering** tab. You'll see two toggles:

* **Block Cloud Providers:** blocks submissions from 1,500+ known cloud providers, such as AWS, Google Cloud and Azure. This is the safer, high-impact setting. Turn it on first.
* **Block VPNs:** blocks submissions from known VPN services. Use it with care, because some real visitors use a personal VPN for privacy.

Click **Save Changes**.

![Turn on Block VPNs and Block Cloud Providers in the IP Filtering tab](/blog/assets/posts/ip-filtering-oopspam.png "Turn on Block VPNs and Block Cloud Providers in the IP Filtering tab")

### **Step 5: Turn On Trust Proxy Headers (If You Use Cloudflare or Another Proxy)**

IP filtering only works if Oopspam sees the visitor's real IP address. If your site runs behind Cloudflare or another proxy, open the **Misc** tab and turn on **Trust proxy headers**.

![Enable Trust proxy headers in the Misc tab](/blog/assets/posts/trust-proxy-headers.png "Enable Trust proxy headers in the Misc tab")

### **Step 6: Set the Spam Message and Test**

Write the message blocked visitors see in the **Bit Form Spam Message** field, for example: "We couldn't accept your submission. If you're using a VPN, turn it off and try again, or email us at name@example.com." Bit Form shows it in the form's message area.

Then connect to a VPN and submit the form. You'll see your spam message, and the entry isn't saved.

![The spam message shown on a blocked Bit Form submission](/blog/assets/posts/bitform-spam-message.png "The spam message shown on a blocked Bit Form submission")

Open **Spam Entries** in WordPress. The entry should show VPN or cloud provider as the reason. If a real visitor was blocked, click **Not Spam** on the entry. Learn more in the [form entries guide](https://help.oopspam.com/wordpress/form-entries/).

### **Step 7: Add Extra Layers *(Optional)***

* **Rate limiting:** [cap submissions](https://www.oopspam.com/blog/how-to-limit-form-submissions-in-bit-form) per IP or email per hour.
* **Country filtering:** reject submissions from countries you don't serve. See [How to block countries in Bit Form forms](https://www.oopspam.com/blog/how-to-block-countries-in-bit-form-forms).

## **Method 2: Block VPN and Cloud IPs with Cloudflare**

If your site runs behind Cloudflare, you can block traffic at the network edge with custom rules that target [ASNs](https://www.cloudflare.com/learning/network-layer/what-is-an-autonomous-system/) (Autonomous System Numbers). An ASN identifies the network that owns an IP range, such as a cloud host.

![Create a Cloudflare custom rule to block hosting provider ASNs](/blog/assets/posts/security-cloudflare-block-asn.png "Create a Cloudflare custom rule to block hosting provider ASNs")

1. In the Cloudflare dashboard, go to **Security > Security Rules**.
2. Click **Create rule**, then select **Custom rules**.
3. Name the rule, for example "Block hosting providers."
4. Click **Edit expression** and add the ASNs you want to block:
    ```
    (ip.src.asnum in {14061 16509 14618 396982 63949 24940 16276 20473})
    or (ip.src.country eq "T1")
    ```
    This covers DigitalOcean (14061), AWS (16509, 14618), Google Cloud (396982), Linode/Akamai (63949), Hetzner (24940), OVH (16276) and Vultr (20473). **T1** is Cloudflare's label for [Tor traffic](https://developers.cloudflare.com/fundamentals/reference/http-headers/).
5. Choose **Block**, then click **Deploy**.

This rule applies to your whole site. To limit it to Bit Form submissions, scope it to the request Bit Form sends them with. Every Bit Form form posts to WordPress's `admin-ajax.php` with `action=bitforms_submit_form` in the query string, so you can match all three parts. Blocked networks can still read your pages and use the rest of your site:

```
((ip.src.asnum in {14061 16509 14618 396982 63949 24940 16276 20473})
or (ip.src.country eq "T1"))
and http.request.method eq "POST"
and http.request.uri.path eq "/wp-admin/admin-ajax.php"
and http.request.uri.query contains "action=bitforms_submit_form"
```

If WordPress runs in a subfolder, add it to the path, for example `/blog/wp-admin/admin-ajax.php`.

![A Bit Form submission posts to admin-ajax.php with action=bitforms_submit_form](/blog/assets/posts/bitform-submit-network.png "A Bit Form submission posts to admin-ajax.php with action=bitforms_submit_form")

Three things to know:

* **Cloudflare can't target one form.** The form ID travels in the request body, which custom rules don't read, so the rule covers every Bit Form form.
* **Use Block, not Managed Challenge.** A form submitted in the background can't display a challenge page, so a challenged submission simply fails.
* **Test after deploying.** Submit a form from a normal connection to confirm real visitors still get through.

### **Limitations**

* **Manual upkeep.** Hosting networks change, so you must update ASNs yourself.
* **No commercial VPN coverage.** Most VPN providers rent space across many networks.
* **Rule limits.** Cloudflare's Free plan allows only five custom rules.
* **False positives.** Some legitimate businesses route traffic through cloud servers.

Cloudflare works best alongside Oopspam, not instead of it. See Cloudflare's [custom rules documentation](https://developers.cloudflare.com/waf/custom-rules/) for more options.

## **Oopspam vs Cloudflare: Quick Comparison**

<style>
  table {
    border: 2px solid black;
    border-collapse: collapse;
    width: 100%;
  }

  th, td {
    border: 2px solid black;
    padding: 12px;
    text-align: left;
    vertical-align: top;
  }

  th {
    background-color: #f9f9f9;
    font-weight: bold;
  }

  td:first-child {
    font-weight: bold;
  }
</style>

<table>
  <thead>
    <tr>
      <th></th>
      <th>Oopspam</th>
      <th>Cloudflare</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Setup time</td><td>About 5 minutes</td><td>15 to 30 minutes</td></tr>
    <tr><td>Maintenance</td><td>Automatic</td><td>Manual ASN updates</td></tr>
    <tr><td>VPN detection</td><td>Yes</td><td>Tor only (T1)</td></tr>
    <tr><td>Data center blocking</td><td>Yes, 1,500+ cloud providers</td><td>Only ASNs you add</td></tr>
    <tr><td>Scope</td><td>Bit Form forms, with per-form exclusions</td><td>Whole site, or all Bit Form submissions</td></tr>
    <tr><td>Logs with block reason</td><td>Yes, in WordPress</td><td>Cloudflare security events</td></tr>
  </tbody>
</table>

## **FAQ**

### **Does Bit Form block VPNs on its own?**

No. Bit Form doesn't check whether a submission comes from a VPN or data center. Use Oopspam or Cloudflare for that.

### **Will blocking VPNs stop real visitors?**

It can. Some people use a VPN for privacy or work. Start with Block Cloud Providers, add Block VPNs only if spam continues, and review your logs for false positives.

### **Does IP filtering work if my site uses Cloudflare?**

Yes, as long as you turn on **Trust proxy headers** in Oopspam's **Misc** tab. Otherwise Oopspam sees Cloudflare's IP address instead of the visitor's.

### **Can Bit Form's Blocked IP addresses list stop VPN spam?**

Not on its own. It takes exact addresses only, with no ranges, so a bot that switches VPN servers gets a new address each time. Block the networks instead.

## **Final Thoughts**

Bots that spam Bit Form forms mostly run on cloud servers and VPNs. Oopspam blocks both with two toggles and no rule upkeep. Cloudflare adds a network-level layer for technical teams. Use one, or both for full coverage.

## Related guides

- [6 Ways to Protect Your Bit Form Forms from Spam](https://www.oopspam.com/blog/6-ways-to-protect-your-bit-form-forms-from-spam)
- [How to Block Countries in Bit Form Forms](https://www.oopspam.com/blog/how-to-block-countries-in-bit-form-forms)
- [How to Limit Form Submissions in Bit Form](https://www.oopspam.com/blog/how-to-limit-form-submissions-in-bit-form)
