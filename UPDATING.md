# Updating Mr Night's website

For Smart Techno. This guide explains how to change prices, trips, text and photos on **mrnighttourguide.com**. You don't need to install anything. Everything is done on the GitHub website, in a browser.

Read **part 1** once. It is a one-time set-up of about 30 minutes. After that, every change is **part 2**: edit one file on GitHub, save it, and the live site updates itself within about 2 minutes.

---

## How the site works (2 minutes)

- All the words, prices, photos and on/off switches are in **one file: `content/site.json`**.
- A small build program (`build.js`) turns that file into the finished website: `index.html` plus the `css`, `images` and other folders.
- The finished website is what sits on your hosting in `public_html`.

**Don't edit `index.html` on the server.** It is generated. The next update will overwrite anything you change there by hand. Always change `content/site.json` on GitHub instead.

The set-up below adds automation, so you never run the build program yourself. GitHub runs it and uploads the result to your hosting by FTP.

---

## Part 1: one-time set-up

### 1. Make your own copy of the code

The code is at https://github.com/tdrevans-aus/mr-night-site. It's public. The person who built the site doesn't maintain it, so from now on **your copy is the real one**.

1. Sign in to GitHub with an account your company controls. Ideally, create a GitHub **organisation** for Mr Night, so the site can move with him if he ever changes provider.
2. Open the link above and click **Fork** (top right) → choose your account or organisation → **Create fork**.
3. In your copy, open the **Actions** tab and click **"I understand my workflows, go ahead and enable them"**. GitHub switches automation off in new copies until you do this.

### 2. Create an FTP account for the website

In **cPanel → FTP Accounts**, create a new FTP account just for this, limited to the website's folder (usually `public_html`). A separate account means you can change its password or remove it at any time without affecting anything else.

Note down:
- **Server:** usually `ftp.mrnighttourguide.com`, or the server name shown in cPanel
- **Username:** often `something@mrnighttourguide.com`
- **Password**
- **The folder that holds `index.html`.** If the FTP account opens directly in `public_html`, the folder is `./`. If it opens one level up, it's `./public_html/`.

### 3. Give GitHub the FTP details (kept secret)

In **your copy** on GitHub: **Settings → Secrets and variables → Actions**.

Under **Secrets**, click **New repository secret** three times:

| Name | Value |
|---|---|
| `FTP_SERVER` | the FTP server, e.g. `ftp.mrnighttourguide.com` |
| `FTP_USERNAME` | the FTP username |
| `FTP_PASSWORD` | the FTP password |

GitHub stores these encrypted. Nobody can read them back, not even you, and they never appear in the code.

Then open the **Variables** tab and add any of these that differ from the defaults:

| Name | Default | When to set it |
|---|---|---|
| `FTP_SERVER_DIR` | `./public_html/` | If the folder from step 2 is different. It must end with `/`, e.g. `./` |
| `FTP_PROTOCOL` | `ftps` (encrypted) | Set it to `ftp` only if your server doesn't support FTPS |
| `FTP_PORT` | `21` | Only if your FTP uses another port |

### 4. Test it

1. In your copy, open **Actions → "Build and publish the website" → Run workflow → Run workflow**.
2. Wait about 2 minutes. A **green tick** means the site was built, checked and uploaded.
3. Open https://mrnighttourguide.com and press **Ctrl+F5** to reload without the cache. It should look the same as before.

If you get a **red cross**, click the run and then the step that failed:
- **"Upload to the web hosting"** fails: the FTP details or the folder are wrong. Check them in step 3. If the message mentions TLS, SSL or a certificate, set `FTP_PROTOCOL` to `ftp`.
- **"Build the site"** or **"Check the site"** fails: see "If something goes wrong" in part 2.

The first upload sends every file, which takes a few minutes. After that, only changed files are sent.

### 5. Optional: Pages CMS, a simple form instead of editing the file

https://app.pagescms.org shows `site.json` as a simple form with labelled fields, including on a phone. Sign in with GitHub and choose your copy of the repository. It saves to GitHub like any other edit, so the site updates automatically. You can use it yourselves, or give Mr Night access if he'd like to change things himself.

---

## Part 2: everyday changes

Every change follows the same pattern:

1. In your copy on GitHub, open **`content/site.json`**.
2. Click the **pencil icon** (Edit this file).
3. Use **Ctrl+F** to find the text you want to change, and change it.
4. Click **Commit changes…** → **Commit changes**.
5. Wait about 2 minutes. The **Actions** tab shows a yellow dot, then a green tick.
6. Check the live site, pressing **Ctrl+F5**.

### Rules for editing `site.json`

It's a JSON file, so small mistakes break it. Keep:
- **the quote marks** `"` around text
- **the commas** between items
- **the brackets** `{ }` and `[ ]`

Specifically:
- **Prices are numbers only, in quotes:** `"price": "120"`. Don't type `$` or `US$`; the site adds `US$` itself. An empty price, `"price": ""`, shows **"Message me for price"**.
- **Never invent a price.** Only use prices Mr Night has given you.
- **On/off switches** are `true` or `false`, without quotes: `"show": false`.
- **Don't type a straight double quote `"` inside text.** Use curly quotes `“ ”` instead. Apostrophes are fine.

### Change a price

There are two places, so change both:
1. **The trip cards** near the top of the page: search for the trip's `"title"`, e.g. `"title": "Temple day"`, then change its `"price"`.
2. **The "All trips" price table** further down: search for the row's `"name"`, e.g. `"name": "Small circuit"`, then change its `"price"`.

The small words after the price ("per van", "one way, per van") are the trip card's `"per"`. If it's empty, the site shows "per van".

### Change a trip's text

Search for the trip's title and change `"text"` (the description), `"note"` (the highlighted line) or `"kicker"` (the small line above the title).

`"message"` is the WhatsApp message that is pre-written when a visitor taps the button. Keep the `___` blanks for the customer to fill in.

### Add a new trip

1. Find an existing trip card in `"featured"` that is similar, e.g. `"title": "Battambang and the bamboo train"`.
2. Copy that whole block, from its `{` to its matching `}`, and paste it straight after it. **Put a comma between the two blocks.**
3. Change the copy's `title`, `kicker`, `text`, `note`, `price`, `per`, `image` and `message`.
4. `"wide": true` makes the card full width with the photo beside the text.
5. Optionally, add a matching row to the **"All trips" price table** (`"list"`) the same way.

### Add or change a photo

1. In your copy, open the right folder: **`images/night`** for Mr Night's own photos.
2. Click **Add file → Upload files**, drag the photo in, then **Commit changes**.
   - Use a lower-case file name without spaces, e.g. `koh-ker-sunset.jpg`.
   - Before uploading, resize the photo to about **1280 pixels** on its longest side. Photos straight from a phone are too large and make the site slow.
3. Edit `content/site.json` and point the trip, place or gallery item at it: `"image": "/images/night/koh-ker-sunset.jpg"`.

Other places photos appear:
- **"Places I can take you" cards** are in `"destinations"` → `"items"`.
- **The photo gallery** ("Out and about with my guests") is `"places"`. Each item is a `"name"` (the caption) and an `"image"`.
- **If a photo is badly cropped** on the site, add an entry to `"photo_positions"`, e.g. `{ "image": "koh-ker-sunset.jpg", "position": "50% 30%" }`. The first number moves the visible area left and right, and the second moves it up and down.
- **Faster loading (optional):** add smaller WebP copies named `koh-ker-sunset-480w.webp` and `koh-ker-sunset-960w.webp` next to the JPG. The site uses them automatically if they exist.
- **Photos that aren't Mr Night's own** (for example from Wikimedia Commons) must be credited in `credits.html` and `CREDITS.md`, and their licence must allow it.

### Hide something without deleting it

Many sections have `"show": true`. Change it to `false` to hide that section, and back to `true` to show it again.

### If something goes wrong

- **Red cross on "Build the site".** Usually a missing comma or quote in `site.json`. Click the failed run to see the message; it usually names the line.
- **To undo a change:** open `content/site.json` → **History** → open the last good version → copy its content back into the file and commit.
- **The live site doesn't change:** press **Ctrl+F5**, and check that the Actions run has a green tick.

### If FTP ever stops working: upload by hand

Every run also saves the finished website as a download:
1. Open **Actions** → the latest run → **Artifacts** → **website**.
2. Unzip it.
3. Upload **everything inside** to `public_html` with the cPanel File Manager, replacing the old files. Include **`.htaccess`**: its name starts with a dot, so your computer may hide it.

---

## The www redirect (included from December 2026)

**What changed.** Before, the site opened at two addresses:
- `https://mrnighttourguide.com`
- `https://www.mrnighttourguide.com`

Both showed the same page, and the address bar kept whichever one the visitor typed. Now anyone who opens the `www` address is sent straight to `https://mrnighttourguide.com`, with a permanent (301) redirect.

**Why it matters.**
- **Duplicate pages.** Google sees two addresses with exactly the same page and has to guess which one is the real one. It can show either in search results.
- **Split link credit.** When other sites, TripAdvisor or Google Business link to the site, some will use `www` and some won't. Google's ranking credit from those links is then split between the two addresses instead of all counting for one.
- **Consistency.** Visitors, link previews (WhatsApp, Facebook) and analytics all see one address.

The page already had a "canonical" tag telling Google the real address is `https://mrnighttourguide.com`, which helps. But a redirect is the standard, definitive fix, and it doesn't depend on Google following the hint.

**How it works.** These lines are at the top of the rewrite rules in **`.htaccess`**, which is part of the uploaded site:

```apache
RewriteCond %{HTTP_HOST} ^www\.(.+)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,R=301]
```

They mean: "if the address starts with `www.`, send the visitor to the same page without `www.`, on https". The rules aren't tied to the domain name, so they keep working if the domain ever changes. The SSL certificate must cover `www` as well, which it already does.

**How to check it.** Open `http://www.mrnighttourguide.com` in a private window. The address bar should end up at `https://mrnighttourguide.com/`. Or check from a terminal:

```
curl -I https://www.mrnighttourguide.com/
```

It should show `301` and `location: https://mrnighttourguide.com/`.

**When you set up Google Business Profile, TripAdvisor and so on,** always use the address without `www`: `https://mrnighttourguide.com`.
