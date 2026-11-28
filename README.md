# ColorPop Junior privacy policy: GitHub Pages hosting

`index.html` is the app's privacy policy. It's a single static page with no scripts, trackers or external files.

## Option A: GitHub website (no terminal)
1. Sign in at github.com, click **+ → New repository**.
2. Name: `colorpop-junior-privacy`. Visibility: **Public**. Click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` and `.nojekyll`, then **Commit changes**.
   (On a Mac, press Cmd+Shift+. in Finder to see `.nojekyll`. It's optional, so skip it if you like.)
4. Go to **Settings → Pages**. Source: **Deploy from a branch**, Branch: **main**, folder **/ (root)**, then **Save**.
5. Wait 1–2 minutes. Your URL will be:
   `https://<your-github-username>.github.io/colorpop-junior-privacy/`

## Option B: terminal
```bash
cd "release/privacy-site"
git init -b main
git add index.html .nojekyll
git commit -m "ColorPop Junior privacy policy"
gh repo create colorpop-junior-privacy --public --source=. --push
gh api -X POST repos/{owner}/colorpop-junior-privacy/pages -f "source[branch]=main" -f "source[path]=/"
```

## After it's live
- Open the URL in an incognito/private window and check that it loads without signing in.
- Play Console → **Policy and programs → App content → Privacy policy**: paste the URL and save.
- Also add it to the store listing (Store settings → Privacy policy).
- When you update the policy, edit `constants/privacy.ts`, run `node scripts/export_privacy_policy.mjs`, copy the new HTML over `index.html`, and re-upload it. Keep the same URL.

Optional: to use your own domain later (e.g. `privacy.srinudola.com`), add it under Settings → Pages → Custom domain, then create a CNAME DNS record pointing to `<your-github-username>.github.io`.
