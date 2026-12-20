# Ajibs Academy — Android starter

A React Native / Expo starter for an Android JAMB and WAEC preparation app.

## Included in this prototype
- Ajibs Academy home screen and student navigation
- JAMB and WAEC subject/topic catalogue
- Sample CBT questions with answer selection and score feedback
- YouTube lesson links (currently safe search links; replace with reviewed exact video URLs)
- ₦2,000 / 2-month subscription screen
- Admin dashboard prototype for content, student, payment and report workflows
- Express backend starter for Flutterwave hosted checkout and webhook signature validation

## Run the Android app
1. Install Node.js (LTS) on a computer.
2. In this folder run `npm install`.
3. Run `npx expo start`.
4. Install Expo Go on an Android phone and scan the QR code, or use an Android emulator.

## Important demo limitations
This is a starter prototype, not a production-ready paid app. Student registration currently uses local demo state; content and scores are sample data; admin access is a demo gate (passcode `AJIBS2026`); payment checkout is not wired to the app; no database or real authentication is included. Change/remove the demo admin passcode before any distribution.

## Flutterwave backend setup
1. Create/verify a Flutterwave merchant account and obtain API credentials from its dashboard.
2. Deploy the `server` folder to HTTPS hosting.
3. Copy `server/.env.example` to `.env` and add the secret key and webhook secret hash on the server only.
4. Implement persistent transaction storage and student authentication. The webhook must verify the transaction directly with Flutterwave (status, NGN currency, exact ₦2,000 amount and matching transaction reference) before granting 60 days of access.
5. Configure Flutterwave's webhook URL to `https://YOUR_API_DOMAIN/api/flutterwave/webhook`.
6. Connect the Android app's subscription button to the backend checkout endpoint and open the returned hosted checkout URL. Never embed secret credentials in the app.

## Before publishing
- Add a real backend database (e.g. PostgreSQL/Supabase) and secure student/admin authentication.
- Add admin forms for subjects, topics, question banks, answer explanations and YouTube URLs.
- Add WAEC theory questions and marking guides, with editorial review.
- Use licensed or original past-question content; confirm permissions before selling reproduced materials.
- Add privacy policy, terms, support contact, subscription renewal/cancellation and refund disclosures.
- Test payments, webhook retries, expired subscriptions, offline behaviour, accessibility and Android devices.
- Build a signed Android App Bundle (AAB) and complete Google Play requirements.

## Content note
The bundled questions are illustrative samples, not a complete or officially endorsed JAMB/WAEC question bank. Video entries currently open YouTube search results, not a claim of endorsement by any channel.
