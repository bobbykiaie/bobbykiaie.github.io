---
layout: page
title: Privacy Policy
permalink: /privacy/
---

# Set by Set Privacy Policy

Effective date: December 26, 2026

Set by Set is a strength-training planning and workout-tracking app. This policy explains what data the app accesses, how it uses that data, and the choices available to you.

## Data Set by Set Handles

Set by Set can store routines, custom exercises, training preferences, completed workouts, exercise notes, repetitions, weights, RPE or RIR, rest times, progress records, and derived per-set cardio-response information you create in the app. If you enable iCloud sync, routines, custom exercises, your active-routine choice, exercise-library edits, and a copy of your workout history (exercises, sets, repetitions, weights, rest times, effort ratings, and notes) can sync through your private iCloud account. Heart-rate information, cardio-response metrics, and connected-health summaries are left out of that copy; they remain stored locally on your device and are never synced through iCloud.

If you choose to connect Apple Health, Set by Set can read the recent health and fitness categories shown in Apple's permission sheet: steps, active energy, sleep, resting heart rate, heart-rate variability, workouts, and date of birth. Date of birth is used only to estimate maximum heart rate for training-zone displays. With separate permission, Set by Set can write completed strength workouts to Apple Health. Set by Set reduces the records it reads to short daily summaries for in-app fitness features.

During an active workout, you may optionally stream heart rate from the Set by Set Apple Watch companion or a nearby device that exposes the standard Bluetooth Heart Rate Service, such as a compatible Fitbit device or chest strap. Live samples are processed on device to show BPM and calculate cardio-response metrics. Native-cadence workout signals are stored in a separate device-local record keyed to that workout; they are not placed in the iCloud history record. Deleting the workout deletes its signal record. Bluetooth RR intervals are used only when the sensor actually supplies them and are never inferred from BPM.

This public Release does not offer Google sign-in or Google Health access, and it contains no Google Sign-In components. Google Health support waits on Google's production verification of its restricted OAuth scopes; if a future release adds it, this policy will be updated first to describe what the Google Sign-In SDK collects.

## Optional Accounts

Set by Set can be used without creating an account. Optional account creation is offered during initial app onboarding (under **Sign in**; no account is needed to continue) and in **Settings → Account**. If you choose to sign in with Apple, Set by Set stores your account identifier, optional display name, optional `@handle`, avatar color choice, optional short bio, profile visibility preference (`private` or `public`), email address (including Apple Private Relay addresses if you hide your email), active session tokens, and—when you hold Pro—a link to your pseudonymous App Store subscription subject.

You can edit your profile or delete your account at any time in **Settings → Account → Delete account**. Deleting your account removes your server-side profile, handle, identities, and sessions, and revokes your Sign in with Apple token with Apple. Local plans and workout history on your device are not deleted unless you remove them yourself.

## Social Sharing, Community Plans, and Competitions

If you choose to share a plan or workout recap link, Set by Set stores the shared plan or lifting-only workout summary (name, date, exercises, sets, reps, weights, records, duration, and optional caption) under a share link associated with your account. Public profiles are searchable by `@handle` or display name when visibility is set to **Public**. When viewing shared plans in the **Training Library**, signed-in users may optionally submit a 1–5 star rating, written review, and helpful votes. A rating also shows how many workouts you logged with the plan. If you save a shared plan while signed in, Set by Set stores that you saved it and how many workouts you have logged with it. Deleting an account removes those ratings, votes and saves and recalculates plan rating summaries.

Signed-in users may also join or host optional, free friend Effort & Consistency competitions via invite codes or links. While you are in a competition, or an invitation to one is waiting for your answer, each workout you finish is uploaded as a check-in: the workout's name, date and duration, its set counts (planned, done, and how many were moderate or hard by your effort ratings), the number of muscles trained, the number of personal records and, if the workout came from a shared or library plan, which plan. Other members see your name or `@handle` and the workout's name, date, sets, records and points. Weights, reps, workout notes, heart-rate data, cardio-response metrics, Apple Health data and bodyweight are never uploaded to competitions. Shared plans and workouts never include heart-rate data, cardio-response metrics, Apple Health data or bodyweight. A shared plan includes the weights and notes typed into it.

You can set your profile to **Private** (default) or **Public**, unpublish any shared plan or workout, leave a competition, delete a check-in by deleting its workout, report content across profiles, shared plans, shared workouts, plan reviews and competitions, and block users from profiles, shared plans, shared workouts and plan reviews directly in the app. Deleting your account permanently deletes your shared plans, shared workouts, plan ratings, competition memberships/check-ins/kudos, follow relationships, and block list.

## Purchases and Subscriptions

Set by Set Pro is sold through Apple's In-App Purchase system. Apple processes the payment and
tells Set by Set only whether an active entitlement exists — the developer never receives your
name, card details, billing address, or Apple Account credentials, and has no access to them.

The app stores local entitlement capabilities so purchased local features keep working offline.
For Pro users, Lifetime included, who opt into cloud AI, Set by Set verifies an Apple-signed
transaction and stores pseudonymous entitlement, App Attest, monthly-usage, and service metadata.

Purchase history, refunds, and subscription management are handled by Apple. See Apple's Privacy
Policy for how Apple handles payment information.

## Data Collected by the Cloud Service

Most of Set by Set runs on your device. The data below is collected only when you use cloud-backed Pro features, such as cloud coaching and its monthly credit allowance. Each record is keyed to an identifier derived from your App Store purchase, so the App Store privacy label lists this data as linked to you. The records themselves don't hold your name, email, or Apple Account. If you sign in with Apple, your Set by Set account, which can hold your name and email, is linked to that identifier.

- **User ID.** A salted hash of your App Store original transaction identifier, and App Attest key identifiers for your devices. Used for app functionality (authorizing cloud features, keeping your credit balance, preventing fraud and abuse) and for analytics (counting how many people use cloud features).
- **Purchase history.** Your Pro product, entitlement state, and purchase and expiration dates. Used to decide which features you can use.
- **Usage data.** For each cloud request: the type of task, its credit cost, the AI model used, input and output token counts, estimated cost, response time, and an error category if it failed. Used to enforce your allowance and rate limits, and for analytics: measuring reliability, response time, and cost so the service can be operated and improved.
- **Health, fitness, and other user content.** Cloud coaching sends a request to Anthropic when you ask Coach something, when it builds or changes a plan or reads one you import, and, automatically, for workout debriefs and weekly check-ins. A request can hold your message, selected workout or routine summaries and short heart-rate results from your workouts, such as how far your heart rate fell between sets, as described under AI Features. A summary from Apple Health is included only if you turn on the separate control. The Set by Set gateway does not store this content.

Analytics are computed by Set by Set from these records; the app contains no third-party analytics or advertising SDK. This data is not used for advertising or tracking, is not sold, and is not combined with data from other companies.

## How Data Is Used

Set by Set uses the data you provide to display your routines and history, calculate progress and training-volume views, create explainable next-session recommendations, and provide features you explicitly request. Connected health data is used only for fitness and wellness context after you opt in.

Set by Set does not sell personal information or health data, use health data for advertising, or share health data with data brokers.

Set by Set uses Apple platform services only for the functions you choose. Integrated providers are required by their applicable terms and platform protections to safeguard data consistently with the disclosures in this policy. Set by Set does not provide health or workout records to advertising or analytics providers.

## AI Features

Set by Set preserves deterministic tools and can use Apple Intelligence on supported devices, either on the device itself or on Apple's Private Cloud Compute servers. Pro users, Lifetime included, may separately opt in to developer-operated cloud coaching. Cloud consent can be revoked at any time. A seven-day summary from Apple Health has its own off-by-default control and preview. That control doesn't cover heart-rate results from your workouts.

Anthropic processes cloud requests with its Claude models as Set by Set's service provider. A request may include the prompt, the last few messages of the chat and a short summary of earlier ones, the workout in progress when you ask during one, bounded selected workout or routine summaries, deterministic tool results, short heart-rate results from your workouts, evidence identifiers, and, only if you turn it on, a compact summary from Apple Health. A request to build a plan also includes your goal, experience, schedule, equipment and any sore areas you named, and an import includes the text of the plan you import. Requests exclude raw heart-rate samples, full traces, daily HealthKit samples, full history, and unrelated notes. The Set by Set gateway stores no prompts, replies, routines, workout context, heart rate, or HealthKit summaries. Anthropic states that it does not train its models on API data by default; Set by Set does not opt in to sharing data for training. Anthropic may retain content for a limited period for safety and abuse monitoring.

## Data Retention and Deletion

You can delete individual workouts and routines in Set by Set or delete the app to remove its local data. Deleting a workout also deletes its signal record. You can revoke cloud consent, disable Apple Watch heart-rate tracking, disconnect Bluetooth, and revoke Apple Health permissions. Limited pseudonymous entitlement, security, credit-ledger, and service metadata may be retained for fraud prevention, refunds, accounting, and legal obligations.

## Security and Transfers

Set by Set uses platform security features such as app sandboxing, App Attest, short-lived service tokens, encrypted transport, server-held AI credentials, and private iCloud storage. Cloud requests use pseudonymous subjects and are rate- and concurrency-limited. No security method is perfect, but Set by Set is designed to minimize data sent off the device.

## Children

Set by Set is not directed to children under 13 and does not knowingly collect personal information from children.

## Fitness, Not Medical Advice

Set by Set provides general fitness and wellness information. It does not diagnose, treat, cure, or prevent any disease or medical condition and is not a regulated medical device. Consult a qualified professional about pain, injury, or medical concerns.

## Changes

This policy may be updated when Set by Set's features or legal requirements change. The effective date above will identify the current version.

## Contact

For privacy or support questions, contact [bobbykiaie@gmail.com](mailto:bobbykiaie@gmail.com).
