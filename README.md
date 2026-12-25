# Grow8 website

The public pages for the Grow8 app: home, privacy policy, terms of use, support and open-source licences. The App Store and Google Play listings link to them, so they must stay online.

**Don't edit the pages here.** They are generated in the app repo (`../grow8`) and copied in:

```bash
cd ../grow8
npm run store   # rebuilds store/site/ from store/site-src/*.html and src/config/release.json
npm run site    # copies it here (keeps README.md, CNAME, .nojekyll, .git)
```

To change wording, edit `grow8/store/site-src/*.html`. Publisher details, emails and the policy date live in `grow8/src/config/release.json`. Open-source notices come from `npm run licenses`.

## Deploying

It's a plain static site with no build step. Each page is `<name>/index.html`, so the URLs are `/privacy/`, `/terms/`, `/support/` and `/licenses/`.

### GitHub Pages

1. Create a GitHub repository (e.g. `grow8-site`) and push this folder to `main`.
2. In the repository, go to Settings → Pages → Build and deployment: Source **Deploy from a branch**, branch **main**, folder **/ (root)**.
3. For a custom domain (recommended, e.g. `grow8.app`), enter it under Custom domain. GitHub writes a `CNAME` file, which `npm run site` keeps. Then point the domain's DNS at GitHub Pages and tick **Enforce HTTPS**.

### Netlify or Cloudflare Pages

Connect the repository, or drag this folder in. Build command: none. Publish directory: `/`.

## After the first deploy

1. Set `siteUrl` in `grow8/src/config/release.json` to the live address, with no trailing slash (e.g. `https://grow8.app`, or `https://<user>.github.io/grow8-site` without a custom domain).
2. Run `npm run store` then `npm run site` in `grow8`, and deploy again. Links in the pages, the 404 page and the store metadata all use `siteUrl`.
3. Rebuild the app: Settings → About reads these URLs at build time.
4. Open `/privacy/`, `/terms/`, `/support/` and `/licenses/` on the live site, then tick "hosted" in `grow8/store/SIGNOFF.md`.
