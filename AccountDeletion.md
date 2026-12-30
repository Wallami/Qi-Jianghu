# Qi - Jianghu: Account & Data Deletion Request

**Effective Date:** 30 December 2026  
**Policy Version:** `2026-12-28-v2`  
**Application:** Qi - Jianghu (Android / Web · `com.marsellusw.qi_jianghu` · v3.0.24 / v55)  
**Privacy Policy:** [PrivacyPolicy.md](./PrivacyPolicy.md)  
**Terms & Conditions:** [TermsAndConditions.md](./TermsAndConditions.md)

---

## 1. Overview

In compliance with Google Play Developer Data Safety policies and international privacy regulations (including UK GDPR, EU GDPR, and CCPA), players of **Qi - Jianghu** have the right to request the complete and permanent deletion of their account, authentication sessions, linked Google/Google Play identifiers, and all associated cloud save data.

You can delete your account **immediately inside the app** (either while signed in or directly from the Login screen), via the **In-App Contact / Report Developer** form, or **externally via email** if you have already uninstalled the application.

---

## 2. In-App Instant Account Deletion (Recommended)

If you have **Qi - Jianghu** installed on your device, you can permanently delete your account in two ways:

### Option A — From the Account Tab (While Signed In)
1. Open **Qi - Jianghu** and tap the **Account** tab (`◎`) on the bottom navigation bar.
2. Scroll to the **"Account Deletion & Data Privacy"** section.
3. Tap **"Delete Account & Wipe Cloud Data"**.
4. Read the confirmation prompt and confirm permanent deletion.

### Option B — From the Login Screen
1. Launch **Qi - Jianghu** to the Login / Account Gate screen.
2. Tap **"Delete Account"** and complete Google / Google Play verification to confirm ownership of the account you wish to erase.
3. Confirm permanent deletion.

### What Happens Immediately
Our server endpoint (`deletePlayerAccount`) immediately revokes all active JWT sessions, unlinks Google / Google Play authentication records, cancels any active Diamond Market listings, purges your Cloud Firestore profile, economy, checkpoints, PvP, Sect, and Faction Warfare records, and wipes local browser/device storage, returning the app to a fresh unlinked guest state.

---

## 3. In-App Support or External Deletion Request (Without App Installed)

### Via In-App Developer Support Form
Open **Account → Contact / Report to Developer**, select the **"🔒 Privacy / Data Deletion Request"** topic, and submit your request directly without exposing personal email addresses in the app.

### External Email Request (If You Already Uninstalled the App)
If you have uninstalled **Qi - Jianghu** or cannot access your device, you may submit an external deletion request directly to the developer:

* **Contact Email:** `michael.cupofjava@gmail.com`
* **Email Subject Line:** `Account Deletion Request - Qi Jianghu`
* **Information to Include:**
  - The registered email address associated with the Google / Google Play account used to sign into the game.
  - Your Cultivator ID / `UID` and Cultivator Alias (optional, if known).

### Verification
To protect player security and prevent unauthorized erasure of accounts, external email requests must be dispatched from the registered email address linked to the account.

---

## 4. What Data Is Permanently Deleted

Upon processing an account deletion request:
* **Authentication & Linked Identity Records:** All active custom JWT session tokens, linked Google / Google Play OAuth subject records (`google_links`), masked email previews, Firebase Auth user record (if present), and unique User Identifier (`UID`).
* **Cloud Save & Progression Data:** All Cloud Firestore documents under `/players/{uid}`, `/players/{uid}/private/economy`, `/players/{uid}/checkpoints/*`, `/sect_contributions/{uid}`, and `/warfare_contributions/{uid}` — including cultivation realms, equipment inventories, Mystical Treasures, Spirit Beasts, dual Weapon Skill Tree loadouts, World Map / tradeskill progress, and Jade Slip backup records.
* **Multiplayer & Market Presence:** Active Diamond Market listings (automatically cancelled), personal PvP Arena ladder snapshots (`S1`+), Sect Ranking contributions, and Faction Warfare contributions.
* **Diagnostic & Support Records:** Temporary diagnostic logs or support reports linked to your Cultivator ID.

---

## 5. What Data May Be Retained

* **Non-Personal Aggregated Metrics:** Anonymized, aggregated usage and performance telemetry (`system_usage`) that cannot be linked back to any individual identity.
* **Minimal Legal / Financial Records:** Where in-app purchase or financial records are mandated by tax, accounting, or anti-fraud statutes (such as Google Play Billing transaction IDs), only minimal non-gameplay transaction references may be retained in secure compliance archives.
* **Non-PII Deletion Audit Log:** A minimal, PII-free timestamped audit entry confirming that deletion was executed.

---

## 6. Processing Timeline

* **In-App Deletions** (Account tab or Login screen) take effect **immediately**.
* **In-App Support Form & External Email Requests** are verified and processed manually within **7 to 14 business days**.
* Once deletion is completed, all cultivation progress, virtual items, and cloud saves are **permanently erased and cannot be recovered**.
