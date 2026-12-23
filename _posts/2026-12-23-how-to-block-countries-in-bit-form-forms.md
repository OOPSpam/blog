---
layout: post
title: How to Block Countries in Bit Form Forms
date: 2026-12-23T10:15:00.000+04:00
author: daniella
hub: vpn-country-rate-limits
image: /blog/assets/posts/meta_bitform_blockcountries.png
description: Bit Form has no built-in country blocking. Block or allow
  countries on Bit Form forms with Oopspam, or site-wide with Cloudflare.
tags:
  - Bit Form
  - Cloudflare
---
Bit Form has no built-in country blocking. To block countries, use the Oopspam Anti-Spam plugin (that's us 👋) to filter Bit Form submissions by country, or use Cloudflare to block whole countries from your website. For most sites, form-level filtering is the better choice because your site stays open to everyone.

Bit Form is a drag-and-drop form builder for WordPress by Bit Apps. Spam from countries you don't serve fills your inbox and Bit Form's Entries. Blocking those countries cuts the noise.

## **Does Bit Form Have Built-In Country Blocking?**

No. Bit Form offers CAPTCHA fields, empty-submission blocking and one entry per IP for free. Bit Form Pro adds a honeypot, submission limits and lists of blocked or allowed IP addresses ([Form Settings docs](https://bit-form.com/wp-docs/form-settings/)). The IP lists take exact addresses only, with no ranges or countries, and none of the settings look at where a visitor is. To block countries, you need a third-party tool. We cover Bit Form's built-in protection in [6 Ways to Protect Your Bit Form Forms from Spam](https://www.oopspam.com/blog/6-ways-to-protect-your-bit-form-forms-from-spam).

## **Method 1: Block Countries in Bit Form with Oopspam**

**[Oopspam Anti-Spam](https://www.oopspam.com/wordpress)** supports Bit Form natively. It checks each submission on the server after Bit Form's own checks and before the entry is saved. Visitors from blocked countries can still read your site. They just can't submit your forms.

### **What Oopspam Adds to Bit Form**

* **Country filtering:** block or allow submissions from selected countries
* **Trusted countries:** let your core markets skip spam checks
* **Language filtering:** reject messages written in languages you don't support
* **VPN, proxy and data center blocking:** stop visitors who hide their real location
* **Rate limiting:** cap how often one IP or email can submit
* **Logs:** see every blocked submission and the reason it was blocked

### **How to Set It Up**

**Step 1: Install the Oopspam plugin**

In WordPress, go to **Plugins > Add New**, search for **Oopspam Anti-Spam**, then install and activate it. You can also download it from the [WordPress plugin directory](https://wordpress.org/plugins/oopspam-anti-spam/).

![Install Oopspam Anti-Spam from the WordPress plugin directory](/blog/assets/posts/oopspam-anti-spam-overview.png "Install Oopspam Anti-Spam from the WordPress plugin directory")

**Step 2: Get your API key**

[Create a free Oopspam account](https://app.oopspam.com/Identity/Account/Register) and copy your API key from the dashboard.

![Copy your API key from the Oopspam dashboard](/blog/assets/posts/oopspam-dashboard-api.png "Copy your API key from the Oopspam dashboard")

**Step 3: Connect the API key**

Go to **Settings > Oopspam Anti-Spam**. Paste the key into **My API Key** and select **Oopspam Dashboard** as the key source. Save your changes.

![Paste your API key into the My API Key field](/blog/assets/posts/oopspam-api-key.png "Paste your API key into the My API Key field")

**Step 4: Turn on Bit Form protection**

Scroll to the **Bit Form** section and turn on **Activate Spam Protection**. This covers every Bit Form form on your site. To skip a form, enter its form ID under **Don't protect these forms**.

![Turn on Activate Spam Protection in the Bit Form section](/blog/assets/posts/bitform-section.png "Turn on Activate Spam Protection in the Bit Form section")

**Step 5: Block or allow countries**

Go to **Country Filtering** under the **General** tab. You'll see three options:

* **Trusted Countries:** submissions from these countries skip all spam checks. Use this only for your core market or internal team.
* **Country Allowlist:** only accept submissions from these countries. Everyone else is blocked.
* **Country Blocklist:** reject submissions from these countries. Quick-add buttons let you add common groups, such as China and Russia, African countries or EU countries.

Trusted Countries always override the blocklist. Pick the allowlist if you only serve a few countries. Pick the blocklist if most of your spam comes from a few countries. Save your settings.

![Set up country filtering for Bit Form in Oopspam](/blog/assets/posts/country-filtering-settings.png "Set up country filtering for Bit Form in Oopspam")

**Step 6: Turn on Trust proxy headers (if you use Cloudflare or another proxy)**

If your site runs behind Cloudflare or another proxy, go to the **Misc** tab and turn on **Trust proxy headers**. Without it, Oopspam sees the proxy's IP address instead of the visitor's, and country rules match the wrong location.

![Enable Trust proxy headers in the Misc tab](/blog/assets/posts/trust-proxy-headers.png "Enable Trust proxy headers in the Misc tab")

**Step 7: Set the spam message and test**

Write the message blocked visitors see in the **Bit Form Spam Message** field, for example: "We can't accept submissions from your region. Please email us at name@example.com." Bit Form shows it in the form's message area. If you leave it empty, visitors see "Your submission has been flagged as spam."

Then connect to a VPN server in a country on your blocklist and submit the form. You'll see your spam message, and the entry isn't saved.

![The spam message shown on a blocked Bit Form submission](/blog/assets/posts/bitform-spam-message.png "The spam message shown on a blocked Bit Form submission")

The entry appears in **Spam Entries** with the country as the reason. If you also block VPNs, the reason may say VPN instead, which still confirms the block works.

### **Review Blocked Submissions**

Oopspam logs every submission it checks in your WordPress database ([form entries guide](https://help.oopspam.com/wordpress/form-entries/)). Blocked submissions don't appear in **Bit Form > Entries**, because Bit Form never saves them. Find them in **Spam Entries**, with the form and the reason. If a real visitor was blocked, click **Not Spam** on the entry.

![A blocked Bit Form submission in Oopspam's Spam Entries](/blog/assets/posts/bitform-spam-entries.png "A blocked Bit Form submission in Oopspam's Spam Entries")

### **Turn On Extra Filters**

Country blocking alone won't stop spammers who use a VPN. Combine it with:

* **VPN and data center IP blocking:** see [How to block VPN and data center IP submissions in Bit Form forms](https://www.oopspam.com/blog/how-to-block-vpn-and-data-center-ip-submissions-in-bit-form-forms).
* **Rate limiting:** see [How to limit form submissions in Bit Form](https://www.oopspam.com/blog/how-to-limit-form-submissions-in-bit-form).
* **Language filtering:** see [How to block foreign language spam in WordPress forms](https://www.oopspam.com/blog/how-to-block-foreign-language-spam-in-wordpress-forms).

## **Method 2: Block Entire Countries with Cloudflare**

Cloudflare blocks visitors from selected countries before they reach your website. Use it when you face a targeted attack, heavy scraping or a legal reason to restrict a region.

> **Important:** This method blocks your entire website for those countries, not only your Bit Form forms.

1. Log in to the Cloudflare dashboard and select your domain.
2. Go to **Security > Security Rules**.
3. Click **Create rule**, then select **Custom rules**. Name the rule (for example, "Block countries").
4. Under **When incoming requests match**, set **Field** to **Country**, **Operator** to **is in**, and select the countries.
5. Under **Then take action**, choose **Block**, or **Managed Challenge** if you want real people to get through after a quick check.
6. Click **Deploy**.

See Cloudflare's [custom rules documentation](https://developers.cloudflare.com/waf/custom-rules/) or our guide on [how to block countries in Cloudflare](https://www.oopspam.com/blog/blocking-countries-from-accessing-your-website-using-cloudflare).

![Create a Cloudflare security rule to block countries](/blog/assets/posts/cloudflare-security-rules.png "Create a Cloudflare security rule to block countries")

## **Which Method Should You Use?**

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
      <th>Method</th>
      <th>What it blocks</th>
      <th>Can blocked visitors read your site?</th>
      <th>Logs with block reason</th>
      <th>Best for</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Bit Form built-in</td><td>Not available (exact IP addresses only, Pro)</td><td>Yes</td><td>No</td><td>Needs a third-party tool</td></tr>
    <tr><td>Oopspam</td><td>Form submissions only</td><td>Yes</td><td>Yes</td><td>Spam control, region filtering</td></tr>
    <tr><td>Cloudflare</td><td>Your entire website</td><td>No</td><td>Cloudflare security events</td><td>Attacks, compliance, server load</td></tr>
  </tbody>
</table>

## **FAQ**

### **Can I block countries in Bit Form without a plugin?**

Not inside Bit Form. Its form settings don't use location, and its IP lists take exact addresses only. Without a plugin, your only option is a network firewall such as Cloudflare, which blocks your whole site.

### **Does country blocking work on every Bit Form form?**

Yes. Once **Activate Spam Protection** is on, Oopspam's country rules apply to every Bit Form form, except the ones you list under **Don't protect these forms**.

### **Will country blocking stop spammers who use a VPN?**

No. A VPN makes the visitor appear to be in the VPN server's country. Turn on Oopspam's VPN and cloud provider blocking alongside country filtering.

### **Should I use the allowlist or the blocklist?**

Use the allowlist if you only serve a few countries, such as a local business. Use the blocklist if your audience is global and spam comes from a few countries.

## **Final Thoughts**

Bit Form doesn't block countries on its own, but you can add it in a few minutes. Oopspam filters submissions by country, language, IP reputation and content while your site stays open to every visitor. Cloudflare is the heavier option when you need to keep a region off your whole site.

For more, see our [complete guide to blocking countries from your website](https://www.oopspam.com/blog/how-to-block-countries-from-your-website-the-complete-guide).

## Related guides

- [6 Ways to Protect Your Bit Form Forms from Spam](https://www.oopspam.com/blog/6-ways-to-protect-your-bit-form-forms-from-spam)
- [How to Block VPN and Data Center IP Submissions in Bit Form Forms](https://www.oopspam.com/blog/how-to-block-vpn-and-data-center-ip-submissions-in-bit-form-forms)
- [How to Limit Form Submissions in Bit Form](https://www.oopspam.com/blog/how-to-limit-form-submissions-in-bit-form)
