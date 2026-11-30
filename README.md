# links

Amelia Winger-Bearskin's link-in-bio page. Hosted on Vercel; every push to `main` goes live in about 30 seconds.

## Updating it

Edit **`links.json`**, on github.com (click the file, then the pencil icon), in the GitHub mobile app, or in any editor, and commit. That's it.

- `now`: the featured card at the top (title, text, image or GIF, and up to three buttons)
- `sections`: each has a `title` and either `items` (links with a `title`, a one-line `meta` and a `url`; add `"highlight": true` to make one glow) or `chips` (short text badges)
- `photo`: a URL to a square headshot; leave it empty to show initials
- `footer`: small links at the bottom

`index.html` reads `links.json` and builds the page. You shouldn't need to touch it.
