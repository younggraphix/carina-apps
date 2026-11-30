# Carina Notes — Privacy Policy

*Effective November 29, 2026 · App: Carina Notes (com.carina.notes) · Developer: Carina Apps*

Carina Notes is a notes and checklists app. It works on your phone, and optionally on a computer, without a Carina account.

## The short version

**Carina Notes does not collect, store on a server, share, or sell any personal data.** There are no Carina accounts, no ads, no analytics and no tracking. Carina Apps has no servers and cannot read your notes.

Your notes stay on your device unless you turn on **Sync**, which is optional, off by default, and available with Carina Pro. If you turn it on, the app first encrypts your notes on the device with a passphrase only you know, then saves that encrypted copy to a place you choose: a hidden folder in your own Google Drive, or a file you pick. Internet is used by Google Play for the optional Pro purchase and, if Sync is on and you chose Google Drive, to upload and download that encrypted file.

## What stays on your device

- **Your notes, checklists, folders, color labels and settings** are stored locally in the app's private storage on your device (or, for the desktop app, in its data folder on your computer).
- Unless you turn on Sync, this data never leaves your device through the app. The app doesn't send it to Carina Apps or anyone else.
- You can delete notes in the app (notes in the trash are deleted for good after 30 days, or right away with *Empty trash* / *Delete forever*), by clearing the app's storage in Android settings, or by uninstalling the app.
- **Export and import** happen only when you choose them. You pick where the JSON file is saved (or which file to read) with the system file picker. If you use *Share*, the note's text goes to the app you choose. Carina Apps never sees those files. Where they go afterwards is up to you and that service.
- If you use Android's own device backup, Android may include the app's local data in your personal backup under your Google account settings. Sync settings, including your passphrase, are left out of that backup. Carina Apps has no access to the backup.

## App lock

If you turn on the app lock (a Pro feature), Android's own screen-lock check (fingerprint, face, or your phone's PIN, pattern or password) unlocks the app. The app never sees or stores your fingerprint, face data or PIN; it only learns whether the check passed. While the lock is on, notes are hidden in the recent-apps screen and screenshots are blocked.

## Home screen widget and shortcuts

The widget and the launcher shortcuts read and update your notes on the device. They do not send data anywhere. Anything the widget shows is visible on your home screen to anyone who can see your phone.

## Optional Pro purchase (Google Play Billing)

Carina Notes is free to use. An optional one-time Carina Pro upgrade is sold through Google Play. When you buy or restore Pro, **Google Play Billing** handles the purchase: Google processes the payment and keeps your payment details and purchase record under the [Google Privacy Policy](https://policies.google.com/privacy). The app only asks Google Play whether Pro has been bought, and saves a yes/no on your device so Pro keeps working offline.

Google Play Billing is why the Android app has the Internet permission even when Sync is off. Carina Apps never receives your card or payment details. Google Play gives us the standard order record for a sale (such as the order number, date, price and country), as it does for every Play purchase.

## Sync (optional, Carina Pro)

Sync is off by default. If you have Carina Pro, you can turn it on in Settings to keep data in sync between the Android app and Carina Notes for desktop. This policy covers both. Carina Apps has no servers and never sees your data.

**What is synced.** Your notes and checklists, including titles, body text, pins, color labels, folders, archive and trash state. Appearance settings such as theme and accent stay on each device and are not synced. Your passphrase stays on each device; it is never uploaded.

**How it is encrypted.** Before anything is saved off the device, the app encrypts it on the device with AES-256-GCM. The encryption key is derived from a passphrase only you choose. Without that passphrase, the synced copy cannot be read. Carina Apps cannot decrypt it. If you forget the passphrase, the synced copy cannot be unlocked; your data still remains on each device until you delete it there.

**Where it goes.** You choose one of two places:

- **Your own Google Drive.** The encrypted file is saved in a hidden app folder in your Google account that only Carina Notes can see. The app asks Google only for the `drive.appdata` scope: it can create, read, update and delete its own configuration data in that hidden folder. It cannot see, read or change any of your other Drive files. Sign-in is handled by Google under the [Google Privacy Policy](https://policies.google.com/privacy). Carina Apps does not get a Carina account and does not receive your Google password.
- **A file or folder you pick.** For example a file in a folder that Google Drive for desktop, Dropbox or another service already keeps in sync. The app writes the same encrypted file to the location you choose. What happens to that file afterwards is covered by that service's policy.

**How to turn Sync off and delete the synced copy.**

- Turn Sync off in Settings. The app will stop uploading.
- Your data remains on each device until you delete it there, clear the app's storage, or uninstall the app.
- If you used Google Drive: in Drive, go to Settings → Manage apps → Carina Notes → Delete hidden app data. You can also revoke the app's access in your Google Account under Security → Third-party access.
- If you used a file you picked: delete that file in the folder you chose.

## Permissions

- **Internet:** added by Google Play Billing, used to process and check the optional Pro purchase. If you turn on Google Drive sync, the app also uses it to upload and download the encrypted sync file in your Drive.
- **Biometric / fingerprint (optional):** used only if you turn on the app lock, and only to ask Android whether the unlock check passed. The app never sees or stores biometric data.

The app does not access your contacts, location, camera, calendar, files (other than a backup, import or sync file you pick) or any other app's data.

## Children

The app collects no data from anyone, including children. It is not directed at children.

## Changes

If this policy changes, the updated version will be published at this address with a new effective date.

## Contact

Questions: austin@younggraphix.com
