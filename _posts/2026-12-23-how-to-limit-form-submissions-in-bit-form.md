---
layout: post
title: How to Limit Form Submissions in Bit Form
date: 2026-12-23T10:45:00.000+04:00
author: daniella
hub: vpn-country-rate-limits
image: /blog/assets/posts/meta_bitform_limit_submissions.png
description: Limit Bit Form submissions with One entry per IP, Bit Form Pro's
  Submission limits, Oopspam rate limiting per IP and email, or Cloudflare.
tags:
  - Bit Form
  - Cloudflare
---
Free Bit Form can accept one entry per IP address, but nothing more flexible. Bit Form Pro adds **Submission limits**, which cap total entries and entries per person over a time period. For hourly limits per IP and per email that also catch spam, use the Oopspam Anti-Spam plugin (that's us 👋). Cloudflare's rate limiting rules add a coarser limit at the network edge.

Bit Form powers contact forms, polls, quizzes, applications and registrations. Without a limit, one bot can send hundreds of entries in minutes, and each one lands in your inbox and Bit Form's Entries. This guide covers each option, step by step.

## **Method 1: Use Bit Form's Own Limits**

Bit Form's limits live in each form's settings. Open the form, click the **Settings** tab and select **Form Settings**. The limits sit under **Access & limits** ([Form Settings docs](https://bit-form.com/wp-docs/form-settings/)). Click **Update Form** to save.

![Access & limits in a Bit Form form's Form Settings](/blog/assets/posts/bitform-form-settings.png "Access & limits in a Bit Form form's Form Settings")

**One entry per IP (free).** Turn it on to accept one submission from each IP address. A repeat visitor sees "This form has already been submitted from your IP address." The message can't be changed. Use it for giveaways and polls, not contact forms: people on the same office, school or public Wi-Fi network share one IP, so only the first of them could submit.

**Submission limits (Bit Form Pro).** Click the row to open it. It holds two limits, which you can use separately or together:

* **Limit total entries:** the number of entries the form accepts, counted in total or per minute, hour, day, week, month or year. Use it for event sign-ups or applications with a fixed number of places.
* **Limit entries per person:** how many times one visitor can submit, identified by IP address (**Per User (IP Address)**) or WordPress account (**Per User (Logged in ID)**), in total or per period.

Each limit has a **Limit message** shown over the form once it's reached. The default for the per-person limit is "You have reached the maximum number of submissions allowed."

![Limit entries per person by IP address in Submission limits](/blog/assets/posts/bitform-submission-limits.png "Limit entries per person by IP address in Submission limits")

Time periods are rolling: **Per Day** means the last 24 hours, not since midnight. Limits count the entries Bit Form saves, so they don't work while **Disable entry storage** is on.

These limits suit votes, surveys and one-time applications. They have gaps for spam: an IP limit fails when a bot rotates IPs, a logged-in limit only covers members, and neither can limit by email address.

## **Method 2: Rate Limit Submissions per IP and Email with Oopspam**

The [Oopspam Anti-Spam plugin](https://www.oopspam.com/wordpress) supports Bit Form natively. It checks each new submission on the server and blocks visitors who go over your hourly limit, before Bit Form saves the entry.

### **How to Set It Up**

In WordPress, go to **Plugins > Add New**, search for **[Oopspam Anti-Spam](https://wordpress.org/plugins/oopspam-anti-spam/)**, then install and activate it.

![Install the Oopspam Anti-Spam plugin](/blog/assets/posts/oopspam-anti-spam-overview.png "Install the Oopspam Anti-Spam plugin")

[Create a free Oopspam account](https://app.oopspam.com/Identity/Account/Register) and copy your API key. Go to **Settings > Oopspam Anti-Spam**. In the **General** tab, select **Oopspam Dashboard** as the source and paste your key into **My API Key**.

![Paste your key into the My API Key field](/blog/assets/posts/oopspam-api-key.png "Paste your key into the My API Key field")

Scroll to the **Bit Form** section and turn on **Activate Spam Protection**.

![Turn on Activate Spam Protection in the Bit Form section](/blog/assets/posts/bitform-section.png "Turn on Activate Spam Protection in the Bit Form section")

Open the **Rate Limiting** tab and turn on **Enable Rate Limiting**. Then set your limits:

* **Max submissions per IP per hour:** how many times one IP address can submit in an hour.
* **Max submissions per email per hour:** how many times one email address can submit in an hour.
* **Block duration (in hours):** how long an IP or email stays blocked after hitting the limit.
* **Data clean-up frequency (in hours):** how often Oopspam clears the table it uses to track submissions.

Click **Save Changes**.

![Turn on rate limiting and set limits per IP and email](/blog/assets/posts/enabled-rate-limiting-settings.png "Turn on rate limiting and set limits per IP and email")

A good starting point is 3 submissions per hour per IP and per email, a 24-hour block and a 48-hour clean-up.

If your site runs behind Cloudflare or another proxy, open the **Misc** tab and turn on **Trust proxy headers**. Without it, all visitors share the proxy's IP and could hit the limit together.

![Enable Trust proxy headers in the Misc tab](/blog/assets/posts/trust-proxy-headers.png "Enable Trust proxy headers in the Misc tab")

### **Set the Spam Message and Test**

Write the message blocked visitors see in the **Bit Form Spam Message** field, for example: "You've sent several submissions in a short time. Please try again later or email us at name@example.com." Bit Form shows it in the form's message area.

Then submit the form a few more times than your limit allows. The blocked attempt shows your spam message, and the entry isn't saved.

![The spam message shown on a blocked Bit Form submission](/blog/assets/posts/bitform-spam-message.png "The spam message shown on a blocked Bit Form submission")

Check **Spam Entries** in WordPress to see blocked attempts and the reason ([form entries guide](https://help.oopspam.com/wordpress/form-entries/)). Blocked attempts don't appear in **Bit Form > Entries**.

![A blocked Bit Form submission in Oopspam's Spam Entries](/blog/assets/posts/bitform-spam-entries.png "A blocked Bit Form submission in Oopspam's Spam Entries")

### **Add More Filters**

[Rate limiting](https://www.oopspam.com/blog/protecting-forms-with-rate-limiting-in-wordpress-using-oopspam) works best with Oopspam's other filters:

* **VPN and data center blocking:** see [How to block VPN and data center IP submissions in Bit Form forms](https://www.oopspam.com/blog/how-to-block-vpn-and-data-center-ip-submissions-in-bit-form-forms).
* **Country filtering:** see [How to block countries in Bit Form forms](https://www.oopspam.com/blog/how-to-block-countries-in-bit-form-forms).
* **Disposable email blocking:** see [How to block disposable email addresses in WordPress forms](https://www.oopspam.com/blog/how-to-block-disposable-email-addresses-in-wordpress-forms). Throwaway addresses are how bots get around per-email limits.

## **Method 3: Add a Cloudflare Rate Limiting Rule**

If your site runs behind Cloudflare, a [rate limiting rule](https://developers.cloudflare.com/waf/rate-limiting-rules/) can stop bursts of requests at the network edge, before they reach WordPress.

Every Bit Form form posts its submissions to WordPress's `admin-ajax.php`, with `action=bitforms_submit_form` in the query string.

![A Bit Form submission posts to admin-ajax.php with action=bitforms_submit_form](/blog/assets/posts/bitform-submit-network.png "A Bit Form submission posts to admin-ajax.php with action=bitforms_submit_form")

1. In the Cloudflare dashboard, go to **Security > Security Rules**.
2. Click **Create rule**, then select **Rate limiting rules**.
3. Name the rule, for example "Limit form submissions."
4. Under **When incoming requests match**, set **URI Path** to **equals** `/wp-admin/admin-ajax.php`. On Pro and higher plans, also add **URI Query String** **contains** `action=bitforms_submit_form`, so the rule counts only Bit Form submissions.
5. Set the rate, for example 5 requests per 10 seconds per IP.
6. Choose **Block** as the action, then click **Deploy**.

Three things to know:

* **It's short-term only on the Free plan.** You get one rate limiting rule, a 10-second counting period and a 10-second block. That stops fast floods, not a bot that sends one entry a minute.
* **On the Free plan, it counts more than submissions.** Free rules can match the path but not the query string, so every request to `admin-ajax.php` counts, including the WordPress dashboard's background requests and other plugins. Set the limit high enough that normal use never hits it, and test after deploying.
* **It doesn't know about emails.** Cloudflare counts by IP only, so it can't stop one email address from submitting again from a new IP.

Use Cloudflare for burst protection and Oopspam for the hourly per-IP and per-email limits.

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
      <th>Goal</th>
      <th>Best method</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Close a form after a set number of entries</td><td>Bit Form Pro: Limit total entries</td></tr>
    <tr><td>Allow one vote or application per visitor</td><td>One entry per IP (free), or Limit entries per person by logged-in user (Pro)</td></tr>
    <tr><td>Stop one visitor from flooding a form</td><td>Oopspam rate limiting per IP</td></tr>
    <tr><td>Stop repeat submissions from one email address</td><td>Oopspam rate limiting per email</td></tr>
    <tr><td>Stop fast bursts before they reach WordPress</td><td>Cloudflare rate limiting rule</td></tr>
  </tbody>
</table>

## **FAQ**

### **Can Bit Form limit submissions in the free version?**

Partly. The free plugin has **One entry per IP**, which allows one submission per IP address for good. Total limits, per-person limits over a time period and limits by logged-in user need Bit Form Pro's **Submission limits**.

### **What's the difference between Bit Form's limits and Oopspam's rate limiting?**

Bit Form's limits cap total entries and entries per IP or logged-in user over a period, and show a message over the form. Oopspam caps submissions per IP and per email per hour, blocks for a set time, and also runs its spam checks on every submission.

### **What limit should I set?**

Start with 3 submissions per hour per IP and per email. Raise it if real users submit several entries in one session.

### **Will rate limiting block visitors on a shared network?**

It can, since people in one office or school may share an IP. Keep the per-IP limit a little higher than the per-email limit, and review **Spam Entries** for false positives.

## **Final Thoughts**

Free Bit Form allows one entry per IP, and Bit Form Pro adds flexible submission limits for votes and one-time forms. Oopspam adds hourly limits per IP and per email alongside its other spam checks. Cloudflare adds burst protection at the network edge.

## Related guides

- [6 Ways to Protect Your Bit Form Forms from Spam](https://www.oopspam.com/blog/6-ways-to-protect-your-bit-form-forms-from-spam)
- [How to Block Countries in Bit Form Forms](https://www.oopspam.com/blog/how-to-block-countries-in-bit-form-forms)
- [How to Block VPN and Data Center IP Submissions in Bit Form Forms](https://www.oopspam.com/blog/how-to-block-vpn-and-data-center-ip-submissions-in-bit-form-forms)
