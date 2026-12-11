# secret santa

A little hand-drawn Secret Santa site. Add everyone's names, draw, and send each person their own private link. They scratch the card to find out who they're gifting.

Everything lives in one file (`index.html`), so there's nothing to install or build.

## Put it on GitHub Pages

1. On GitHub, create a new **public** repository called **`secret-santa`**.
2. Click **Add file → Upload files**, drag in `index.html`, `preview.png` and this `README.md`, then **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **`main`** and **`/ (root)`**, then **Save**.
4. Wait a minute or two, then open **https://amymainali.github.io/secret-santa/**

## Good to know

- The links you copy use whatever address the site is hosted at, so they'll start with your GitHub Pages address automatically.
- The repository name matters for the link preview. When you share a link in WhatsApp, Messenger and similar apps, they show `preview.png`. Its address is set in `index.html` as `https://amymainali.github.io/secret-santa/preview.png`. If you name the repository something else, change `secret-santa` in that line to match.
- Names and the draw are saved in your browser, so you can close the tab and come back to copy links again. "start over" clears them.
- Each person's match is scrambled into their link, so nothing is stored on a server.
