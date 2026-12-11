# Privacy policy

_Updated: 11 December 2026_

This app records workouts, body measurements and nutrition. This page explains in plain words what data it keeps, where it goes and how to delete it. It describes only what the app actually does.

## Who is responsible for your data

Data controller: Kiryl Kudlach, a private person, an independent developer in Poland.

You can reach me at kudlachkiryl@gmail.com.

## In short

- Without an account, everything stays on your device.
- With an account, workouts, measurements, progress photos and food diary sync to a server in the EU.
- AI features send your request to Groq (USA). Your name, e-mail and photos are not sent.
- No ads, analytics, crash reporting or tracking. Your data is not sold.
- You can delete your account and all data inside the app.

## What stays on your device only

This data is never synced and never leaves your phone:

- app preferences;
- AI chat history (except a reply you report, see "AI features") and your AI consents;
- sex and birth date;
- step goal;
- auto-backup settings (Settings → Auto backup);
- the Open Food Facts product cache;
- onboarding flags.

In guest mode (no account) everything stays on the device. The only things that leave it are AI and Open Food Facts requests that you start yourself; AI needs an account.

## Account

You can sign in with e-mail and password, or with Google, Facebook, VK ID or Yandex ID (only the buttons shown in the app are available). Sign-in is handled by Supabase, which stores your e-mail and, if you use one of these services, the basic profile data it shares (name, e-mail, profile picture link, account identifier). Sign-in e-mails (address confirmation, password reset) are sent to your address for this purpose only, through the e-mail service Resend (Resend, Inc., USA). Resend receives your e-mail address and the e-mail text and keeps sending logs for up to 30 days.

The session token is stored on your device.

## Sync with the server

When you are signed in, the server receives:

- workouts and your own exercises;
- plans and programs;
- body measurements;
- food diary, your own foods and nutrition settings.

Sync is done by PowerSync, and data is stored in Supabase (Postgres), region: EU, Frankfurt. PowerSync region: EU, Ireland.

Row-level security means each user sees only their own rows. Guest data on the device is uploaded the first time you sign in.

## Progress photos

The app reads only the photos you pick yourself.

When you are signed in, photos go to a private Supabase Storage bucket, in a folder just for your user. Without an account they stay on the device.

## Health data and your consent

Weight, body measurements, progress photos, workouts and the food diary count as health data. The law (GDPR, Art. 9(2)(a)) requires your explicit consent to store them.

Before you sign up or sign in, you tick a checkbox saying you agree that this data is stored on the server for sync. Without it you cannot sign in, but guest mode works fully.

You can withdraw consent at any time: sign out and delete your account (Settings → Account). The data on the server is erased.

## AI features

AI means the "AI coach", the "AI dietitian", and AI in the exercise library (the "Not it? Ask AI" action: search and exercise draft). They work only when you are signed in.

Your request goes through our Supabase Edge Function to Groq (USA). What is sent:

- your message or search query (search is limited to 200 characters);
- the last few turns of the chat.

On by default, after you consent to AI, this is also sent (you can turn it off at the top of the chat or in Settings → AI):

- for the coach, while "Use my history" is on: a summary of the last 8 weeks of training (exercises, best weights, number of workouts);
- for the dietitian, while "Use my food diary" is on: your goal and 7-day calorie and macro totals, without the list of foods.

Only if you turn on "Use my body details" yourself: height, weight, sex and age.

Do not type personal details you do not want to share into the chat: the text of your message is sent as written.

If you tap "Report reply" under an AI answer and confirm, the text of that answer, the chat type (coach or dietitian) and your user ID are saved on our server (Supabase, EU, Frankfurt) so the developer can review offensive answers and improve the app. Your question is not included. Reports are deleted with your account.

Never sent: your name, e-mail, user ID, photos or other measurements.

Groq has Zero Data Retention switched on: requests are not stored and not used for training.

The server keeps only a daily usage counter (user ID, day, kind, count) to enforce limits. It is deleted with your account.

AI answers are not medical advice.

## Food search (Open Food Facts)

Only when you tap search or scan a barcode, the search text or barcode and your device IP address are sent to openfoodfacts.org. It is an open database of food products built by volunteers.

Products you look up are cached on your device.

## Steps and Health Connect

On Android the app can read your step count from Health Connect (permissions READ_STEPS and READ_HEALTH_DATA_HISTORY), read-only.

Steps are only shown on screen. They are not stored in the app database, not sent anywhere and not used by AI.

You can turn access off in Health Connect.

## Camera

The camera is used only to scan barcodes. No images are saved.

## Notifications

Notifications are local only: your device creates them. No push tokens are used.

## Export and backups

You can export your data as JSON or CSV through the system share sheet (Settings → Export and import). On Android you can turn on auto-backup into a folder you choose.

These files go wherever you send them. After that you are responsible for them.

## No tracking

The app has no analytics, crash reporting, ads or tracking. Your data is not sold.

## How long data is kept

Data on the server is kept until you delete it or your account.

AI usage counters and AI reply reports are kept until the account is deleted.

The server providers keep short technical logs (time of request, errors) for a limited time set by the provider.

Data on the device stays until you delete it or the app.

## Deleting your account and data

In the app: Settings → Account → "Delete account and all data". This deletes:

- your account;
- all synced data, photos and AI reply reports on the server;
- personal data on the device (sex, birth date, AI chats and consents, step goal, auto-backup settings, your consent to server storage);
- progress-photo files and the food search cache on the device.

Files you exported or saved with auto-backup outside the app are not deleted: you remove them yourself.

Before deleting, you can save your data: Settings → Export and import. Deletion cannot be undone.

## Your rights

You have the right to:

- access your data and get a copy;
- correct it;
- have it deleted;
- restrict or object to processing;
- withdraw consent at any time;
- complain to the Polish data protection authority: Prezes Urzędu Ochrony Danych Osobowych (UODO).

Much of this you can do inside the app. For the rest, write to kudlachkiryl@gmail.com.

## Age

You must be at least 16 to use the app. If you are younger, please do not create an account.

## Transfers to the USA

If you choose sign-in with Google, Facebook (Meta), VK ID (VK, Russia) or Yandex ID (Yandex, Russia), that service confirms your identity under its own privacy policy, and Supabase receives your e-mail and basic profile data. The app sends those services nothing else.

Sign-in e-mails are sent through Resend (USA): it receives your e-mail address and the e-mail text, under its own data processing terms.

Data for AI features is sent to Groq in the USA. The transfer relies on the provider's data processing terms (standard contractual clauses).

Supabase data is stored in the EU (Frankfurt). PowerSync region: EU, Ireland.

## Changes to this policy

If the app starts handling data differently, I will update this text and the date at the top. The current version is always under Settings → Privacy.

## Contact

For questions about your data, write to kudlachkiryl@gmail.com.

Controller: Kiryl Kudlach.
