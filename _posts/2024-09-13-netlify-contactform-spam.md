---
layout: post
title: Stop spam on Netlify Forms using Zapier and Oopspam
date: 2023-10-21
last_modified_at: 2026-12-24
author: onar
hub: automation
image: /assets/posts/social-media-meta.png
description: Learn how to add spam protection to your Netlify Forms without reCAPTCHA
tags:
  - zapier
  - contact_form
---
<center>
<a href="https://zapier.com/apps/email/integrations/netlify/1579593/spam-check-new-netlify-contact-form-submissions-with-oopspam-and-send-outbound-emails">
<img loading="lazy"  width="600" alt="Spam protection for Netlify contact form in Zapier" src="/blog/assets/posts/netlify/overall-setup.png">
</a>
</center>
<br/>

<script type="module" src="https://cdn.zapier.com/packages/partner-sdk/v0/zapier-elements/zapier-elements.esm.js"></script>

<link rel="stylesheet" href="https://cdn.zapier.com/packages/partner-sdk/v0/zapier-elements/zapier-elements.css"/>

{% include toc.md %}

## Intro

[Netlify](https://netlify.com/) is a leading website deployment platform known for its ability to deliver highly scalable websites. It simplifies the build process and makes it possible to deploy websites quickly. 

In this article we will focus on [Netlify Forms](https://www.netlify.com/platform/core/forms/) and its anti-spam features. It is easy to set up Netlify Forms, all you need to do is add its ``netlify'' attribute to an HTML form and it will automatically collect all form data.

By default, all forms are filtered by Akismet. After the submissions go through the spam filter, they are categorized into two lists: not spam entries under *Verified Submissions* and spam entries under *Spam Submissions*.  Years ago, I had a simple website hosted on Netlify with a form, so I decided to check *Verified Submissions*. To my surprise, I noticed a lot of obvious spam submissions going through. Here are a few of them:

![Netlify Form Verified Submissions](/blog/assets/posts/netlify/verified-submissions.png "Netlify Form Verified Submissions")

but it also did a good job of catching a lot of them:

![Netlify Form Spam Submissions](/blog/assets/posts/netlify/spam-submissions.png "Netlify Form Spam Submissions")

In addition to Akismet, Netlify Forms also supports the [reCAPTCHA](https://docs.netlify.com/forms/spam-filters/#recaptcha-2-challenge) and [honeypot](https://docs.netlify.com/forms/spam-filters/#honeypot-field) fields. We previously talked about [how the honeypot technique prevents bots](https://www.oopspam.com/blog/ways-to-stop-spam#honeypot-filter-spam-with-a-hidden-field) from spamming your forms. Although it's less effective now, it still works to some extent.
The hidden honeypot field will not be visible to humans, but bots will consider it a valid field. Bots scan web pages and fill in all fields, including the hidden field in your form. Netlify Forms will reject any submission that contains an entry in a hidden field.

However, [reCAPTCHA](https://www.oopspam.com/blog/best-recaptcha-alternatives) and other [CAPTCHA](https://www.oopspam.com/blog/best-captcha-alternatives) solutions are becoming irrelevant due to the availability of low-cost services to solve them.

If you are still getting spam with the options available to you through Netlify, this article will look at an alternative solution to prevent spam submissions to Netlify contact forms. The approach is to use automation tools such as [Zapier](https://zapier.com/) or [Make](https://www.make.com) to capture form submissions, then filter them through a spam filter (using [Oopspam](https://www.oopspam.com/)) before finally sending an email notification to yourself.

I'll be using Zapier for this tutorial, but you can do this with Make or any other automation platforms.

> Don't need Netlify Forms itself? You can skip the automation and [send the form to Oopspam directly](#without-zapier-send-the-form-to-oopspam-directly).

If you wish to skip the steps below, use [the template](https://zapier.com/apps/email/integrations/netlify/1579593/spam-check-new-netlify-contact-form-submissions-with-oopspam-and-send-outbound-emails) we created for a quick start:

<zapier-zap-templates
  theme="light"
  ids="1579593"
  limit="5"
  presentation="row"
  use-this-zap="show"

> </zapier-zap-templates>

<br>
Zapier will walk you through the configuration for all 4 steps: Netlify -> Spam check with Oopspam -> Filter -> Email by Zapier.

*Filter* should be configured by default. The filter is simple with only one rule: **Continue processing only if spam score is less than 3**.

## Capturing Netlify form submissions

Our goal is to build a simple automation flow where it checks every form submission with Oopspam and sends an email to us.

![Netlify Zapier](/blog/assets/posts/netlify/netlify-zapier.png "Netlify Zapier")

1. First, add Netlify zap to your flow and under *Event*, select *New Form Submission*. Connect your Netlify account so that it can retrieve available forms from your account.
   <img loading="lazy"  src="/blog/assets/posts/netlify/Netlify-Trigger.png" alt="Netlify Trigger on Zapier" />
2. Under *Trigger*, select your *Site* and *Form* and click Continue.
3. In the *Test* step, your last 3 form submissions will be populated. So make sure you have submitted some test form.

## Setting up Oopspam for spam detection

To set up spam filtering in your Zapier flow, follow these steps:

1. Register for an API key on the [Oopspam Dashboard](https://app.oopspam.com/).
2. Add the [Oopspam Zap](https://zapier.com/apps/oopspam/integrations) to your flow
3. Under Oopspam's *Event* select *Check for spam*
4. To connect your Oopspam account, enter the API key when prompted on the *Choose Account* step.
5. Map the necessary form information to Oopspam's fields:

   * **Content**: This is where the form message goes. Usually called **Data Message**.
   * **Sender IP**:  This is where the IP of the form submitter goes. Usually called **Data Ip**.
   * **Email**: This is where the form submitter's email goes. Usually called **Data Email**.
   * **Language Allowlist**: Select any languages you expect to receive form submissions in.
   * **Allow messages only from these countries**: Filter submissions by country.
   * **Block messages from these countries**: Block by country.
6. Test the action. We will use the "score" returned by Oopspam to approve or reject submissions with [Filter Zapier](https://zapier.com/blog/filter-by-zapier-guide/) in the next step.

![Oopspam Zapier setup](/blog/assets/posts/netlify/oopspam-zapier.png "Oopspam Zapier setup")

## Filtering with Filter

The "Filter" app in Zapier sets conditions for your automation flow to continue.

In this case, the condition is that the "Score" (or Spam Score) must be less than 3. This ensures that only emails with a low spam score pass through.

![Filter by Zapier set up](/blog/assets/posts/webflow-contact-form/filter-zapier.gif "Filter by Zapier set up")

### Alternative approach: Storing spam submissions in Airtable

Instead of using the Filter app, you can use the [Paths app](https://zapier.com/features/paths) to take different actions depending on whether the submission is considered spam or not. Here's an example:

* Path A \[Not spam]: If the Score is less than 3, then send an email.
* Path B \[Spam]: If the Score is greater than 2, then create a record in Airtable to store the spam submission for later review.

This alternative approach stores all spam submissions in Airtable for future analysis. You can use another platform such as Google Sheets if you prefer.

> It's important to note that scores of 3 or higher should be considered spam, while scores below 3 should be considered non-spam.

![Paths by Zapier set up](/blog/assets/posts/netlify/paths-zapier.png "Paths by Zapier set up")

## Send an email to yourself with Email by Zapier

The final step is to set up the **Send Outbound Email** to notify yourself of new submissions. Depending on your use case, you could also use Slack or another type of notification.

![Send Email by Zapier set up](/blog/assets/posts/netlify/sendemail-zapier.png "Send Email by Zapier set up")

To send the email, you will need to map the required fields to the data from the Netlify contact form submissions. The required fields are:

* **To**: Your email address (up to 5 emails can be added).
* **Subject**: The name of the form.
* **Body**: The email body can be in HTML or plain text. In the example, the data points (email, name, message fields) are separated by line breaks using the <p> HTML tag.
* **Reply To** (optional): This field is not required, but it makes responding to emails more convenient. The sender's email can be added here so that you can simply click the "Reply" button in your email client if you wish to respond to the submission.

Once you have the email set up, test it to see if you receive the first submission. You can also use other email services like Postmark or Mailgun instead of Email by Zapier.

## Configure form submission notifications in Netlify

By default, Netlify sends an email for each verified submission. We need to disable this as we are already sending an email notification to ourselves in our automation. In your website settings on Netlify, go to *Site Configuration -> Notifications -> Emails and Webhooks*, under *Form Submission Notifications*, delete the email notifications.

![Form submission notifications in Netlify](/blog/assets/posts/netlify/netlify-setting.png "Form submission notifications in Netlify")

For websites using embedded contact or lead forms, you can also[ add spam protection to embedded forms using Oopspam and Zapier](https://www.oopspam.com/blog/add-spam-protection-to-embedded-forms-using-oopspam-and-zapier) to reduce spam automatically.

## Without Zapier: send the form to Oopspam directly

The workflow above keeps Netlify Forms in place. If all you need is clean submissions in your inbox, an [Oopspam form endpoint](https://www.oopspam.com/form-endpoint) can replace both Netlify Forms and the automation. Your website stays on Netlify.

1. Create an endpoint in your Oopspam dashboard and add the email addresses that should get submissions. Then copy its action URL.

   ![The action URL with a copy button in the list of form endpoints](/blog/assets/posts/form-endpoint-action-url.webp "The action URL with a copy button in the list of form endpoints")

2. Remove the `netlify` or `data-netlify="true"` attribute from your form, so Netlify no longer handles it.
3. Set the endpoint's URL as the form's `action`:

```html
<form action="https://api.oopspam.com/v1/forms/YOUR_TOKEN" method="POST">
  <input type="text" name="name">
  <input type="email" name="email">
  <textarea name="message"></textarea>
  <button type="submit">Send</button>
</form>
```

Spam is dropped, and real submissions are sent to you by email or webhook.

![A real submission delivered by email from an Oopspam form endpoint](/blog/assets/posts/form-endpoint-email.webp "A real submission delivered by email from an Oopspam form endpoint")

New submissions no longer show up in Netlify, so turn on logging for the endpoint if you want to see them in your Oopspam dashboard.

Keep Netlify Forms if your form has file uploads, as form endpoints accept text fields only. They are included in paid plans, starting with Starter.

## Final thoughts

This was a basic workflow for filtering spam in your Netlify forms using Zapier and Oopspam. You can also use other platforms to automate this process. You can also add additional steps and conditions to make it more complex, such as sending an automated email response to the visitor confirming successful submission.
