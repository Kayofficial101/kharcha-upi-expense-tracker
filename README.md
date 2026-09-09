# Kharcha

Kharcha is an offline Android expense tracker built around how I actually pay in India: mostly UPI, across several bank accounts, with occasional cash. It turns transaction messages into a reviewable ledger so spending does not depend on manual memory.

I vibecoded it with Claude after sharing the real problem, the banks I use and representative transaction-message formats. Claude helped research the Android constraints, propose the data flow and implement the native app. I reviewed the plan and iterated on account detection, balance handling, transfers and the interface.

## What it does

- Parses transaction SMS messages from Axis, SBI, PNB and ICICI formats
- Uses notification access as a backup for Paytm, Google Pay, PhonePe and BHIM
- Tracks debits, credits, categories, accounts and estimated balances
- Uses available-balance messages to correct the running balance
- Pairs likely self-transfers so they are not counted as income or spending
- Deduplicates transactions using UPI references and a time window
- Sends uncertain transactions to review and learns merchant-category choices
- Stores everything locally and requests no internet permission

## Tech stack

- Kotlin and Java 17
- Jetpack Compose with Material 3
- Android SDK 35, minimum SDK 29
- Kotlin Serialization and Coroutines
- Local JSON storage
- Android SMS receiver/scanner and Notification Listener Service
- Gradle 8.10.2 / Android Gradle Plugin 8.7.3

## Download the app

[Download Kharcha v1.0](Kharcha-v1.0.apk). Android may ask you to allow installation from your browser or file manager because this is a personal APK rather than a Play Store release.

This repository is a project showcase and download page. The source code and private signing key remain private.

## AI build prompt

The original request described a personal “kharcha app” for UPI-heavy spending, multiple Indian bank accounts and a complete view of money going out and coming in. It then used real redacted message examples to improve parsing.

[Read the reconstructed production prompt](PROMPT.md). It is a structured, reusable version of that brief, not a verbatim transcript.

## Privacy and safety

Kharcha processes sensitive financial notifications and messages locally. It has no internet permission and does not connect to a bank account. Users should inspect the code, build their own APK and grant SMS or notification access only if they understand those permissions. Parsed balances are estimates, not bank statements.
