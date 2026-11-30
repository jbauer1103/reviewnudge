# ReviewWhistle

## Who I'm working with
Jeff is a first-time app builder (has only made a few Lovable websites). Explain things in plain English and keep explanations short.

## What ReviewWhistle is
The app was called ReviewNudge until 2026-10-22, when Jeff renamed it (a company called ReviewNudger already exists) and bought the domain reviewwhistle.com. Behind-the-scenes names still say reviewnudge on purpose: the GitHub repo, the Expo slug and project, the app link scheme `reviewnudge://` (allowed in Supabase redirect URLs), the npm package name and https://reviewnudge.expo.app. Changing those would break log in links and hosting, so only change them together and on purpose.
A simple app for small service businesses in Canada and the US (cleaners, plumbers, HVAC, auto detailers, dog groomers). After a job, the owner picks the customer and taps one button. The app opens their phone's own Messages app with a friendly, pre-written text containing their Google review link, and the owner hits send. The app logs the request, sends one follow-up email 48 hours later if the customer has an email, and shows a dashboard of requests sent and Google reviews gained. Price: CA$13.99/month in Canada, US$9.99/month in the US (Jeff, 2026-11-30; was CA$39 / US$29), paid on our website (not inside the app).

## Tech stack (use exactly this)
- Expo (React Native) with Expo Router and TypeScript. Expo SDK 57. SDK 58 is out, but the App Store / Google Play Expo Go only runs SDK 57 until Expo ships the new Expo Go. Upgrade to 58 only after that, and ask Jeff first.
- expo-sms to open the Messages app pre-filled (the owner sends it, so we do NOT send automated texts in the MVP)
- expo-contacts to pick customers from the phone
- Supabase for the database, login (email magic link) and scheduled server functions
- Resend for email
- Google Places API (called only from a Supabase server function) to look up the business and its public review count
- Stripe for billing, handled on the web via webhooks

## Rules for how we work
1. Build in small steps. One screen or feature at a time. After each step, stop, tell Jeff how to test it on his phone, and wait for him to confirm before moving on.
2. Explain every change in plain English, as if Jeff is not a developer. Keep explanations short.
3. Never put secret keys in the app code. Secrets go in Supabase server functions or a .env file that is listed in .gitignore. Tell Jeff exactly where to paste each key.
4. Every database table must have row-level security so a business can only ever see its own data. Tell Jeff how to test this with two accounts.
5. Commit to git after every step that works, with a clear message.
6. Don't add features beyond the MVP list below unless Jeff asks. If something seems missing, suggest it and wait.
7. Ask Jeff before installing new libraries or upgrading versions.
8. Phone numbers use the +1 format (Canada and US). Dates and currency must work for both countries.

## MVP scope (the whole first version)
- Sign up / log in
- Business setup: business name, find our Google listing, editable message template
- Customer list with search (add manually or from phone contacts)
- "Ask for review" flow: pick customer → Messages opens pre-filled → log the request
- Dashboard: requests sent, reviews gained since joining
- A simple web page for the customer: "Leave a Google review" or "Tell us privately what went wrong"
- Follow-up email after 48 hours (scheduled Supabase function + Resend)
- Settings, log out, delete account

## Where the code lives
GitHub repo `jbauer1103/reviewnudge` (private). Jeff runs the app from a clone on his computer and opens it on his phone with Expo Go.

## Project layout
- `src/app/` — screens (every file is a screen). `_layout.tsx` shows the tabs when logged in, the log in screens when not.
  - `sign-in.tsx` = log in with an email magic link, `auth-callback.tsx` = where the email link lands. Links carry `?token_hash=` and log in only when the owner taps "Log me in" (work email scanners like uwo.ca / Microsoft 365 open links and used up one-time links). The Supabase "Magic link or OTP" and "Confirm sign up" templates link to `{{ .RedirectTo }}?token_hash={{ .TokenHash }}&type=email` (was `{{ .ConfirmationURL }}`) and say ReviewWhistle.
  - `(tabs)/_layout.tsx` sets up the tab bar: `(tabs)/index.tsx` = Customers (list and search), `(tabs)/dashboard.tsx` = Dashboard, `(tabs)/settings.tsx` = Settings (with Log out)
- `src/app/customer/[id].tsx` — add a customer (`/customer/new`) or edit/delete one. Phone is required (needed to text them); email is optional.
- `src/app/ask-past.tsx` — "Ask past customers": goes through every customer (with a phone) never asked, opening Messages for one at a time, with Skip. Opened from the button on Customers that shows when 2+ customers haven't been asked. Idea borrowed from Review Harvest's "review reactivation" (2026-10-24).
- `src/app/business-setup.tsx` — Business setup (name, Google review link, review text). Shown after the first log in until a business is saved, and from Settings → Edit business details.
- `src/components/` — reusable pieces. `business-provider.tsx` loads the owner's business. `app-tabs.tsx` is the phone tab bar, `app-tabs.web.tsx` the browser one. `session-provider.tsx` tracks who is logged in and reads the login link.
- `src/lib/supabase.ts` — the Supabase connection. Keys come from `.env` (see `.env.example`), never committed.
- `supabase/functions/find-business/` — server function that searches Google Places by business name (needs the Supabase secret `GOOGLE_PLACES_API_KEY`). Deployed from the Supabase dashboard editor; "Verify JWT with legacy secret" is off because the function checks the login itself.
- `supabase/functions/review-count/` — returns the owner's current Google review count for the Dashboard. Saves it on the business and only asks Google again after 6 hours (Google charges per lookup). Legacy JWT check is off; it checks the login itself.
- `supabase/functions/delete-account/` — deletes the caller's login; the database cascades to their business, customers and review requests. Used by Settings → Delete account (two taps).
- `src/app/r.tsx` — the public customer page at `/r?b=<business id>` (query string so it works on a static host) (no log in): "Leave a Google review" or "Tell us privately". Reads data only through the `get_review_page` and `submit_feedback` database functions; private feedback lands in the `feedback` table and shows on the Dashboard. Review texts link here once `EXPO_PUBLIC_REVIEW_PAGE_URL` is set in .env; until then they link straight to Google.
- `supabase/functions/send-follow-ups/` — emails customers (with an email) one reminder 48 hours after they were asked, through Resend. Needs Supabase secret `RESEND_API_KEY`; optional `RESEND_FROM` and `REVIEW_PAGE_URL`. Runs at :17 every hour from pg_cron (`supabase/migrations/20261021150000_schedule_follow_ups.sql`), called with the publishable key (safe: it only sends what is due, once).
- Billing (Stripe, test mode first): `supabase/functions/create-checkout/` (Subscribe → Stripe payment page; price is created in Stripe automatically on first use: CA$13.99/month, or US$9.99 for US customers (Checkout picks the currency by location), lookup key `monthly_1399cad_999usd`; older prices `monthly_39cad_29usd` (CA$39 / US$29) and `monthly_39` ($39 in both, Jeff's own subscription) stay on subscriptions made with them and are never deleted), `billing-portal/` (Manage billing: card, invoices, cancel), `stripe-webhook/` (Stripe tells us about subscription changes; checks Stripe's signature). Shared Stripe helper in `supabase/functions/_shared/stripe.ts`. Secret: `STRIPE_SECRET_KEY` only. The Stripe webhook creates itself on the first checkout and its signing secret is saved in the private `stripe_settings` table (no access for app users); a `STRIPE_WEBHOOK_SECRET` function secret would override it. Optional `PRODUCT_NAME` (default ReviewWhistle) and `SITE_URL`. The `subscriptions` table is read-only for owners (only the server writes it). 14-day free trial with no card, counted from the business's created_at; trial days carry over when subscribing early. `src/lib/billing.ts` has the plan logic; Settings shows the plan; asking for reviews stops when the trial has ended unpaid. Subscribe / Manage billing buttons show only on the web version and in Expo Go (Apple and Google don't allow linking to outside payment in store apps). Stripe returns people to the public `/billing` page. Delete account cancels the Stripe subscription first.
- `src/app/admin.tsx` — Jeff's Owner dashboard (Settings → Owner dashboard, only shown to admins; also /admin on the web version): signups, trials, paying subscribers, cancellations, review requests across all businesses. Numbers come from the `admin_stats()` database function, which refuses anyone whose login email isn't in the private `admins` table (jbauer7@uwo.ca). Migration `20261022150000_owner_dashboard.sql`, applied in Supabase.
- `src/components/google-listing-search.tsx` — the search box and results on Business setup.
- `supabase/migrations/` — database tables and row-level security, run by hand in the Supabase SQL Editor.
- `scripts/test-login-code.mjs` — testing only: makes a login code for a second test account (needs the secret key in `.env.admin`).
- App store reviewers log in as `appreview@reviewwhistle.com` with a password: typing that email on the sign-in screen shows a password box (nobody else gets one). `scripts/setup-app-review-account.mjs` creates it with sample data (Maple Leaf Cleaning, 7 customers, shown as subscribed) and keeps the password in the gitignored `.env.appreview`. Also used for store screenshots.
- `src/app/unsubscribe.tsx` — public page (`/unsubscribe?t=<token>`) linked at the bottom of follow-up emails; needs a tap (email scanners). Uses the `unsubscribe_email` database function; customers who unsubscribed (`customers.email_unsubscribed_at`) get no follow-ups and show a note on their customer screen. The email footer names the business and its Google address (`businesses.google_address`, saved on Business setup and refreshed by review-count).
- `src/lib/ask-for-review.ts` — opens Messages (expo-sms) with the filled-in review text, then logs a row in `review_requests`. The link is the Google review link for now; later it becomes our customer web page.
- `src/lib/phone.ts` — turns typed phone numbers into +1XXXXXXXXXX and shows them as (416) 555-1234.
- `src/constants/theme.ts` — colors, font, corner roundness (`Radius`) and spacing, matching the website (navy text, brand green `tint`, gold `star`, mint page background). Light only: Jeff chose no dark mode (2026-10-23). The font is Plus Jakarta Sans, bundled as files in `assets/fonts/` (no add-on) and loaded in `_layout.tsx`; `ThemedText` picks the file by fontWeight.
- `src/components/ui.tsx` — shared look: `Logo` (whistle and star, `assets/images/logo.png`), `Screen` (scrolling page), `ScreenHeader` (big title), `Card`, `SectionLabel`, `TextField` (labelled input), `ErrorText`, `Avatar` (initials), `Divider`. `button.tsx` has the button styles (primary, secondary, outline, ghost, danger; `size="small"` for the pill in list rows). `icon.tsx` maps the app's few icons to SF Symbols (iPhone) and Material Symbols (Android, web) through expo-symbols. `back-link.tsx` is the "‹ Back" link.
- `website/` — the marketing site for https://reviewwhistle.com (plain HTML, designed on the Claude Design canvas https://claude.ai/artifact/FHQiLMobszEFoyh8uYsjdR, Option D: whistle logo, industries tabs). Hosted on Netlify site "reviewwhistle" (id 8590feea-58fa-4068-8e52-d9bd168e435f, Jeff's paid team; visitor login protection turned off for this site). Deploy from Jeff's PC: `npx netlify-cli@latest deploy --dir website --prod --site 8590feea-58fa-4068-8e52-d9bd168e435f`. DNS at GoDaddy: A @ → 75.2.60.5, CNAME www → reviewwhistle.netlify.app (GoDaddy asks Jeff for a text code on DNS edits). Buttons go to the web app's sign-in at https://app.reviewwhistle.com/sign-in. Shows the price, 14-day trial, contact email and refund policy because Stripe checks for them.

## Progress
- Session 1: Expo SDK 57 app shell with three placeholder tabs (Customers, Dashboard, Settings).
- Session 2: Supabase connected. Email log in (tap the link, or type the 8-digit code from the email) and log out. The Supabase Magic Link and Confirm signup email templates include `{{ .Token }}`. Links into Expo Go were unreliable in testing, so the code is the dependable path there. In Supabase Auth → URL Configuration, the redirect URLs `exp://**` (Expo Go) and `reviewnudge://**` (real app) are allowed. Supabase sends auth emails through Resend (custom SMTP, sender `onboarding@resend.dev`), so for now emails only go to the Resend account email. Jeff's uwo.ca inbox holds these emails back; the code can be read in Resend → Emails → Preview. Verify a real domain in Resend before launch.
- Session 3: `businesses` (one per owner) and `customers` tables with row-level security, applied in Supabase. Business setup screen. Owners find their Google listing by searching by name (Places API through the find-business function; Jeff chose this over pasting). Picking a listing fills in the review link (https://search.google.com/local/writereview?placeid=...) and saves the review count at that moment in google_review_count_at_start for the Dashboard. Pasting a link still works as a fallback.
- Session 4: Customer list with search (name, phone or email) and add / edit / delete a customer by hand. Add customer also has "Pick from phone contacts" (expo-contacts, phone only; hidden on web).
- Session 5: "Ask for review" button on each customer. `review_requests` table (RLS: owners see and insert their own; no update/delete, the follow-up email function will use the server key). iPhone reports cancel, Android does not, so on Android every tap is logged. Customers show "✓ Asked <date>".
- Session 6: Dashboard with review requests sent (total and this month) and Google reviews gained since joining (latest count minus google_review_count_at_start). Pull down to refresh.
- Session 7: Settings → Delete account (confirm step), tested on a throwaway account.
- Session 8: customer page and private feedback. Published with EAS Hosting at https://reviewnudge.expo.app (Expo project @jbauer1103/reviewnudge); the page is /r?b=<business id> because static hosting does not serve dynamic routes. EXPO_PUBLIC_REVIEW_PAGE_URL in .env and the REVIEW_PAGE_URL function secret point texts and emails at it. Redeploy the web version with: npx expo export -p web && npx eas-cli@latest deploy --prod
- Session 10: front-end redesign (no behavior changes). Design made in Claude Design: https://claude.ai/artifact/FmExDPmZ4BtFaaw4GLr4kT. Off-white page, white cards, big bold titles, green hero card for reviews gained, text-bubble preview of the review message.
- Session 9: 48-hour follow-up email deployed, scheduled hourly, RESEND_API_KEY saved, test email to Jeff worked. Jeff has no domain yet (2026-10-21): until one is verified in Resend, follow-ups only reach jbauer7@uwo.ca.
- 2026-10-22: renamed to ReviewWhistle; Jeff bought reviewwhistle.com and verified it in Resend. Follow-ups (RESEND_FROM secret = `ReviewWhistle <jeff@reviewwhistle.com>`) and login emails (Supabase SMTP sender jeff@reviewwhistle.com, name ReviewWhistle) now send from it, so they can reach any inbox. Replies go to Jeff's jeff@reviewwhistle.com mailbox.
- Session 11 (2026-10-22): Stripe billing code, database table and functions deployed to Supabase. Jeff uses a separate ReviewWhistle account under his existing Stripe login. App renamed ReviewWhistle (reviewwhistle.com).
- 2026-10-23: web app also served at https://app.reviewwhistle.com (EAS Hosting custom domain; Expo account jbauer1103 on a paid plan). GoDaddy records: TXT _cf-custom-hostname.app, CNAME _acme-challenge.app, CNAME app → origin.expo.app. reviewnudge.expo.app keeps working for links already sent. Twilio texting is on hold (Jeff, 2026-10-23) until paying customers ask for it.
- 2026-10-23: app restyled to match the website (whistle logo, Plus Jakarta Sans font, website colors, always light). App icons, splash and favicon are the whistle logo too.
- 2026-10-24: Stripe switched to live mode. STRIPE_SECRET_KEY is a live key ("Full access, except sensitive operations") that Jeff created; the live webhook set itself up on his first real checkout. Jeff's own business has a live trialing subscription. Stripe sends receipts, refund, trial-ending (7 days), expiring-card and failed-payment emails; card updates go to a Stripe-hosted page. Checkout shows the whistle logo and brand colours. Stripe public details: support email jeff@reviewwhistle.com, privacy and terms URLs. The Stripe account belongs to Bauer Eco Management Solution Ltd. (North Vancouver, BC); always use dashboard URLs with acct_1UTSjYKI11TAJsH9, because Jeff's login has other Stripe accounts too.
- 2026-10-24: privacy policy (`website/privacy.html`) and terms (`website/terms.html`, BC law) live at reviewwhistle.com/privacy and /terms, linked from the footer. Store prep: bundle ID and package `com.reviewwhistle.app`, `eas.json` (production builds auto-increment), the EXPO_PUBLIC_ values copied to EAS environment variables (production and preview), WRITE_CONTACTS blocked. Store apps don't say "Subscribe" (Apple 3.1.3(f)). Listing text and privacy answers are in `docs/store-listing.md`. Still needed: Apple and Google developer accounts (Jeff), and a demo login for Apple's reviewers.
- 2026-10-24: scanner-proof login links ("Log me in" button), Supabase Site URL set to https://app.reviewwhistle.com. Tested by Jeff.
- Landing page (2026-10-22): `website/index.html` with trial, price (US$9.99 / CA$13.99 since 2026-11-30), contact email and refund policy (no refunds for partial months; mistaken charges refunded within 30 days). Hosted on Netlify at reviewwhistle.com.

## After the MVP backend works (Jeff, 2026-10-21)
- Polished front-end redesign of the app using Claude Design.
- A marketing landing page website (Lovable).
These start as their own project threads once the backend is complete; tell the project coordinator when that point is reached.

## Expo technical notes
@AGENTS.md
