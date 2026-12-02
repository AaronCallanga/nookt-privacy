# How Nookt protects your data

Last updated: 2 December 2026

Nookt keeps your IDs, documents, logins and notes on your phone, encrypted. This page explains how, what we checked, and how you can check it yourself.

## Nothing goes online

- Nookt has no internet permission, so Android won't let it connect to anything. We set up our build to fail if any library tries to add that permission.
- There is no account and no Nookt server. We never receive your documents.
- Purchases go through the Play Store app on your phone. Document scanning runs in Google Play services on your phone.

## Check it yourself

- Turn on airplane mode. Nookt still works fully.
- Open your phone's settings for Nookt and look at its data usage. It stays at 0 B.
- In Nookt, open Settings → Trust. It reads Nookt's own permissions live and shows that internet access is not requested.

## How your vault is encrypted

- One random 256-bit key encrypts the whole vault. It stays in memory only while the vault is open and is wiped when it locks.
- Your passphrase protects that key with Argon2id, a password hashing method built to resist guessing. The fingerprint and pattern options use keys kept in Android's secure hardware, which never leave your phone.
- Your items are stored in an encrypted database (SQLCipher). Scans and files are encrypted with AES-GCM (Google Tink).
- Reminders store only a random id and a date. Notifications never name the document.

## On your screen

- Screenshots and screen recording are blocked, and the app is hidden in the recent-apps view.
- Nookt locks when you leave it, or after 30 seconds or 5 minutes if you choose.
- Too many wrong passphrases make you wait longer each time. Five wrong patterns turn the pattern off.
- Copied passwords are marked sensitive and cleared from the clipboard after 30 seconds.

## Backups

- Android's own backup and device transfer are turned off for Nookt.
- A Nookt backup file is encrypted and opens only with your passphrase or recovery code. It goes wherever you choose to save it, and nowhere else.

## What we checked

Before release (2 December 2026) we ran:

- **MobSF**, an open-source mobile security scanner: 0 high-risk findings and 0 trackers. The remaining warnings come from standard Android and Google libraries, or from expected features such as the Copy button.
- **Android Lint**: 0 errors.
- **A check of all 144 libraries** against the OSV vulnerability database: 0 known vulnerabilities.

These are automated checks and a review of our own design, not an independent audit.

## What Nookt can't protect against

- Someone who knows your passphrase.
- A phone that is already infected with malware or rooted, or forensic lab tools.
- Losing both your passphrase and your recovery code. Then nobody can open the vault, including us.

## Report a problem

aaroncallanga.dev@gmail.com
