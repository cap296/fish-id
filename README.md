# Georgia Fish ID (web app)

A pocket field guide for Georgia freshwater fish: 45 species with official Georgia DNR write-ups, an
"Identify" helper, a catch log, the state regulations PDF, light and dark mode. It runs in Safari on iPhone,
can be added to the Home Screen like an app, and needs no Apple developer account and no App Store.

## What is in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app (code, fish pictures and species text in one file). |
| `icon.png` | The Home Screen icon. **Replace this with your own** (see step 5). |
| `GeorgiaRegulations.pdf` | The official regulations guide (opened from the Rules tab). |
| `manifest.webmanifest` | Tells the phone this is an installable app. |
| `sw.js` | Lets the app work offline after the first visit. |

You never need to edit any of these to use the app. Keep all five files together in one folder.

## 1. Try it on your Mac

1. Unzip, so you have a folder called `GeorgiaFishID-Web`.
2. Open **Terminal** (press Cmd + Space, type Terminal, press Return).
3. Type `cd ` (the letters c, d, then a space), drag the `GeorgiaFishID-Web` folder into the Terminal window, and press Return.
4. Type this and press Return:
   ```
   python3 -m http.server 8080
   ```
   (If macOS offers to install "command line developer tools", click Install, then run the line again.)
5. Open Safari on your Mac and go to **http://localhost:8080**.
6. To stop the server, click the Terminal window and press Control + C.

Opening `index.html` by double-clicking mostly works too, but offline support and saving only behave properly when the app is served over http, as above, or hosted (step 3).

## 2. Try it on your iPhone while testing

1. Keep the Terminal server from step 1 running. Your iPhone must be on the **same Wi-Fi** as the Mac.
2. In a second Terminal window run `ipconfig getifaddr en0`. It prints an address like `192.168.1.23`.
3. In Safari on the iPhone, go to `http://192.168.1.23:8080` (use your address).

This is for testing only. Offline mode needs https, which hosting (next step) provides.

## 3. Put it on the internet (free, so your family can use it)

Your phone needs a real web address. Two free ways:

### Option A: GitHub Pages (recommended, permanent)
1. Make a free account at github.com.
2. Click **+** (top right) then **New repository**. Name it `fish-id`, choose **Public**, click **Create repository**.
3. Click **uploading an existing file**. Open your `GeorgiaFishID-Web` folder, press Cmd + A, and drag **the files** (not the folder) into the browser. Click **Commit changes**.
4. Go to **Settings > Pages**. Under "Build and deployment" set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**, and click **Save**.
5. After a minute or two the page shows your address, like `https://YOURNAME.github.io/fish-id/`.

GitHub Pages is free for public repositories. Public means anyone with the address could open the app. That is fine here, because the app contains no personal information and your catch log never leaves your phone.

### Option B: Netlify Drop (fastest)
1. Go to **app.netlify.com/drop** and drag the `GeorgiaFishID-Web` folder onto the page.
2. You get a live `netlify.app` address right away. Without an account, the site is deleted after about an hour, so **sign up for a free account and claim it** before then.
3. Make sure the project is set to public, otherwise your family can't open it.

## 4. Install it on iPhone

1. Open your address in **Safari** (it has to be Safari, not another browser).
2. Tap the **Share** button (square with an arrow), then **Add to Home Screen**, then **Add**.
3. Open the app from the new icon. Use the first launch with a signal, so the app can save itself for offline use. Then it works with no signal, and logging catches never needs a connection.
4. In the **Rules** tab, tap **Save PDF for offline use** to keep the regulations on the phone.

Share the same address with family. Each person adds it to their own Home Screen and has their own separate catch log.

Important: saved data belongs to the web address. If you later move the app to a different address, install from the new one and use Restore (step 6) to bring your log across.

## 5. Use your own icon

1. Make a **square PNG**, 512 x 512 pixels or bigger (1024 is ideal). Don't round the corners or leave transparent areas, because iPhone adds its own rounding.
2. Name it exactly `icon.png` and replace the one in this folder.
3. Upload it again (step 3: GitHub **Add file > Upload files**, or re-drop the folder on Netlify).
4. On a phone that already has the app, delete the Home Screen icon and add it again to see the new icon.

## 6. Keep your catch log safe

Catches are saved on the phone, and they survive restarting the phone and closing the app. Safari can still
erase website data if you clear it (Settings > Safari > Clear History and Website Data), if you delete the
Home Screen app, or if the phone runs very low on storage. A web page can't prevent that, so the app gives you a backup file:

- **Back up**: Catches tab > **Back up**, then in the share sheet choose **Save to Files** (iCloud Drive is best, because it survives losing the phone). The app reminds you when there are catches that aren't backed up yet.
- **Restore**: Catches tab > **Restore**, then pick the saved `.json` file. It adds any missing catches and never creates duplicates. Use this on a new phone, or after the data was cleared.

A good habit: tap Back up after each fishing trip.

## 7. Updating later

- **New season's regulations PDF:** replace `GeorgiaRegulations.pdf` with the new one, keeping the same file name, and upload it. On each phone, open Rules and tap **Save PDF for offline use** again.
- **A new version of the app:** upload the new `index.html` and `sw.js`. Phones pick it up the next time they open the app with a signal.
- **Page jumps in the PDF:** the Rules tab links to certain pages (for example Freshwater fishing rules, page 64). Those page numbers match the 2026-2027 guide. A new season's guide may be laid out differently, and the links open the PDF at the same page numbers. In that case the link may land on a different section, and you can scroll to the right place.

## Credits

Species write-ups: Georgia Department of Natural Resources, Wildlife Resources Division
(georgiawildlife.com/fishing/identification). Artwork: Duane Raver / U.S. Fish & Wildlife Service; black bass by
Joseph R. Tomelleri. Unofficial family app. Always check current regulations before you fish.
