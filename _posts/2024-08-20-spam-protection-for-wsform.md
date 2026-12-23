---
layout: post
title: 5 Ways To Prevent Spam On WS Form
date: 2022-11-30
last_modified_at: 2026-05-22T01:51:00.000+08:00
author: onar
hub: wordpress-forms
image: /assets/posts/ws-form/twitterCard.png
description: Learn how to add spam protection to WS Form with these 5 different
  methods in WordPress.
tags:
  - WordPress
  - contact_form
  - wsform
---
<center>
<img loading="lazy"  width="600" alt="Oopspam Anti-Spam WordPress Plugin supports WS Form" src="/blog/assets/posts/ws-form/WSForm.png">
</center>
<br/>

[WS Form](https://wsform.com/) is one of the most feature-rich form builders for WordPress. It supports over 55 field types, 100 ready-to-go templates, and all other good stuff like conditional logic and multi-step forms. My favorite part of WS Form is the developer friendliness of it. It has Debug Console that allows you quickly test forms. Similar to other popular form builders, it has lots of hooks for custom integrations. When it comes to spam protection, they offer much built-in integration like reCAPTCHA, hCAPTCHA, Turnstile. Note that not all features are available in [free WS Form Lite](https://wordpress.org/plugins/ws-form/). In terms of spam filtering, it seems only reCAPTCHA, hCAPTCHA, and Turnstile are part of WS Form Lite.

{% include toc.md %}

## Oopspam WordPress plugin

[Oopspam WordPress plugin](https://wordpress.org/plugins/oopspam-anti-spam/) (that's us 👋) is another way to stop spam in WS Form and WordPress comments. The plugin works with [Oopspam](https://www.oopspam.com/) API that protects over 3.5M websites daily. While other spam filtering methods listed above are free, Oopspam is a premium service and comes with 40 spam checks/month to test and see the difference.

It's likely you have already tried the below options, and they didn't work for you. It could be a [slow website from reCAPTCHA](https://www.oopspam.com/blog/recaptcha-performance-analyses) or overwhelming spam you are still getting despite implementing the below alternatives. These are benefits Oopspam has over other alternative:

1. Doesn't slow down your website
2. Keeps your site accessible to all users
3. Stops both human spammers and bots

On the plugin's settings page, you could also adjust how sensitive you want your spam filter to be. Even keeping (recommended) the default **Sensitivity level** setting will help you cut down spam to zero.

![Oopspam WordPress Plugin Sensitivity level](https://www.oopspam.com/assets/WP_SensitivyLevel.jpg "Oopspam WordPress Plugin Sensitivity level")

In addition, the plugin allows you to set up a filter to accept submissions only from [certain countries](https://www.oopspam.com/blog/how-to-block-countries-in-ws-form) and languages.

![Oopspam WordPress Plugin country & language restrictions](https://www.oopspam.com/assets/country-language-filter.png "Oopspam WordPress Plugin country & language restrictions")

> ✨ Since then, we have also added the **Block messages from these countries** feature.

![Oopspam WordPress Plugin block countries](https://www.oopspam.com/blog/assets/wp-block-countries.png "Oopspam WordPress Plugin block countries")

Here are a few steps to activate spam protection for WS Form

1. [Subscribe to get an API key](https://app.oopspam.com/Identity/Account/Register) then copy-paste the API key to the plugin's appropriate field under **Settings->Oopspam Anti-Spam** on your WordPress Admin Dashboard.

   > ℹ️ Make sure to select Oopspam Dashboard on the setting page
2. If you have WS Form installed then a special section will appear on the Oopspam Anti-Spam plugin's settings page.

   ![Oopspam Anti-Spam WordPress Plugin Settings](/blog/assets/posts/ws-form/oopspam.png "Oopspam Anti-Spam WordPress Plugin Settings")
3. On this page, you need to activate the spam filtering for WS Form by switching on the **Activate Spam Protection** toggle.
4. Don't forget to enter a short message to display when a spam form entry is submitted. Your message will appear at the bottom of the message field.
5. We are done with setting up the Oopspam plugin. 🎉

Now your form is ready to receive submissions. [Each submission](https://www.oopspam.com/blog/how-to-limit-form-submissions-in-ws-form) will be checked by Oopspam for spam.

<center>
<img loading="lazy"  alt="Oopspam detected spam on WS Form" src="/blog/assets/posts/ws-form/oopspam-message.png">
</center>
<br/>

## Honeypot

[We wrote](https://www.oopspam.com/blog/ways-to-stop-spam#honeypot-filter-spam-with-a-hidden-field) extensively about the honeypot technique and how it works. While it's not as effective as it used to be, it still prevents some bots from spamming your contact forms. Here is a short description of what the honeypot method is:

> A honeypot field is a hidden field that is meant to be filled only by bots. Bots scan a website and fill in all the fields, including the hidden field in your form. WS Form will automatically dismiss every submission with an entry in a honeypot field.

[WS Form](https://www.oopspam.com/blog/wsform-block-user) comes with a built-in honeypot field. It is by default disabled, so you need to enable it. I recommend activating the honeypot field as it's an easy and simple way to fool basic bots. 

Follow these steps to add a honeypot field to your WS Forms:

1. Edit your form
2. Go to Form Settings by clicking the gear icon on the top-right corner.
3. Switch to the SPAM tab
4. Under the Honeypot setting, click Enabled

Check out the screenshot below if you are a visual person.

![WS Form Honeypot](/blog/assets/posts/ws-form/honeypot.png "WS Form Honeypot")

## reCAPTCHA

Like most form builders, WS Form supports reCAPTCHA. reCAPTCHA comes as a field, meaning you need to add the reCAPTCHA field to your form from Toolbox and configure it.

It supports both reCAPTCHA v2 and v3 (Invisible reCAPTCHA). reCAPTCHA is available both for free Lite and paid Pro versions. Enabling reCAPTCHA is pretty straightforward through the plugin's settings. It involves creating Google Account then grabbing `Site Key`, and `Secret Key` and pasting them to appropriate fields under Toolbox -> reCAPTCHA in Edit Form mode. Check out the official tutorial on [how to set up reCAPTCHA in WS Form](https://wsform.com/knowledgebase/recaptcha/).

### Should I use reCAPTCHA v2 or v3?

v3 came after many people complained about accessibility and usability issues with v2. v2 asks visitors to solve a challenge before submitting a form. To address this issue, Google removed the "challenge" part of reCAPTCHA. As a result, with v3, users don't solve any challenges. Instead, it tracks the user's behavior on your website and scores the user from 0 (bot) to 1 (human). It is up to the website owner to determine the threshold. In WS Form, you can control this threshold under *Form Settings -> Spam -> Spam Threshold*.

Many people are happy with reCAPTCHA. It is effective against simple bots, however, advanced bots can [bypass reCAPTCHA](https://www.oopspam.com/blog/bypassing-captcha). There are also "captcha farms" where people get paid to solve reCAPTCHA. It may also [slow down your website](/blog/recaptcha-performance-analyses) as it loads extra js files into your website.

![WS Form reCAPTCHA](/blog/assets/posts/ws-form/reCaptcha.png "WS Form reCAPTCHA")

If you are looking for a free solution, reCAPTCHA is a good option.

## hCAPTCHA

Similar to reCAPTCHA, hCAPTCHA is supported in both versions of the WS Form. They work similarly and suffer from the same limitations. hCAPTCHA integration comes with two types: Visible and Invisible. The most notable difference between reCAPTCHA and hCAPTCHA is privacy. hCAPTCHA is considered a privacy-friendly alternative to reCAPTCHA. Setting up hCAPTCHA is also very similar to hCAPTCHA. Check out [the official tutorial on WS Form documentation](https://wsform.com/knowledgebase/hcaptcha/). It involves adding the reCAPTCHA field to your form and entering Site Key and Secret Key. You can obtain these keys by creating an account on [hCaptcha's website](https://www.hcaptcha.com/).

![WS Form hCAPTCHA](/blog/assets/posts/ws-form/hCaptcha.png "WS Form hCAPTCHA")

If you are getting spammed and you already tried other options, it's a good practice to try hCAPTCHA as well. It's free and already built-in with WS Form. In some cases, however, the switch from reCAPTCHA to hCAPTCHA doesn't change much as spammers can bypass CAPTCHA solutions nowadays.

## Turnstile

WS Form also comes with Cloudflare's Turnstile integration. Turnstile is still in open beta. It's similar to invisible CAPTCHA alternatives in terms of how it works. However, unlike reCAPTCHA and hCAPTCHA, it doesn't have a visible mode. So, there is no challenge to solve for users. That being said in some cases if a user is suspected to be a bot, some sort of interaction is needed by the user.

Here is how [Cloudflare's docs](https://developers.cloudflare.com/turnstile) describes this interaction:

> A non-intrusive interactive challenge (such as clicking a button), if the visitor is a suspected bot.

Like reCAPTCHA and hCAPTCHA, Turnstile injects a JavaScript file into your website and runs on the user's browser. This makes it suspectable to manipulation and bypassing. You could prevent this by [putting your websites behind Cloudflare CDN](/blog/spam-protection-for-givewp#cloudflare) instead of relying on Turnstile. Remember that if your website is already behind Cloudflare CDN, you don't need to use Turnstile.

To add Turnstile to your WS Form, follow [steps on WS Form's knowledge base](https://wsform.com/knowledgebase/cloudflare-turnstile/). Here is a quick way to add it to your forms:

1. Edit your form
2. Add the Turnstile field to your form
3. Go to the field setting
4. Enter Site Key and Secret Key
5. Done! 🎉

![WS Form Turnstile](/blog/assets/posts/ws-form/turnstile.png "WS Form Turnstile")

More about Turnstile check out: [What No One Tells You About Cloudflare Turnstile](https://www.oopspam.com/blog/cloudflare-turnstile).

## Final thoughts

All websites eventually get hit by spammers. As a website grows and gets more traffic, it attracts more serious spammers with advanced bots. The CAPTCHA solutions will protect your website to a certain degree but they are not enough for targeted spam attacks, manual spam, and sophisticated bots. I hope this article helps you find a solution to your spam problem.

That is all! Go on and create your forms.

Happy spam-free day!

## Related guides

- [Troubleshooting WS Form Not Sending Email Notifications](https://www.oopspam.com/blog/wsform-notification-issue)
