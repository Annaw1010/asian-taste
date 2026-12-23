# Asian Taste order board

A live order board for Asian Taste. The front desk enters orders, the kitchen iPad sees them instantly as color-coded tickets, and the front desk hears a sound the moment food is ready or the kitchen flags a problem.

It runs free on GitHub Pages. Firebase (also free at this size) keeps every screen in sync.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app. You never need to edit it. |
| `config.js` | Your Firebase settings. You paste them in once (step 10). |
| `icon.png` | The home screen icon. |
| `firestore-rules.txt` | Security rules you paste into Firebase (step 8). |
| `README.md` | This guide. |

## Setup

### Part A. Put the site on GitHub (about 5 minutes)

1. Unzip `asian-taste.zip` (right-click, **Extract All**). Open the new folder. You should see the 5 files above, not another folder.
2. On github.com, click **+** (top right), then **New repository**. Name it `asian-taste`, keep it **Public**, click **Create repository**.
3. Click the link **uploading an existing file**. Select all 5 files in the folder (Ctrl+A) and drag them onto the page. Check the list shows plain file names like `index.html` with no folder in front. Click **Commit changes**.
4. Go to **Settings**, then **Pages** (left menu). Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**. Click **Save**.
5. Wait 1 to 2 minutes and refresh. The address appears at the top of that page: `https://YOUR-USERNAME.github.io/asian-taste/`.
6. Open it. It starts in **demo mode**, which only syncs between tabs on one computer. Try it: open two tabs, pick Front desk in one and Kitchen in the other.

### Part B. Connect all the devices with Firebase (about 10 minutes, free)

7. Go to console.firebase.google.com and sign in with a Google account. Click **Create a project**, name it `asian-taste`, turn **off** Google Analytics, and create it.
8. In the left menu open **Build**, then **Firestore Database**, then **Create database**.
   * If it asks for an edition, choose **Standard**.
   * Location: **us-east4 (Northern Virginia)** (closest to Maryland).
   * Choose **Start in production mode**, then **Create**.
   * Open the **Rules** tab. Delete everything there and paste the contents of `firestore-rules.txt`.
   * Replace `CHANGE-ME` with your own shop code. Use 10 or more letters and numbers, no spaces or slashes, and something hard to guess. Write it down.
   * Click **Publish**.
9. Click the gear icon (top left), then **Project settings**. Scroll to **Your apps** and click the **</>** (Web) button. Nickname it `asian-taste`. Leave Firebase Hosting unchecked. Click **Register app**.
10. Firebase shows a code box. Copy only the part that starts with `const firebaseConfig = {` and ends with `};`.
    On GitHub, open your `asian-taste` repository, click `config.js`, click the pencil icon (Edit), select everything, and paste the part you copied. Click **Commit changes**.
11. Wait 1 to 2 minutes and reload the site. The demo banner disappears and it asks for the shop code. Enter the code from step 8.

### Part C. Set up each device

12. **Kitchen iPad:** open the site in Safari. Tap **Share**, then **Add to Home Screen**. Open it from the new icon, enter the shop code, choose **Kitchen**, and tap the screen once so sounds can play.
    * iPad Settings, **Display & Brightness**, **Auto-Lock**, set to **Never**. Keep it plugged in.
    * Turn the iPad volume up. Sounds only play while the order board is open on screen.
13. **Front desk** (computer, phone, or tablet): open the site, enter the shop code, choose **Front desk**, and click once to turn on sound.

Every device remembers its shop code and screen type, so this is a one-time setup.

## Daily use

**Front desk**
1. Tap how the order came in: **Online** (blue), **Walk-in** (amber), **Phone** (purple), or **Beyond menu** (pink).
2. Optional: **Delivery**, **Allergy**, **Rush**.
3. Type the name, the order number (leave blank to auto-number), and what they ordered. Optional: when it should be ready.
4. Tap **Send to kitchen**.

When the kitchen finishes an order, the front desk hears a chime, the screen edge flashes green, and the order moves to **Ready for pickup**. Deliveries play a different "beep beep" and light up the car counter at the top. Tap the ticket, then **Picked up** or **Out for delivery**.

If the kitchen flags an order, a red bar appears with the reason and an alarm repeats every 45 seconds until someone taps **Got it**. The kitchen sees "Front desk saw this".

**Kitchen**
Tap a ticket, then:
* **Done** (or **Delivery ready** for deliveries) turns it green at the front.
* **Start cooking** shows the front desk it is in progress.
* **Flag a problem** sends a reason (out of an item, can't read it, allergy check, call the customer) plus a note.
* **Edit** fixes the order.

Tickets are sorted with Rush first, then by due time. The timer on each ticket turns red once an order is late (20 minutes by default). If the front desk changes an order, the kitchen hears a blip and the ticket shows **Changed**.

**Both screens**
* **Call kitchen / Call front** rings a bell on the other screen.
* **Today** shows the day's orders, counts by type, average minutes to ready, and lets you put back an order marked picked up by mistake or download the list as a spreadsheet.
* Most actions show an **Undo** button for a few seconds.
* The board starts fresh each day at 4 AM. **Today, Clear today's board** wipes it early if needed.

Keyboard shortcuts on a computer: `1` to `4` pick the order type, `D` toggles delivery, `Enter` moves to the next box, `Ctrl+Enter` sends, `/` jumps to search.

## Settings (slider icon, top right)

Screen type, English or 中文, sound on or off, volume, test sounds, when to show orders as late, kitchen text size, whether tapping a kitchen ticket opens options or marks it done right away, light or dark look, keep screen on, and changing the shop code.

## Troubleshooting

* **"That code didn't work"**: the code must match the Firestore rule exactly, and the rules must be **Published**. Check step 8.
* **Banner says config.js has a mistake**: `config.js` should contain only the `const firebaseConfig = { ... };` block. Remove any `import` lines.
* **No sound**: tap the screen once after opening the board, check the device volume, and keep the board on screen. Use **Settings, Test sounds** to check.
* **Changes on GitHub do not show up**: GitHub Pages can take a few minutes. Reload the page.
* **Internet drops**: the board keeps working and saves changes as soon as the Wi-Fi is back. The dot at the top turns orange while offline.

## Cost and privacy

Firebase's free plan allows 50,000 reads and 20,000 writes per day. A busy night with a few hundred orders and three screens uses a small fraction of that. Orders store only what you type (name, number, description). Only devices with the shop code can see them.

## Project brief

> Build a real-time order board called Asian Taste for a family-run Chinese, Japanese and Thai takeout restaurant in Sykesville, MD. It is a static site hosted free on GitHub Pages, with Firebase Firestore (free tier) syncing orders instantly between devices. There are two screens: a Front desk screen (computer, phone or tablet) and a Kitchen screen (an iPad).
>
> Front desk: pick how the order came in (Online, Walk-in, Phone, Beyond menu) with big buttons, optional Delivery, Allergy and Rush toggles, then name, order number (auto-numbered if blank), what they ordered, and an optional ready time.
>
> Kitchen: orders appear as large tickets color-coded by order type, most urgent first, with a running timer that turns red when late. Tapping a ticket offers Done, Start cooking, Flag a problem (quick reasons plus a note) and Edit. Done turns the ticket green and plays a chime at the front. Deliveries get their own car icon, sound and counter. Flags turn red and repeat an alarm until the front taps Got it. The front desk marks orders Picked up or Out for delivery.
>
> Also include undo, search, a Today summary with CSV export, a call bell between screens, keep-screen-awake, offline tolerance, English and Chinese, light and dark themes, adjustable kitchen text size, and a shop code so only staff can see orders. Deliver drop-in files plus step-by-step GitHub and Firebase setup for a non-programmer on Windows.
