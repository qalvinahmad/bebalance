<p align="center">
  <img src="assets/icon.png" width="96" alt="BeBalance app icon" />
</p>

<h1 align="center">BeBalance</h1>

<p align="center"><b>A mental-health and wellness companion: daily check-ins, self-assessments and a personal wellness score in one Flutter app.</b></p>

<p align="center">
  <img alt="Platform: Android | iOS | Web" src="https://img.shields.io/badge/platform-Android%20%7C%20iOS%20%7C%20Web-3DDC84" />
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-3.41-02569B?logo=flutter&logoColor=white" />
  <img alt="Dart" src="https://img.shields.io/badge/Dart-3-0175C2?logo=dart&logoColor=white" />
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3FCF8E?logo=supabase&logoColor=white" />
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-Crashlytics%20%2B%20Analytics-FFCA28?logo=firebase&logoColor=black" />
</p>

> 🇮🇩 **Ringkasan:** BeBalance adalah aplikasi Flutter untuk memantau kesehatan mental dan kebugaran harian: mood, tidur, jurnal, tes PHQ-9/GAD-7, Freud Score, analitik, chat pendamping, komunitas, dan langganan premium lewat DOKU. Repositori ini adalah *showcase* publik; kode sumber bersifat privat.

<p align="center">
  <img src="assets/promo.gif" width="320" alt="BeBalance walkthrough: home, Freud Score, analytics and profile" />
</p>

## Preview

| | | |
|:---:|:---:|:---:|
| <img src="assets/preview-1.png" width="240" alt="Onboarding" /><br/>Onboarding | <img src="assets/preview-2.png" width="240" alt="Home dashboard" /><br/>Home dashboard | <img src="assets/preview-3.png" width="240" alt="Freud Score" /><br/>Freud Score |
| <img src="assets/preview-4.png" width="240" alt="Insights and analytics" /><br/>Insights & analytics | <img src="assets/preview-5.png" width="240" alt="Chat companion" /><br/>Dr. Freud chat companion | <img src="assets/preview-6.png" width="240" alt="Mood detail" /><br/>Mood history |

## About

BeBalance helps people build a steady self-care routine. Each day the user logs a handful of
small activities (mood, sleep, relaxation, journaling, community), and the app turns them into
a **Freud Score** (0–100), streaks and charts so progress is visible at a glance. Clinically used
questionnaires (PHQ-9 for depression, GAD-7 for anxiety) give a structured self-check, and
everything works in a guest mode that keeps data on the device until the user signs in.

The app is built with Flutter for Android and iOS, with a web build of the same code used as an
online demo. Supabase provides authentication, the Postgres database with Row Level Security,
storage and the Edge Functions that handle payments.

## Features

- **Onboarding & accounts**: email/password and Google sign-in, guest mode with local storage,
  password reset by e-mail OTP and an optional biometric lock.
- **Daily wellness journal**: mood, sleep, water, nutrition (camera + ML Kit text recognition of
  nutrition labels), exercise, jogging, journaling, meditation and relaxation sessions with audio.
- **Freud Score**: a combined 0–100 wellness score from daily tasks, mood, streaks, weekly
  consistency and test results, with a breakdown chart.
- **Insights & analytics**: `fl_chart` dashboards for mood, heart rate, blood pressure, anxiety,
  social connectedness, sleep and journaling history.
- **Self-assessment**: PHQ-9 and GAD-7 questionnaires with result analysis and history export;
  an on-device TensorFlow Lite classifier on mobile.
- **Face mood check & sentiment**: ML Kit face detection estimates mood from a selfie; journal
  entries get on-device, lexicon-based sentiment analysis (no text leaves the device).
- **Dr. Freud chat companion**: a rule-based supportive chat with topics, saved conversations and
  communication styles.
- **Community & gamification**: forum, badges, achievements, streaks, leaderboard and a directory
  of mental-health professionals.
- **Reminders**: scheduled local notifications plus an in-app notification inbox.
- **Premium**: monthly, quarterly and yearly plans paid through DOKU Checkout, with server-side
  signature verification; rewarded ads for free users.
- **23 UI languages**, including right-to-left layouts, and light/dark themes.

## Tech stack

| Area | Technology |
| --- | --- |
| App | Flutter 3.41, Dart 3, Material |
| Backend | Supabase: Postgres + Row Level Security, Auth, Storage, Edge Functions (Deno/TypeScript) |
| Payments | DOKU Checkout through Supabase Edge Functions |
| Monitoring | Firebase Crashlytics and Analytics |
| On-device ML | Google ML Kit (face detection, text recognition), TensorFlow Lite |
| UI | fl_chart, Rive, Lottie, animate_do, Iconsax, Google Fonts |
| Web demo hosting | Vercel (static Flutter web build + a small serverless article proxy) |
| Quality | `flutter analyze` with 0 issues, unit tests for payment and biometric-lock logic, Deno tests for payment signature helpers, GitHub Actions for Android builds |

## Architecture

```
Flutter app (Android / iOS / Web)
 ├─ UI screens by feature: home, analytics, tests, chat, community, profile, premium
 ├─ Services: Supabase client, notifications, achievements, sentiment, ads, payments
 ├─ Local-first state: SharedPreferences cache (guest mode works fully offline)
 └─ On-device ML: ML Kit + TensorFlow Lite (mobile), web fallbacks
        │
        ▼
Supabase
 ├─ Auth (email, Google)        ├─ Postgres + RLS (users, progress, records, forum, payment orders)
 ├─ Storage (avatars)           └─ Edge Functions: checkout → payment notification (HMAC-verified) → status
        │
        ▼
DOKU Checkout (payment gateway)          Firebase (Crashlytics, Analytics)
```

Payments never trust the client: the app asks an Edge Function to create the order, the payment
gateway notifies another Edge Function that verifies the signature and amount, and only that
server-side path can activate premium.

## Screenshots

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="assets/screenshots/02-onboarding-resources.png" width="180" alt="Onboarding: resources" /> | <img src="assets/screenshots/03-onboarding-community.png" width="180" alt="Onboarding: community" /> | <img src="assets/screenshots/04-onboarding-progress.png" width="180" alt="Onboarding: progress" /> | <img src="assets/screenshots/05-login.png" width="180" alt="Sign in" /> |
| <img src="assets/screenshots/07-explore-features.png" width="180" alt="Explore features" /> | <img src="assets/screenshots/08-feature-search.png" width="180" alt="Feature search" /> | <img src="assets/screenshots/10-freud-breakdown.png" width="180" alt="Freud Score breakdown" /> | <img src="assets/screenshots/12-vitals-tracking.png" width="180" alt="Vitals tracking" /> |
| <img src="assets/screenshots/13-daily-wellness-journal.png" width="180" alt="Daily wellness journal" /> | <img src="assets/screenshots/14-session-history.png" width="180" alt="Session history" /> | <img src="assets/screenshots/17-achievements.png" width="180" alt="Achievements" /> | <img src="assets/screenshots/18-profile.png" width="180" alt="Profile" /> |
| <img src="assets/screenshots/19-profile-details.png" width="180" alt="Profile details" /> | <img src="assets/screenshots/20-premium-plans.png" width="180" alt="Premium features" /> | <img src="assets/screenshots/21-premium-pricing.png" width="180" alt="Premium plans" /> | |

Screenshots come from the real web build of the app (390×844, 2×) with clearly fictional sample
data; no real user data is shown. Full-resolution files, plus the walkthrough video, are in the
[Google Drive showcase folder](https://drive.google.com/drive/folders/1nDswBJpDDUEQMJW961bKSx489M3pxrZC).

## Download & demo

- **Walkthrough video (MP4):** [Google Drive](https://drive.google.com/file/d/1a42vcY1YhC1rTm7Gb05dI0VL18U7HFKT/view)
- **Android APK:** not published yet. When it is, it will appear under this repository's
  [Releases](https://github.com/qalvinahmad/bebalance/releases).

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
technical review; please get in touch through GitHub.

<p align="center">
  <img src="assets/source/private-repo.webp" width="800" alt="The private BeBalance source repository on GitHub" />
</p>

## Contact

GitHub: [@qalvinahmad](https://github.com/qalvinahmad)

## License

The text and images in this showcase repository are © 2026 Alvin Ahmad, shared for portfolio
viewing. The application source code is private and is not licensed through this repository.
