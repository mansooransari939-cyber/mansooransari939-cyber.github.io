# Parking Jam Escape

A browser puzzle game. Tap a car to make it leave the parking lot. A car can only leave if the path in its direction is clear. 300 levels, with progress saved on the device.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `privacy.html` | Privacy policy page (linked from the game menu) |
| `manifest.json` | Lets the game be installed to a phone home screen |
| `icon-192.png` | App icon |
| `ads.txt` | Ad-network authorization file (must be served at the site root) |
| `LICENSE` | MIT license |

## Run locally

Open `index.html` in a browser. No build step or dependencies are needed.

## Publish on GitHub Pages (free hosting)

1. Create a new public repository on GitHub, for example `parking-jam-escape`.
2. Upload all files in this folder to the repository root and commit.
3. Go to **Settings > Pages**. Under "Build and deployment", set **Source** to *Deploy from a branch*, branch `main`, folder `/ (root)`, then save.
4. After a minute your game is live at `https://<your-username>.github.io/parking-jam-escape/`.
5. Update the placeholders in `privacy.html` (date, URL, contact email) and commit again.

## Turn on ads (AdSense, web)

Ads need an approved account. Approval is not guaranteed, and earnings depend on traffic, country and ad policy compliance. Do not click your own ads.

1. Make sure the site has real content and a privacy policy (already included). Deploy it on GitHub Pages first.
2. Sign up at https://adsense.google.com and add your site URL. Wait for approval, which can take days or weeks.
3. After approval, copy your publisher ID (`ca-pub-...`) and create an ad unit to get a slot ID.
4. In `index.html`, find the `ADS` config block and set:
   ```js
   const ADS = { enabled: true, client: 'ca-pub-YOURID', bannerSlot: 'YOURSLOT' };
   ```
5. In `ads.txt`, replace `pub-XXXXXXXXXXXXXXXX` with your publisher ID (without `ca-`), then commit. AdSense checks this file at `https://<your-site>/ads.txt`.
6. Update `privacy.html` if you serve ads to EU/UK users. Google requires a consent message (CMP) there.

### Rewarded "revive with video"

The "Revive with video" button calls `openAd()`. Right now it shows a test box. AdSense on the web does not provide rewarded video, so for real rewarded ads you need another provider (for example Google AdMob, which works in Android/iOS app wrappers such as Capacitor or Trusted Web Activity, or a web rewarded-ad network). Replace the body of `openAd` with that provider's code. It must call `done()` only after the ad finishes.

## Privacy

Progress and score are kept in the browser's local storage on the player's device. The game collects no accounts or personal data itself. Ad providers may use cookies and identifiers as described in `privacy.html`.

## License

MIT. See `LICENSE`.
