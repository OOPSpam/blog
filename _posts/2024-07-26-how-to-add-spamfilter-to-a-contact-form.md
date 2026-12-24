---
layout: post
title:  "How to add a powerful spam filter to your contact form"
date: 2019-07-25
last_modified_at: 2026-12-24
author: onar
hub: wordpress-forms
image: /assets/howtoaddspamfilter.png
tags: [WordPress, contact_form, java, honeypot, spam, oopspam]


description: "Learn how to easily add spam protection to any contact form with email, IP and country restrictions."
 
---
<center><img loading="lazy"  width="512" alt="A contact form illustration" src="/blog/assets/howtoaddspamfilter.png"></center>
<br/>

> This is a blog post on [how to integrate a spam filter](https://www.oopspam.com/blog/how-to-filter-spam) with non-WordPress websites. If you are WordPress user check out [our WordPress plugin](https://wordpress.org/plugins/oopspam-anti-spam/).

> ✨ Are you building a contact form in PHP? Check out [How to build a complete contact form with PHP and HTML](https://www.oopspam.com/blog/contact-form-with-PHP) post.

{% include toc.md %}

## Why should you add a spam filter to your contact form?

If you have a contact form then you already know the amount of spam one can get daily. Usually, bots scan websites looking for a contact form or a comment section on a website to fill and submit. As a result, the website gets so much spam from a different source with a different context. These spam bots are not only fill contact forms and comment sections but also save your website in their database for future use.
<center><blockquote class="twitter-tweet"><p lang="en" dir="ltr">Fun fact! There is a company with a database containing 25M websites. They fill up contact forms, solve the CAPTCHA for you and send 3.5M messages for $49. This is exactly what 

<a href="https://twitter.com/oopspamapi?ref_src=twsrc%5Etfw">@oopspamapi</a> fights against.</p>&mdash; 🐾 Onar (@OnarAlili) <a href="https://twitter.com/OnarAlili/status/1147141090023284736?ref_src=twsrc%5Etfw">July 5, 2019</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script> </center>

Besides all this madness, bots are improving and [overcoming spam prevention techniques](https://www.oopspam.com/blog/bypassing-captcha). The honeypot technique is obsolete for this reason. Another example would be reCAPTCHA by Google, Google itself stated that reCAPTCHA v2 can be bypassed by their own AI tools. Later Google announced reCAPTCHA v3 which introduced an extra layer on top of the v2 by making it invisible. Google claims V3 is more powerful in terms of accuracy and user-friendliness. However, there are several major problems with it. 

- Spammers are not always bots, there are CAPTCHA solving services (captcha farms) like 2Captcha and many others that solves reCAPTCHA for as low as 0.20 cent per captcha.
- [Performance issues](/blog/recaptcha-performance-analyses) (loading extra JavaScript files)
- Privacy issues (tracking user's behavior)

So, it makes sense not to rely on user behavior (reCAPTCHA) or on the chance that the bot is too dumb to figure which field is hidden (honeypot). 

[Oopspam API](https://www.oopspam.com/) is an alternative to above solutions. It built with privacy in mind. It is accurate and accessible as it stays in your backend and flags messages silently.

There are two ways to add Oopspam to a form you built yourself:

- **Form endpoint**: no backend code. Oopspam receives the form, filters it and sends you the real submissions.
- **API**: your backend receives the form and asks Oopspam for a spam score.

## Without a backend: use a form endpoint

If your website is static, or you don't want to write server code, point your form at an [Oopspam form endpoint](https://www.oopspam.com/form-endpoint):

1. Create an endpoint in your Oopspam dashboard and add the email addresses that should get submissions.

   ![Adding the email addresses that get submissions from an Oopspam form endpoint](/blog/assets/posts/form-endpoint-notifications.webp "Adding the email addresses that get submissions from an Oopspam form endpoint")

2. Copy its URL and set it as your form's ```action```. Keep your own field names.

   ![The action URL with a copy button in the list of form endpoints](/blog/assets/posts/form-endpoint-action-url.webp "The action URL with a copy button in the list of form endpoints")

```html
<form action="https://api.oopspam.com/v1/forms/YOUR_TOKEN" method="POST">
    <input type="text" name="name" placeholder="Name">
    <input type="email" name="email" placeholder="Email address">
    <textarea name="message" placeholder="Message"></textarea>
    <input type="submit" value="Submit">
</form>
```

Spam is dropped, and real submissions arrive by email or webhook. You can also block countries, languages and VPNs for each form.

![Spam rules for an Oopspam form endpoint](/blog/assets/posts/form-endpoint-spam-rules.webp "Spam rules for an Oopspam form endpoint")

Form endpoints are included in paid plans, starting with Starter.

If you need file uploads, or want to decide in your own code what happens to each message, use the API instead.

## How to integrate a contact form with Oopspam API

Let's assume we run a digital agency website in English and your target market is in the US. You got a contact form in your homepage:

```html
<form action="/send" method="post">
        <div class="fields">
            <input type="text" name="name" id="input-name" placeholder="Name">
            <input type="email" name="email" id="input-email" placeholder="Email address">
            <input type="text" name="subject" id="input-subject" placeholder="Subject">
            <textarea name="message" type="text" id="input-message" placeholder="Message"></textarea>
        </div>
    <input type="submit" value="Submit" id="input-submit" class="button-primary">
    </form>
```

As you may already know, once the _submit_ button is clicked the ```form``` element collects the value of all fields within the form tag and post them to the path assigned in ```action```. With the API, you need backend code to receive these values and handle them (e.g send email, spam check). This is where we have to write our spam filter API to check for spam.
Besides contact form field values, we have to get the user's IP, this is important because it allows us to check IP against multiple blacklisted IPs via the spam filter.

Handling contact form submissions in the server is different in various languages, however, the concept is similar. Here is how it may look like for you:

1. A user fills and submits a contact form message
2. The user gets Success message no matter what (spam or not)
3. You receive contact form information in your backend
4. Get the user's IP address
5. Send the user's IP and the contact form message to the Oopspam API
6. The API returns a spam score
7. Forward contact form information to your email or ignore based on the spam score.
8. Done! 💪🏼

We are going to use [Node.js](https://nodejs.org/) with [Nodemailer](https://nodemailer.com/) module (to send emails) for our backend but you can use any programming language you feel comfortable with.

> 🚧 Make sure you get user's IP in the server-side. Don't assign the API to a form field since a spammer (or bot) may alter IP address.

To get started quickly, I'm going to fork [one of the contact form example projects](https://github.com/germancutraro/Contact-Form-nodejs) from GitHub and add Oopspam API integration to it.
As mentioned above, we have to get a user's IP in the server-side. This is done differently in every language.
In Node.js with express framework environment it would be as simple as checking under ```req.ip```.

In PHP like so:

```php
<?php echo $_SERVER['REMOTE_ADDR']; ?>
```

Java:

```java
import javax.servlet.http.HttpServletRequest;

String ipAddress = request.getRemoteAddr();
```

C#:

```csharp
string ipAddress = Request.UserHostAddress;
```

It is usually easy and straightforward.

Once you have the user's IP,  you are ready to make an HTTP request to Oopspam API and forward legit contact form submission to your email. To request Oopspam API, you have to have an API key. You get an API key by registering on [Oopspam Dashboard](https://app.oopspam.com/Identity/Account/Register). 

> 🗂 Check out [the documentation](https://www.oopspam.com/docs) to learn more about the API.

```javascript
unirest.post("https://api.oopspam.com/")
.header("X-Api-Key", "YOUR_API_KEY")
.header("Content-Type", "application/json")
.send({"senderIP":"31.184.238.111","content":"Dear Agent, We are a manufacturing company which specializes in supplying Aluminum Rod with Zinc Alloy Rod to customers worldwide, based in Japan, Asia.We have been unable to follow up payments effectively for transactions with debtor customers in your country due to our distant locations, thus our reason for requesting for your services representation.", "email": "spammer@example.com",
"allowedCountries": ["us"], "allowedLanguages": [ "en"]})
.end(function (result) {
  console.log(result.status, result.headers, result.body);
});
```

As you can see above sample request, the payload contains two parameters:

- The sender IP
- The message (a contact form message)
- The sender email
- Allowed language (English)
- Allowed country (US)

There are other features you can enable, such as blocking temporary emails with ```blockTempEmail```, or blocking countries with ```blockedCountries``` parameters. You can read more about these other features in the [API documentation](https://www.oopspam.com/docs/#spam-detection).

> 🚧 Make sure you change the value of ```X-Api-Key``` from ```YOUR_API_KEY``` to your API key.

In the case of a successful request, you will get a response similar to the following with HTTP status code ```200```:

```json
{
"Score":4
    "Details":{
        "isIPBlocked":true,
        "isEmailBlocked":false
        "isContentSpam":"spam"
        "numberOfSpamWords":1
    }
}
```

Any other type of HTTP status needs to be handled accordingly.

> ℹ️ Flag a content solely based on ```Score``` (aka Spam Score). We recommend assuming Spam Score 3 or higher to be spam.

In the response above, the root field ```Score``` has a value of 4. It is safe to assume that a score equal to 3 or above is spam.  Thus, we are going to have a simple _if statement_ to consider this and do all the email forwarding inside this statement. In the example below we consider ```Score``` that is less than 3 as ham (not spam) and send email, otherwise, ignore the message.

<script src="https://gist.github.com/onaralili/b4d8238f31fff719cb7d845fcba4851b.js"></script>

### Error handling

In this example, if a returned status code anything other than ```200``` then we console out the body of the response. In case you didn't include necessary headers in your requests, for example, an API key then you will get error with status code ```401```  (Unauthorized) with an explanatory ```message``` as the part of response's body. Other possible errors can be :

- An invalid JSON format
- Too many request
- Generic error message

With all cases, you will get a JSON object with an error ```code``` and ```message``` which looks like this:

```json
{
    "code":"5740538",
    "message":"Invalid JSON format. Please verify and resubmit."
}
````

Check out [the documentation](https://www.oopspam.com/docs) to learn in detail about response parameters and much more.
You can also access the example project code on [Github](https://github.com/oopspam/Contact-Form-nodejs).

[Let us know](https://www.oopspam.com/#contact) if you have any questions.
