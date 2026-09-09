# Reconstructed production prompt

This prompt turns the real Kharcha brief into a clearer production specification without reproducing private transaction details.

```text
Act as a senior Android engineer, privacy-focused fintech product designer and QA lead. Build a native personal expense tracker named Kharcha for a OnePlus 13. The app must help one user understand UPI-heavy spending across multiple Indian bank accounts without sending financial data to a server.

PRODUCT GOAL
Automatically capture most everyday spending, credits and transfers from on-device transaction messages; show where money went; and keep a review step for anything uncertain. Accuracy, privacy and understandable corrections are more important than pretending the ledger is perfect.

USER CONTEXT
- Payments are mostly UPI through Paytm, BHIM, Google Pay or PhonePe, with occasional cash.
- Accounts may include Axis, SBI, PNB and ICICI, and accounts can be added or closed later.
- Bank SMS formats vary. Some include UPI references and merchants; others provide only an amount, masked account and available balance.
- The user can enter an opening balance manually. Later debits/credits adjust it, while a trustworthy available-balance message may re-anchor it.

REQUIRED EXPERIENCE
1. Onboard the user with a plain-language explanation of SMS and notification permissions.
2. Scan existing and incoming transaction SMS messages while rejecting OTPs and unrelated alerts.
3. Use a notification-listener fallback for supported UPI apps.
4. Normalize debit, credit, amount, timestamp, masked account, merchant, reference and available balance.
5. Deduplicate using a strong transaction reference when available and a cautious amount/account/time window otherwise.
6. Detect likely self-transfers as opposite-direction, same-amount transactions across the user's accounts within five minutes. Exclude paired transfers from spending and income, while keeping them visible.
7. Provide accounts, transactions, review and statistics screens.
8. Let the user correct merchant/category/account/type, and learn a local merchant-to-category rule from confirmed corrections.
9. Support manual cash entries and manual balance anchors.
10. Make uncertain parses reviewable rather than silently treating them as facts.

DESIGN DIRECTION
Create a restrained dark interface designed for fast daily checking. Put current spend, recent activity and items needing review ahead of decorative charts. Use Indian rupee formatting, clear debit/credit language and accessible colour contrast. Never imply a calculated balance is bank-confirmed when it is only estimated.

TECHNICAL AND PRIVACY CONSTRAINTS
- Kotlin, Jetpack Compose, Material 3 and Kotlin Coroutines.
- Minimum Android 10 (API 29); target the current installed SDK.
- Local JSON persistence using Kotlin Serialization and atomic writes.
- No INTERNET permission, analytics, cloud sync or bank credentials.
- Implement bank parsers as isolated, testable rules with a conservative generic fallback.
- Never store OTP content. Redact transaction examples used in tests.
- Keep signing keys and credentials outside the repository.
- Handle Android runtime permissions, notification-listener setup and background delivery honestly; show recovery instructions when access is disabled.

WORKING METHOD
First research current Android restrictions on SMS access, notification listeners and background receivers. Present the architecture, permission risks and parsing strategy before coding. Ask for representative redacted formats only where needed. Implement parser fixtures and ledger calculations before polishing the UI. Prefer explicit review states over false certainty.

ACCEPTANCE TESTS
- Parse representative debit and credit formats from each supported bank.
- Reject OTP and non-transaction messages.
- Detect three masked accounts and keep transactions assigned correctly.
- Pair a self-transfer and exclude it from spend/income totals.
- Deduplicate repeated SMS/notification copies.
- Apply an available-balance anchor correctly.
- Confirm a reviewed category creates and reuses the intended local rule.
- Confirm data survives restart and the manifest has no internet permission.
- Run a clean Gradle build and smoke-test onboarding, review, accounts, transactions and stats on an API 35 emulator.
- Deliver exact build/install instructions and disclose limitations.
```
