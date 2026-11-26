# Kharcha

Kharcha is an offline Android expense tracker built around how I actually pay in India: mostly UPI, across several bank accounts, with occasional cash. It reads transaction messages and keeps a ledger that I can review and correct.

I built it with Claude using the banks I actually use and redacted examples of their transaction messages. I tested the parsing, account detection, balance logic and self-transfer handling before settling on the final APK.

## What it does

- Parses transaction SMS messages from Axis, SBI, PNB and ICICI formats
- Uses notification access as a backup for Paytm, Google Pay, PhonePe and BHIM
- Tracks debits, credits, categories, accounts and estimated balances
- Uses available-balance messages to correct the running balance
- Pairs likely self-transfers so they are not counted as income or spending
- Deduplicates transactions using UPI references and a time window
- Sends uncertain transactions to review and learns merchant-category choices
- Saves the ledger on the phone and requests no internet permission

## Tech stack

- Kotlin and Java 17
- Jetpack Compose with Material 3
- Android SDK 35, minimum SDK 29
- Kotlin Serialization and Coroutines
- Local JSON storage
- Android SMS receiver/scanner and Notification Listener Service

## Download the app

[Download Kharcha v1.0](Kharcha-v1.0.apk). Android may ask you to allow installation from your browser or file manager because this is a personal APK rather than a Play Store release.

## Prompt given to Claude

[Read the complete prompt](PROMPT.md)

## Privacy and safety

Kharcha processes sensitive financial notifications and messages locally. It has no internet permission and does not connect to a bank account. Review the requested SMS and notification permissions before installing. Parsed balances are estimates, not bank statements.

The v1.0 APK allows Android system backups. If backups are enabled on your phone, Android may include Kharcha's app data. [How Android Auto Backup works](https://developer.android.com/identity/data/autobackup)
