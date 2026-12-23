---
layout: post
title: "Before You Build Another WordPress Form Plugin: 7 Lessons from 40+ Integrations"
date: 2026-12-11T10:00:00.000+04:00
author: onar
hub: wordpress-forms
image: /blog/assets/posts/meta_form_plugin_lessons.png
description: "Lessons from building 40+ WordPress form builder integrations: the hooks, field data, spam folder and docs every form plugin should have."
tags:
  - wordpress
  - form
---
Over the years, I've built more than 40 integrations between Oopspam (that's us 👋) and WordPress form builders. Some took an afternoon. Others took weeks of workarounds, and a few we had to give up on.

The difference almost never came down to how big or popular the plugin was. It came down to a handful of things in how the form builder handles a submission before it's saved. When those are in place, adding spam protection is simple, for us and for any developer who wants to add their own checks.

This article is for form plugin developers. Here are the seven things I wish every WordPress form builder had.

## **1. A Pre-Submission Hook with Clean Data**

Every form builder needs a hook that runs after a form is submitted but before the entry is saved to the database. This is where a spam check, or any custom validation, belongs. If the hook runs after the entry is saved, the spam is already in the database and the notification emails are already on their way.

The order matters too. By the time this hook runs, the form builder should have done its own work: required fields checked, values validated, and everything sanitized and escaped. The hook should only receive the clean data the visitor submitted, nothing raw and nothing half-processed.

Keep the hook's job narrow. It's there for custom validation: look at the submission and decide whether it can go through. It shouldn't be the place where the plugin itself still cleans up values, because then every integration has to guess what's safe to use.

Many form builders don't have a hook like this at all. Some only offer a hook after the entry is saved, which is too late to stop anything. Others offer one before validation, so we get raw input and have to sanitize it ourselves.

## **2. Every Field with Its ID, Type and Name**

The pre-submission hook should pass every field in the form, and for each one at least its ID, type, name and value, plus the form's own ID. Without the type, an integration can't tell which value is the email address and which is the message, so it ends up guessing from labels like "Your email" or "Comments", which break as soon as someone renames a field or builds a form in another language.

I've seen form builders leave out the type completely, or use their own invented names for common fields. Keep it simple and use the standard types: `text`, `email`, `textarea`, `tel`, `url`, `number`, `select`, `checkbox`, `file`. If a field is an email field, call it `email`.

Something like this is all an integration needs:

```php
[
    'form_id' => 12,
    'fields'  => [
        [ 'id' => 'name',    'type' => 'text',     'name' => 'Your name', 'value' => 'Jane Doe' ],
        [ 'id' => 'email',   'type' => 'email',    'name' => 'Email',     'value' => 'jane@example.com' ],
        [ 'id' => 'message', 'type' => 'textarea', 'name' => 'Message',   'value' => 'Hi, I have a question about...' ],
    ],
]
```

Field IDs need some care too. They should be unique within the form and stay the same when the form is edited, so users can target a specific field in their own code. In Gravity Forms, for example, the parts of a Name field come through with IDs like `1.2` and `1.3`. They work, but you can't tell what they are without opening the form. A plain unique number or a readable key per field makes it much easier for users to pick the field they want to check.

## **3. A Spam Folder Next to the Inbox**

At a minimum, every form builder should have three places for entries: the inbox, spam and trash. Most have an inbox, some have trash, but only a few have a spam folder.

Without one, a spam filter has two bad choices. It can block the submission and throw it away, or it can keep its own copy of blocked entries somewhere outside the form builder. We do the second in our WordPress plugin, but it means users check two places, and the spam entry doesn't look like a normal entry anymore.

With a spam folder in the form builder itself, blocked entries go right next to the real ones, in the same format, with the same fields. If one turns out to be a false positive, the user moves it back to the inbox and nothing is lost.

That includes file attachments. A spam entry should keep its uploaded files just like a normal entry. If a real customer's message with an attached invoice gets flagged by mistake, moving it back to the inbox should bring the attachment with it.

## **4. A Way to Move Entries in Code**

A spam folder only helps integrations if they can use it. Every form builder should offer a function or API to move an entry between all three places, in every direction:

- Inbox to spam, and spam to inbox
- Spam to trash, and trash to spam
- Inbox to trash, and trash to inbox

This is what lets a spam filter do more than block. When a user reports an entry as "not spam", the integration can move it back to the inbox in their form builder. When they report spam that got through, it can move the entry to the spam folder.

Moving an entry should also be able to run what would have run on a normal submission. When a false positive goes back to the inbox, the user usually wants the notification email to go out, and any other actions, like a CRM sync, to run as if the entry had arrived normally. A simple option on the function, such as "send notifications", covers it.

Even among form builders that do have a spam folder, most only let users move entries by hand in the admin. Without a way to do it in code, the spam folder is a dead end for integrations.

## **5. Custom Error Messages**

When the pre-submission hook rejects an entry, the visitor needs to see why. Every form builder should let the hook return a custom error message and show it on the form.

The basic version is a form-level error: one message at the top of the form, like "Your message couldn't be sent. Please contact us at hello@example.com." That should always be possible from the pre-submission hook.

Better still, give developers a choice of where it appears:

- At the top of the form, as a general error
- Under a specific field, as a validation error, for example "Please use a business email address" under the email field
- Wherever the form builder shows its own messages, if it has a setting for that

Some form builders only let the hook return true or false. The submission is blocked, but the visitor sees a generic error or nothing at all, and a real person who got flagged by mistake has no idea what to do next.

## **6. A Developer License for Local Integration Work**

Most form builders with spam protection worth integrating are premium plugins, or have their submission features in a paid version. To build an integration, we need that paid version. Across dozens of integrations, buying a full license for each one adds up quickly, and we only ever use it on local sites.

We don't need a license for a live website. We use it to build the integration, test that it still works after every update of the form builder, and record videos and write tutorials that show both plugins working together.

That last part helps the form builder as much as it helps us. Every integration, tutorial and video is more content about their plugin, written for their users. A free developer license limited to local and staging sites costs them very little and makes that work much easier.

## **7. Documentation for Every Hook**

A hook nobody knows about doesn't help anyone. Every hook, and especially the custom validation and submission hooks, should be documented: when it runs, what it receives, what it can return, and a short example.

Too often, the only documentation is the plugin's code. With a free version, that means digging through the code base to find which hooks exist and what data they pass. With a pro-only plugin, it's worse: there's no way to know what's available until you buy it, and it may turn out the hook you need isn't there.

A single public page listing the hooks, including the ones only in the pro version, saves integration developers hours. It also tells them before they start whether an integration is possible at all.

## **Final Thoughts**

None of this is hard to build, and none of it is only for spam protection. A clean pre-submission hook, complete field data, a spam folder, a way to move entries, a proper error message, a developer license and good documentation make a form builder easier to extend for anyone: CRMs, email tools, custom validation or a developer's own code.

Many form builders get a lot of this right, and Gravity Forms and WS Form are two of the best we've worked with. Still, in my experience, most form builders are missing at least one of these. Many don't have a pre-submission hook for custom validation, most don't have a spam folder, and the few that do rarely let you move entries in code.

If you build a form plugin, here's a quick checklist:

- A hook that runs before the entry is saved, with validated and escaped data
- Every field passed with its ID, type, name and value, using standard field types
- Unique, stable field IDs that users can target
- Inbox, spam and trash folders, with attachments kept on spam entries
- A function to move entries between all three, with an option to send notifications
- A way to return a custom error message, at the top of the form or under a field
- A free developer license for local and staging sites, for integration partners
- Public documentation for every hook, including those in the pro version

If you're working on any of these and want to talk through it, reach out. We're always happy to help make an integration work.

## Related guides

- [8 Best WordPress Form Plugins in 2026](https://www.oopspam.com/blog/best-wordpress-form-builder-plugins)
- [5 Ways To Prevent Spam On WS Form](https://www.oopspam.com/blog/spam-protection-for-wsform)
