# Privacy policy

_Updated: 19 December 2026_

Silovo is an app for logging workouts, body measurements and nutrition. This policy explains what information we collect, why we need it, who we share it with and how you can control it.

## The short version

- Without an account, all your data stays on your device.
- With an account, workouts, measurements, progress photos and food diary sync to a server in the EU.
- AI features send your request to servers in the USA. Your name, e-mail and progress photos are not sent. A food photo is sent only when you ask AI to recognize a dish.
- The app has no ads and no analytics. If the app crashes, a technical error report goes to Sentry in the EU; you can turn this off in Settings → About. We do not sell your data.
- You can delete your account and all data right in the app.

## Who we are

Silovo is made by Kiryl Kudlach, an independent developer based in Poland. In this policy, “we” means him. He is the controller of your data and is responsible for it as a private person.

You can write to us at kudlachkiryl@gmail.com.

## What stays only on your phone

This information is never synced and never leaves your phone:

- app settings;
- your AI chat history and AI consents (except a reply you report, see the AI section);
- step and water goals;
- auto-backup settings;
- the Open Food Facts product cache;
- marks for the onboarding and tips you have seen.

Without an account, everything stays on the device. The only requests that leave it are the ones you start yourself: Open Food Facts searches and AI requests (AI needs an account).

## How the web version works

Silovo also works in a browser at app.gettreno.com. The pages of the web version are delivered by Cloudflare (Cloudflare, Inc., USA). Like any website host, Cloudflare sees your IP address and browser details when the pages load. It does not receive your workouts or other app data: with an account, those go to Supabase and PowerSync, as for the phone app.

In the browser, the app keeps your data in the browser’s storage on that device, just as the phone app keeps it on the phone. Clearing this site’s data in the browser deletes it there; with an account, synced data stays on the server.

Step count from Health Connect is not available in the browser.

## What we need for your account

You can create an account with an e-mail and password, or sign in with Google, Facebook, VK ID or Yandex ID. The app shows only the options available right now.

Sign-in runs on Supabase. It stores your e-mail and, if you sign in with another service, the profile details that service shares: name, e-mail, a link to your profile picture and an account ID. Your name and picture appear on the account screen. The picture loads from the servers of the service you signed in with.

We send address confirmation and password reset e-mails through the e-mail service Resend (Resend, Inc., USA). Resend receives your e-mail address and the message text and keeps a sending log for up to 30 days. We send no other e-mails.

Your session token is stored on your device.

## What we store on the server

When you sign in, the server receives:

- workouts and your own exercises;
- plans and programs;
- body measurements, sex and date of birth;
- your food diary (including the water you drink), your own foods and nutrition settings.

Sync runs on PowerSync (EU region, Ireland). Data is stored in Supabase (Postgres, EU region, Frankfurt).

The database shows each user only their own records. Data you created without an account is uploaded the first time you sign in.

## How we handle progress photos

The app can only access the photos you pick yourself.

With an account, photos are uploaded to private Supabase Storage, in a folder of your own. Without an account, they stay on the device.

## Why we ask for consent to health data

Weight, body measurements, progress photos, workouts and your food diary count as health data. To store them on the server, we need your explicit consent (GDPR, Art. 9(2)(a)).

When you sign up or sign in, you tick a box to agree that this data is stored on the server for sync. You cannot sign in without it, but the app works fully without an account.

You can withdraw your consent at any time. Delete your account in Settings → Account, and the data on the server is erased.

Withdrawing consent does not make the processing done before it unlawful.

## How AI features work

AI is in four places: “AI coach”, “AI dietitian”, the exercise library (the “Not it? Ask AI” action finds an exercise or suggests a draft of a new one) and the “Photo” button in the food diary. These features work only when you are signed in.

Your request goes through our Supabase Edge function to an AI service on servers in the USA. We send:

- your message or search query (up to 200 characters in search);
- a few recent messages of the chat.

Once you agree to AI, a summary is also sent by default. You can turn it off at the top of the chat or in Settings → AI:

- to the coach, while “Use my history” is on: workouts from the last 8 weeks (exercises, best weights, number of workouts);
- to the dietitian, while “Use my food diary” is on: your goal and calorie and macro totals for 7 days, without the list of foods.

Height, weight, sex and age are sent only if you turn on “Use my body details” yourself.

The “Photo” button sends a picture of your meal, made smaller on your phone. AI finds the foods in it and estimates grams, calories and macros; you check the result before anything is saved. We do not keep the picture on our server or in logs. Photos need the same consent as the AI dietitian. Don’t photograph people or documents.

We never send your name, e-mail, user ID, progress photos or other measurements. Your message is sent as written, so don’t type anything you don’t want to share.

You can withdraw your AI consent in Settings → AI. After that, no more requests or food photos go to the coach, the dietitian or the photo recognition.

The AI service runs in zero data retention mode: requests are not stored and not used for training.

If you tap “Report reply” under an AI reply and confirm, we keep the text of that reply, the chat type and your user ID on our server (Supabase, EU, Frankfurt). We use them to review offensive replies. Your question is not sent.

For daily limits, the server keeps a request counter: user ID, day, request type and count. Reports and the counter are deleted with your account.

AI replies are not medical advice.

## How food search works

When you search for a food or scan a barcode, the search text or barcode and your device’s IP address are sent to openfoodfacts.org. Open Food Facts is an open food database built by volunteers. Nothing is sent there unless you start it.

Foods you find are cached on the device.

## How we use steps from Health Connect

On Android, the app can read your step count from Health Connect. It asks for read access only (READ_STEPS and READ_HEALTH_DATA_HISTORY).

Steps are only shown on screen. We do not store them in the database, send them anywhere or share them with AI.

You can turn off access in Health Connect settings.

## Why the app uses the camera

The camera is used to scan barcodes and, when you tap the “Photo” button, to photograph a meal for recognition. The app does not save these pictures.

## Which notifications the app sends

All notifications are created by your device: workout reminders, rest timer alerts and backup reminders. We do not use push tokens.

## What happens to exported files

You can export your data to JSON or CSV through the system Share menu (Settings → Export and import). On Android, you can turn on auto-backup to a folder you choose.

Files go wherever you send them. From then on, you are responsible for them.

## What we don’t do

The app has no ads, analytics or tracking. We do not sell your data or share it with advertisers.

Crash reports. If the app crashes or hits an error, it sends a technical report to Sentry so we can fix it. The report contains the error and the place in the code where it happened, the app version, the device model and system version, and the screens opened just before the error. It does not contain your name, e-mail, account ID, workouts, measurements, diary, photos or screenshots. Your IP address is used to deliver the report but is not stored. You can turn reports off in Settings → About → “Send crash reports”.

## Our legal basis for using your data

- Account, sign-in, sign-in e-mails, sync, food search and AI exercise search: the app needs this to do what you ask (performance of a contract, GDPR Art. 6(1)(b)).
- Health data on the server: your explicit consent (Art. 9(2)(a)), see the section on health data.
- AI coach, AI dietitian and food photo recognition: your consent, which the app asks for before your first message (Art. 6(1)(a)). The workout or diary summary and your body details are health data, so this is also your explicit consent to send them to the AI service (Art. 9(2)(a)).
- Crash reports: our legitimate interest in finding and fixing errors in the app (Art. 6(1)(f)); you can object at any time by turning them off in Settings → About.
- Reports on AI replies and the request counter: our legitimate interest in protecting the service from abuse and reviewing harmful replies (Art. 6(1)(f)).

You do not have to give us any data. Without an account or consents the app still works; only sync and AI are unavailable.

## Who we share data with, and where

Supabase stores data in the EU (Frankfurt), and PowerSync runs in the EU (Ireland). Crash reports are stored by Sentry (Functional Software, Inc., USA) in its EU region (Germany); Sentry’s data processing terms include the EU standard contractual clauses.

If you sign in with Google, Facebook (Meta), VK ID (VK, Russia) or Yandex ID (Yandex, Russia), that service confirms who you are under its own privacy policy, and Supabase receives your e-mail and profile details. We share nothing else with these services.

Some data is processed in the USA:

- the pages of the web version are delivered by Cloudflare. It sees your IP address and browser details when the pages load and processes them under its data processing terms, which rely on the EU-U.S. Data Privacy Framework and the EU standard contractual clauses;
- sign-in e-mails are sent by Resend. It receives your e-mail address and the message text and processes them under its data processing terms, which include the EU standard contractual clauses;
- AI requests are processed by an AI service on servers in the USA. The transfer relies on the standard contractual clauses in the provider’s data processing terms.

You can ask for a copy of these clauses at kudlachkiryl@gmail.com.

## How long we keep data

Data on the server is kept while your account exists or until you delete it.

AI request counters and AI reply reports are kept until the account is deleted.

Crash reports are deleted automatically after 30 days.

Our server providers keep short technical logs (request time, errors) for a period they set themselves.

Data on the device stays until you delete it or the app.

## How to delete your account and data

Open Settings → Account and tap “Delete account and all data”. This deletes:

- your account;
- all synced data, photos and AI reply reports on the server;
- personal data on the device (AI chats and consents, step and water goals, auto-backup settings, your consent to server storage);
- progress photo files and the food search cache on the device.

Files you exported or saved with auto-backup outside the app are not deleted. You remove them yourself.

Before deleting, you can save your data in Settings → Export and import. Deletion cannot be undone.

## Your rights

You can:

- access your data and get a copy;
- correct it;
- ask us to delete it;
- get your data in a machine-readable format (Settings → Export and import, JSON or CSV);
- restrict or object to processing;
- withdraw consent at any time;
- complain to the Polish data protection authority: Prezes Urzędu Ochrony Danych Osobowych (UODO).

You can do much of this right in the app. For anything else, write to us at kudlachkiryl@gmail.com.

## Minimum age

Silovo is for people aged 16 and over. If you are under 16, do not create an account.

## How we tell you about changes

If we start handling data differently, we will update this policy and the date at the top. The current version is always in Settings → Privacy.

## How to contact us

If you have questions about this policy or your data, write to kudlachkiryl@gmail.com.

Data controller: Kiryl Kudlach.
