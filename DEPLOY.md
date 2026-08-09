# Deploy the Tripomonk movement site → GitHub Pages → www.tripomonk.com

You have 3 files to publish (all in this folder):

- `index.html`  ← the website (renamed from tripomonk-movement.html)
- `CNAME`       ← tells GitHub the custom domain (contains: `www.tripomonk.com`)
- `.nojekyll`   ← stops GitHub from post-processing the files

---

## Part 1 — Put the files on GitHub (web upload, no coding)

1. Go to **github.com** → click the **+** (top right) → **New repository**.
2. Repository name: `tripomonk-site` · visibility: **Public** · click **Create repository**.
3. On the new repo page, click **“uploading an existing file”**.
4. Drag in all three files: **index.html**, **CNAME**, and **.nojekyll**
   (if `.nojekyll` is hard to drag, it's optional — you can skip it).
5. Click **Commit changes**.

## Part 2 — Turn on GitHub Pages

1. In the repo: **Settings** (top) → **Pages** (left sidebar).
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Branch: **main** · folder: **/ (root)** → **Save**.
4. Under **Custom domain**, type: `www.tripomonk.com` → **Save**.
   (GitHub will start a DNS check — it may show a warning until Part 3 is done.)

## Part 3 — Point GoDaddy to GitHub (DNS)

1. GoDaddy → **My Products** → next to **tripomonk.com** click **DNS** / **Manage DNS**.
2. **Add** (or edit the existing `www`) record:

   | Field         | Value                                |
   |---------------|--------------------------------------|
   | Type          | **CNAME**                            |
   | Name / Host   | **www**                              |
   | Value / Points to | **YOUR-GITHUB-USERNAME.github.io** |
   | TTL           | 1 Hour (default)                     |

   > Replace `YOUR-GITHUB-USERNAME` with your actual GitHub username
   > (e.g. if your username is `vikas123`, the value is `vikas123.github.io`).
   > Do NOT add `https://` and do NOT add the repo name — just `username.github.io`.

3. **Do not touch** the existing `app` record — your web app (app.tripomonk.com) stays as-is.

4. *(Optional)* To make the bare **tripomonk.com** also open the site:
   GoDaddy → **tripomonk.com** → **Forwarding** → **Add** →
   Forward to `https://www.tripomonk.com`, type **Permanent (301)**, **Forward only**.

## Part 4 — Finish

1. Wait ~10–60 minutes for DNS to propagate (occasionally up to a few hours).
2. Back in **GitHub → Settings → Pages**, once the check passes, tick **Enforce HTTPS**.
3. Visit **https://www.tripomonk.com** — you're live. 🎉

---

## Notes

- **Updating the site later:** just re-upload a new `index.html` to the repo
  (repo → the file → pencil/edit or “Add file → Upload files” → Commit). Live in a minute or two.
- **Images:** photos currently load live from Wikimedia Commons + fonts from Google.
  They work fine on GitHub Pages. For maximum reliability (and truly your own photos),
  we can embed your trek images directly into the file later.
- **Free & HTTPS included** — GitHub Pages gives a free SSL certificate for the custom domain.
