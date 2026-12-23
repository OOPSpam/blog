---
layout: post
title: 6 Ways to Protect Your Bit Form Forms from Spam
date: 2026-12-23T10:00:00.000+04:00
author: daniella
hub: wordpress-forms
image: /blog/assets/posts/meta_bitform_protect_spam.png
description: "Stop spam on Bit Form forms with 6 methods: CAPTCHA,
  empty-submission blocking, IP limits, honeypot, submission limits and Oopspam."
tags:
  - Bit Form
---
The best way to stop spam on Bit Form is to layer protections. Start with the free built-in tools: add a CAPTCHA, block empty submissions and allow one entry per IP where it fits. Bit Form Pro adds a honeypot, submission limits and IP blocking. Then add a server-side spam filter such as Oopspam Anti-Spam (that's us 👋), which supports Bit Form natively and catches what the built-in tools miss.

Bit Form is a drag-and-drop form builder for WordPress by Bit Apps. It powers contact forms, multi-step forms, payment forms, quizzes and registration forms, and is active on more than 10,000 sites. Every public form attracts bots, and every spam entry costs you time in your inbox and in Bit Form's Entries. This guide covers 6 ways to protect Bit Form forms, ordered by setup effort: free built-in options first, then Bit Form Pro features, then a server-side filter that catches what they miss.

## **Why Do Bit Form Forms Get Spam?**

Bit Form forms are public by design, so bots find them like any other form. Three facts shape your defense:

* **The submission is one request.** A bot can send it without loading your page or running its scripts. Checks that run only in the browser don't stop it, so you need a server-side check.
* **Humans spam too.** Paid spammers solve any [CAPTCHA](https://www.oopspam.com/blog/best-captcha-alternatives). Content, IP and email checks stop them.
* **Some forms do more than send email.** A Bit Form form can register users, take payments or send entries to a CRM, Google Sheets or a webhook. A spam entry then creates fake accounts or junk records, not just a junk message.

## **1. Add a CAPTCHA**

Bit Form supports four CAPTCHA services in the free plugin: reCAPTCHA v2, reCAPTCHA v3, Cloudflare Turnstile and hCaptcha ([CAPTCHA settings docs](https://bit-form.com/wp-docs/app-settings/captcha-settings/)). You save the keys once, and every form on your site can use them.

1. Get a **Site Key** and **Secret Key** from your provider, such as Cloudflare Turnstile ([get started guide](https://developers.cloudflare.com/turnstile/get-started/)) or Google reCAPTCHA. Google issues separate keys for v2 and v3.
2. Go to **Bit Form > App Settings > CAPTCHA**. Each provider has its own card, marked **Not set up** until its keys are saved. Click **Set up** on your provider's card, paste both keys and save.
3. For reCAPTCHA v2, hCaptcha or Turnstile, open your form, click **Add Fields** and add the field from **Spam Protection/Captcha**, usually just above the submit button. Then click **Update Form**.
4. For reCAPTCHA v3, open your form's **Settings** tab, select **Form Settings** and turn on **reCAPTCHA v3** under **Spam protection**. Then click **Update Form**.

![The CAPTCHA providers in Bit Form's App Settings](/blog/assets/posts/bitform-captcha-settings.png "The CAPTCHA providers in Bit Form's App Settings")

reCAPTCHA v3 shows no challenge. It rejects submissions that score below **Strictness** (default 0.6) and shows the **Blocked message**. You can't use it together with a reCAPTCHA v2 field on the same form. reCAPTCHA sends visitor data to Google, which matters under GDPR. Turnstile and hCaptcha are lighter on privacy. Compare options in [reCAPTCHA v2 vs v3](https://www.oopspam.com/blog/recaptcha-v2-vs-v3-which-is-right-for-your-website).

## **2. Block Empty Submissions**

Some bots send a form with every field blank. Bit Form can reject those for free.

Open your form, go to **Settings > Form Settings** and turn on **Prevent empty submissions** under **Submission rules**. Write an **Error message** that tells real visitors what to do, then click **Update Form**. The default is "Empty form cannot be submitted."

![Prevent empty submissions, Access & limits and Spam protection in a form's Form Settings](/blog/assets/posts/bitform-form-settings.png "Prevent empty submissions, Access & limits and Spam protection in a form's Form Settings")

This stops blank entries only. A bot that fills in the fields gets through.

## **3. Allow One Entry per IP**

**One entry per IP** accepts one submission from each IP address. It's free and sits under **Access & limits** in **Form Settings**. A repeat visitor sees "This form has already been submitted from your IP address."

Use it for giveaways, polls and one-time applications. Leave it off for contact and support forms: people on the same office, school or public Wi-Fi network share one IP address, so only the first of them could submit. It also has no effect if **Disable entry storage** is on, because it checks saved entries.

## **4. Turn On the Honeypot (Bit Form Pro)**

A honeypot adds hidden fields that real visitors never see. Bots that fill every field fill them too, and the submission is rejected.

With Bit Form Pro, open **Settings > Form Settings** and turn on **Honeypot** under **Spam protection**. Blocked bots see "Token verification failed" ([Form Settings docs](https://bit-form.com/wp-docs/form-settings/)). Bit Form also shows how to build your own honeypot field with conditional logic, which is a Pro feature too ([honeypot guide](https://bit-form.com/wp-docs/others/prevent-a-bot-from-the-form-submission/)).

A honeypot adds no friction. Smarter bots skip hidden fields, so treat it as a first filter, not your only one.

## **5. Set Submission Limits and Block IPs (Bit Form Pro)**

Bit Form Pro adds two more rules under **Access & limits**:

* **Submission limits:** **Limit total entries** closes the form after a number of entries, in total or per minute, hour, day, week, month or year. **Limit entries per person** caps how often one visitor can submit, identified by IP address or by WordPress account. Each limit has its own message.
* **Blocked IP addresses:** add one IP address per row to stop it from submitting. Ranges and wildcards aren't supported.

![Limit entries per person by IP address in Submission limits](/blog/assets/posts/bitform-submission-limits.png "Limit entries per person by IP address in Submission limits")

Limits slow down repeat submissions from one visitor, for example 3 quote requests per day. Blocking IPs works against a known sender. Neither judges content, and spammers who rotate IP addresses or use a VPN get past both.

## **6. Add a Server-Side Spam Filter**

A server-side filter checks each submission after it reaches your server. Bots can't skip it, and visitors see no challenge. It's the only layer here that catches human spammers, AI-written messages and junk with real-looking details.

**[Oopspam Anti-Spam](https://www.oopspam.com/wordpress)** supports Bit Form natively. It scores message content and checks IP and email reputation. Optional rules add rate limits, country and language filters, VPN blocking and disposable email detection. Every blocked submission is logged with a reason.

Oopspam runs after Bit Form's own checks, so your CAPTCHA, honeypot and limits still work as before. It checks new submissions only, not edits to existing entries. Passwords, file uploads, signatures and payment fields are never sent for analysis.

### **How to Set Up Oopspam with Bit Form**

Setup takes about five minutes. You don't need to edit your forms.

In WordPress, go to **Plugins > Add New**, search for **[Oopspam Anti-Spam](https://wordpress.org/plugins/oopspam-anti-spam/)**, then install and activate it. The Setup Wizard opens and walks you through the steps below.

![Install the Oopspam Anti-Spam plugin](/blog/assets/posts/oopspam-anti-spam-overview.png "Install the Oopspam Anti-Spam plugin")

[Create a free Oopspam account](https://app.oopspam.com/Identity/Account/Register) and copy your API key from the dashboard.

![Copy your API key from the Oopspam dashboard](/blog/assets/posts/oopspam-dashboard-api.png "Copy your API key from the Oopspam dashboard")

Go to **Settings > Oopspam Anti-Spam**. In the **General** tab, select **Oopspam Dashboard** as the source and paste your key into **My API Key**.

![Paste your key into the My API Key field](/blog/assets/posts/oopspam-api-key.png "Paste your key into the My API Key field")

Find the **Bit Form** section and turn on **Activate Spam Protection**. This covers every Bit Form form on your site. Two optional settings help with special cases:

* **Content field mapping:** by default, Oopspam checks every multi-line text field, and falls back to single-line text fields when the form has none. To check only specific fields, add the **Form ID** and **Field ID**, then click **Add Pair**. The Field ID is the Bit Form field key, for example `b1-3`, or the field name. If you add several Field IDs for one form, their values are checked together. The email address is always checked separately.
* **Don't protect these forms:** enter the Bit Form form IDs you want to skip, separated by commas.

![Turn on Activate Spam Protection in the Bit Form section](/blog/assets/posts/bitform-section.png "Turn on Activate Spam Protection in the Bit Form section")

To find a field's key, open your form, click the field and look for **Field Key** at the top of **Field Options**. The form ID is the number in the form's shortcode, for example `[bitform id='1']`.

![The Field Key of a Multiline Text field in the Bit Form builder](/blog/assets/posts/bitform-field-key.png "The Field Key of a Multiline Text field in the Bit Form builder")

***Optional:*** set the sensitivity level and turn on rate limiting, country, language, VPN or disposable email filters. If your site runs behind Cloudflare or another proxy, open the **Misc** tab and turn on **Trust proxy headers** so Oopspam sees real visitor IPs.

![Enable Trust proxy headers in the Misc tab](/blog/assets/posts/trust-proxy-headers.png "Enable Trust proxy headers in the Misc tab")

### **Set the Message Visitors See**

When Oopspam blocks a submission, Bit Form shows the **Bit Form Spam Message** from Oopspam's settings in the form's message area. If you leave it empty, visitors see "Your submission has been flagged as spam." Write one that helps real visitors, for example: "Our spam detection classified your submission as spam. Please contact us at name@example.com."

Submit a test entry with spammy text. The form shows your spam message, and the entry isn't saved.

![The spam message shown on a blocked Bit Form submission](/blog/assets/posts/bitform-spam-message.png "The spam message shown on a blocked Bit Form submission")

### **Review Blocked Submissions**

Blocked submissions don't appear in **Bit Form > Entries**, because Bit Form never saves them. Oopspam logs each one in **[Spam Entries](https://help.oopspam.com/wordpress/form-entries/)** with its score, the form and the reason. If a real submission gets blocked, click **Not Spam** on the entry, add the sender to your allowed list, or lower the sensitivity.

![A blocked Bit Form submission in Oopspam's Spam Entries](/blog/assets/posts/bitform-spam-entries.png "A blocked Bit Form submission in Oopspam's Spam Entries")

## **Comparison**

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
      <th>Blocks bots</th>
      <th>Blocks human spam</th>
      <th>Visitor friction</th>
      <th>Cost</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>CAPTCHA (reCAPTCHA v2/v3, hCaptcha, Turnstile)</td><td>Most bots</td><td>No</td><td>Low</td><td>Free</td></tr>
    <tr><td>Prevent empty submissions</td><td>Blank submissions</td><td>No</td><td>None</td><td>Free, built in</td></tr>
    <tr><td>One entry per IP</td><td>Repeat submissions from one IP</td><td>Repeat submissions only</td><td>Blocks people on shared networks</td><td>Free, built in</td></tr>
    <tr><td>Honeypot</td><td>Simple bots</td><td>No</td><td>None</td><td>Bit Form Pro</td></tr>
    <tr><td>Submission limits and blocked IPs</td><td>Repeat submissions and known IPs</td><td>Repeat submissions only</td><td>None until the limit</td><td>Bit Form Pro</td></tr>
    <tr><td>Oopspam (server-side filter)</td><td>Yes</td><td>Yes</td><td>None</td><td>Free plan, then paid</td></tr>
  </tbody>
</table>

## **FAQ**

### **Does Bit Form have built-in spam protection?**

Yes. The free plugin supports reCAPTCHA v2, reCAPTCHA v3, hCaptcha and Cloudflare Turnstile, and can block empty submissions and allow one entry per IP. Bit Form Pro adds a honeypot, submission limits and IP blocking. These stop many bots, but not human spammers or AI-written messages.

### **Does Oopspam work with Bit Form?**

Yes. Oopspam Anti-Spam supports Bit Form natively. Turn on **Activate Spam Protection** in the **Bit Form** section of the plugin settings.

### **Where do blocked Bit Form submissions show up?**

In Oopspam's **Spam Entries** table, with the score and the reason they were blocked. Bit Form doesn't save them, so they don't appear in **Bit Form > Entries**.

### **Can I block countries or VPNs in Bit Form?**

Not with Bit Form alone. Its IP lists take exact addresses only, with no ranges or countries. Use Oopspam's country filtering and IP filtering to block countries, VPNs and data center IPs.

### **Should I use a CAPTCHA and Oopspam together?**

You can, but most sites don't need both. Oopspam works without adding a challenge to your forms. Keep **Prevent empty submissions** on, and add a CAPTCHA only if a specific form still gets bot spam.

## **Final Thoughts**

No single tool stops all spam. Bit Form's free CAPTCHA options, empty-submission blocking and one-entry-per-IP rule handle simple bots, and Bit Form Pro adds a honeypot, limits and IP blocking. A server-side filter like Oopspam catches the rest, including human spam, without adding friction to your forms.

## Related guides

- [How to Block Countries in Bit Form Forms](https://www.oopspam.com/blog/how-to-block-countries-in-bit-form-forms)
- [How to Block VPN and Data Center IP Submissions in Bit Form Forms](https://www.oopspam.com/blog/how-to-block-vpn-and-data-center-ip-submissions-in-bit-form-forms)
- [How to Limit Form Submissions in Bit Form](https://www.oopspam.com/blog/how-to-limit-form-submissions-in-bit-form)
