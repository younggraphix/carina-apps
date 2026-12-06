# Carina Budget for desktop

*Version 1.2.4 · Windows, Linux, and any computer with Java 17 or later · Carina Apps*

Carina Budget for desktop works with the Android app. You can add expenses and income, import a bank or card statement, see this month's spending by category against your budgets (filter by category, and compare totals with last month), manage categories and monthly budgets, and set up monthly repeats such as rent or bills. Statement import is part of Carina Budget Pro: unlock Pro once on your phone (a one-time purchase, no subscription), then set up Sync; after a successful sync, import is available on the computer too, including later when you're offline. Optional Sync (also a Carina Pro feature, off by default) keeps the two in step through your own Google Drive. Your budget data is encrypted on the device with a passphrase only you know, then saved to a hidden folder in your Drive. Carina Apps has no servers and never sees it.

## Download

- **[Windows, portable zip](https://github.com/younggraphix/carina-apps/releases/download/v1.2.4-budget-desktop/CarinaBudget-1.2.4-windows-x64-portable.zip)** (about 111 MB). Unzip it anywhere, for example into Documents, and double-click `CarinaBudget.exe`. No installer and no admin rights are needed. Your data is stored in `%APPDATA%\CarinaBudget`.
- **[Linux, .deb](https://github.com/younggraphix/carina-apps/releases/download/v1.2.4-budget-desktop/carina-budget_1.2.4_amd64.deb)** (about 93 MB). For Debian 13 or Ubuntu 24.04 and newer. Then run: `sudo apt install ./carina-budget_1.2.4_amd64.deb`
- **[Java jar](https://github.com/younggraphix/carina-apps/releases/download/v1.2.4-budget-desktop/CarinaBudget-1.2.4-all.jar)** (about 119 MB). On any computer with Java 17 or later: `java -jar CarinaBudget-1.2.4-all.jar`

All three files are also on the [v1.2.4-budget-desktop release](https://github.com/younggraphix/carina-apps/releases/tag/v1.2.4-budget-desktop) page. This is a prototype.

## Windows SmartScreen

Windows may show a warning that the app is from an unknown publisher, because this prototype is not code-signed yet. That is expected. Click **More info**, then **Run anyway**.

## Set up sync

1. Install Carina Budget 1.2.0 or later on your phone, and this desktop app on your computer.
2. On your phone, turn on Carina Pro. Go to **Settings → Sync**, choose **Google Drive**, connect your Google account, choose a passphrase of 8 or more characters, turn Sync on, and tap **Sync now**.
3. On your computer, open Settings, choose **Google Drive**, sign in with the same Google account, enter the **same passphrase**, and click **Sync now**.
4. Google may show an "unverified app" warning. Click **Advanced** and continue. That is expected until the brand is verified.

After that, the phone syncs when you open or leave the app, and a few seconds after a change. The desktop app syncs at startup, every two minutes, after changes, and when you close it.

You can also skip Google sign-in and sync through a shared file or folder, for example a folder that Google Drive for desktop already keeps in sync. Choose **Sync file / folder** in Settings on both sides, point them at the same place, and use the same passphrase.

## Privacy

Sync is optional, off by default, and uses only the `drive.appdata` Google scope: the app can see its own hidden folder, not the rest of your Drive. To turn it off, switch Sync off in Settings. To delete the Drive copy, go to Drive → Settings → Manage apps → Carina Budget → Delete hidden app data. The [privacy policy](https://younggraphix.github.io/carina-apps/privacy/budget/) has the full details.

Questions: austin@younggraphix.com
