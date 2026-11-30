# Friends of Ukraine website

Homepage for friendsofukraine.com: one page (`index.html`) plus an `images/` folder. It needs no build step.

## Put it on GitHub Pages
1. Create a new repository on GitHub (for example `friends-of-ukraine`).
2. Click **Add file > Upload files**, drag in `index.html`, `README.md` and the whole `images` folder, then click **Commit changes**.
3. Go to **Settings > Pages**. Under "Build and deployment", choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/friends-of-ukraine/`.

## Still to fill in
Search `index.html` for `[` to find the placeholders:
- `[PHONE]`, `[MAILING ADDRESS]` (it appears twice) and `[EIN]`
- Short descriptions for the Kozelets, Cherkasy and Zaporizhzhia partner cards

## Adding or changing photos
Put the JPG in `images/`, then add its file name to that partner's `data-photos="..."` list in `index.html`, separated by commas.
