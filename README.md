# ICOTECH POS

**The Home of All Your Mobile Devices and Accessories, Etc.**

A lightweight point-of-sale web app for a mobile phone and accessories shop. It installs on a phone like an app (PWA) and works offline after the first load. It is plain HTML/CSS/JavaScript with no build step and no server.

## Features
- **Two roles:** Teller (sells) and Manager (stock, reports, staff). The first registered manager becomes the owner and sets the teller passcode; only the owner can add other managers. Tellers register with that passcode.
- **Teller:** product search and categories, cart, quantity badges, payments (cash / card / mobile money), change, receipts, hold and resume sales, void with manager passcode, discounts that need manager approval, Bluetooth or system printing.
- **Manager:** dashboard (sales, profit, trend chart, stock units and value), stock management with images and reusable categories, reports (printable), records of sales, voids and damaged goods, staff and passcode, a receipt designer (wording, logo, spacing, content to include), backup and restore, clear everything (passcode protected).
- Black-and-white theme that follows the device light/dark setting, with a red accent.

## Put it online with GitHub Pages
1. Create a new repository on GitHub (for example `icotech-pos`).
2. Upload **all files in this folder** to the repository root (drag and drop on the web page works). Keep `index.html` at the top level.
3. Open **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute your app is live at `https://<your-username>.github.io/<repository-name>/`.
5. On the phone, open that link in Chrome and choose **Install app** (or **Add to Home screen**).

Optional Android APK: paste the live link into <https://www.pwabuilder.com> and build the Android package.

## First-time setup
1. On the device you will use at the counter, open the app, go to **Sign up → Manager**, create the first manager and set the **teller passcode**.
2. Log in, then add products in **Stock** (create categories once under **Categories**).
3. Tellers use **Sign up → Teller** with the passcode, then log in to sell.

## Important: how your data is stored
- **This version starts completely empty:** no sample products and no accounts. If a device already holds data from an earlier version, the app asks once whether to **start fresh** (erase it) or **keep** it. No passwords are stored in the code or on GitHub.
- All business data (products, sales, accounts) is stored **only in the browser of the device you use**. It is **not** sent to GitHub or anywhere else.
- Each device has its **own separate data**. Phones do not sync with each other. Use **one shared counter device** for all staff, or ask for a cloud-database version.
- Clearing browser data or uninstalling the app **erases everything**. Use **⚙ → Download backup** regularly and keep the file private (it contains account details). Restore it with **⚙ → Restore backup**.
- Never commit backup files or real business data to this repository (`.gitignore` blocks them).

## Security notes
- Roles and passcodes are enforced inside the browser. A technical person with access to the device could read or change its stored data. Use only on devices you control, with staff you trust.
- Do not reuse a personal password for POS accounts.

## Forgotten passwords and passcode
- **Change your own password:** ⚙ → Change my password.
- **Teller forgot their password:** a manager opens **Staff → Reset password** and gives them a new one.
- **Manager forgot their password:** on the login page tap **Forgot password?** and enter the **recovery key** (shown once when a manager first logs in; ⚙ → New recovery key makes a fresh one). You can set a new teller passcode at the same time.
- **Change the teller passcode:** ⚙ → Change teller passcode (or Staff tab).
- **No recovery key?** There is no server to reset from. Clear this site's data in the browser (Chrome → Settings → Site settings → the site → Clear data) and start again, or restore a backup file made before the problem.

## Printing
- **Bluetooth (main way):** open the ⚙ tray and tap **Connect Bluetooth printer**, pick your receipt printer, then use **Print** on any receipt or report. Works in Chrome on Android and on computers, over https (GitHub Pages is https). Phones need a Bluetooth Low Energy (BLE) printer.
- **Classic Bluetooth printers:** Chrome can connect these only from a computer (button **Connect classic Bluetooth**, pair the printer in system settings first). On Android, pair it in system settings and use the system **Print** dialog with the printer's print service.
- **Paper width:** set 58 mm or 80 mm in the ⚙ tray.
- **Test print:** ⚙ → Test print.

## Files
`index.html` (the whole app) · `manifest.json` and icons (installable app) · `sw.js` (offline support) · `.nojekyll` (tells GitHub Pages to serve files as they are).

## Licence
No licence is included, so all rights are reserved by the owner. Add a `LICENSE` file if you want to share the code.
