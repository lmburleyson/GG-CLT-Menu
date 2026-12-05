# Charlotte Menu · The Green Gyft

The TV menu board for the Charlotte store. Staff mark strains in or out of stock and edit prices and names. The site then exports the 1920 × 1080 PNG that goes on the TV.

**Live site:** https://lmburleyson.github.io/GG-CLT-Menu/
**Old all-stores site (unchanged):** https://lmburleyson.github.io/GG-Menu/

## Using it

The site has three tabs:

- **Stock:** tap a strain to switch it between in stock and sold out. The top card counts what's in and out. It also has the **Hide sold out on the TV** switch and a **Copy sold-out list** button for texting the order.
- **Edit:** open a section to change its title, prices, strains, types, discounts and photos. Typing saves on its own.
- **Preview:** shows exactly what the TV image will look like.

**Export PNG** at the top saves the TV image to Downloads.

Gold label and Flower prices are entered as a number of 3.5g bags (1, 2, 4, 8). The TV shows them as 3.5g, 7g, 14g and 28g.

## Sync and the store password

Every synced device shares one menu. A change on the store computer shows up on a phone within about 20 seconds, and the other way around. Devices that aren't synced still get updates, but their own changes stay on that device.

- **To sync a device:** tap **Not syncing** at the top and type the store password.
- **Manager link:** in the Sync panel, **Copy manager link** gives a read-only "What's out" page (`…/GG-CLT-Menu/#order`) with Refresh, Copy and Print.

The menu is saved in this repo on the `menu-data` branch (`menu/clt.json`, with uploaded photos in `menu/photos/`). Saving there doesn't rebuild the site. The store password locks the GitHub sync key, and the locked key is stored in `menu/lock.json`.

## Roku TV

The Roku menu app shows `menu/tv.png` from the `menu-data` branch. A GitHub job (`.github/workflows/tv-image.yml`) redraws that image after each synced change, from any device, including phones. Expect the TV to catch up within several minutes. **Export PNG** still works for the flash drive.

If the TV doesn't change, open the repo's **Actions** tab and check the latest **Update TV image** run. **Run workflow** there redraws it by hand.

If you upload a new `index.html` that changes the look, run the workflow once so the TV picks it up.

## First-time setup (once)

1. **Create the repo.** Make a new **public** repo named `GG-CLT-Menu` and upload `index.html` and this `README.md` to it.
**Add the TV image job first:** in the repo, click **Add file → Create new file**, name it `.github/workflows/tv-image.yml`, paste in the contents of `tv-image.yml`, and commit to `main`. If the repo already has a `menu-data` branch, switch to that branch and create the same file there too.

2. **Turn on Pages.** In the repo, go to **Settings → Pages → Build and deployment**. Choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
3. **Make a sync key.** On GitHub, go to **Settings → Developer settings → Fine-grained tokens**. Either edit your existing menu token and add `GG-CLT-Menu` under *Only select repositories*, or make a new token with:
   - Expiration: No expiration
   - Repository access: `GG-CLT-Menu`
   - Repository permissions → Contents: **Read and write**
4. **Connect the first device.** Open the site on the computer you normally use for Charlotte. Tap **Not syncing → First time? Use a sync key**, paste the key, and tap **Connect**.
5. **Set the store password.** In the same panel, set a password. Staff then type it once on each device.

On a browser that already used the old site, the Charlotte menu and its uploaded photos copy over automatically the first time the new site opens. The old site is not changed. On a new device, the site copies the Charlotte menu shared from the old site instead.

## Files

`index.html` is the whole app in one file: the fonts (Bricolage Grotesque for headings and prices, Outfit for body text), the photos and all the code. There is nothing to build or install.

Made with ♥ by Landyn · © 2026
