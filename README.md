# Cornerstone & Co Development Group LLC — Corporate Website

Official company-owned static website designed for **https://cornerstoneco.dev**.

## What has been done

All web files have been transferred into the dedicated public source repository **CornerstoneCo-DevGroup/cornerstone-company-website**. They include responsive homepage, My Herbal Guide product description, corporate contact email, privacy notice, favicon, and sitemap. The site contains no embedded payment collection, server secrets, third-party trackers, or contact form. Source code is owned in the Cornerstone GitHub account.

**Publishing status:** GitHub Pages must be enabled in repository Settings. The domain and Squarespace/Google Workspace DNS records have **not** been changed.

## Publish safely (owner steps)

1. Verify the displayed corporate legal name exactly matches your registration, D-U-N-S record, and Apple enrollment information; review the company claims and privacy notice before public launch.
2. GitHub repository → **Settings → Pages** → **Build and deployment** → **Deploy from a branch**, select `main` + `/(root)`, click **Save**.
3. Confirm **Custom domain: `cornerstoneco.dev`** in Pages settings (the `CNAME` file already contains it). Complete any GitHub domain ownership verification if requested by GitHub.
4. Wait until the GitHub Pages deployment succeeds and verify the site at its GitHub-provided URL if available.
5. Only when GitHub Pages is ready, replace *website* DNS records at Squarespace: apex `@` A records → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `www` CNAME → `cornerstoneco-devgroup.github.io` (verify the hostname shown in GitHub first). Review and remove or update the old Squarespace `HTTPS` record only if it conflicts with new web service.
6. **Preserve** all Google Workspace MX, SPF, DKIM, DMARC, verification TXT, and other mail-related records; keep nameservers unchanged.
7. Confirm HTTPS, `www` redirect, homepage, privacy page, and send/receive business email. Then supply `https://cornerstoneco.dev` for Apple's organization enrollment.

## Files

- `index.html` — accessible responsive homepage, corporate introduction, approach, My Herbal Guide, and contact.
- `styles.css` — all responsive styling, no external CSS libraries.
- `privacy.html` — corporate-site-only privacy notice (not a privacy statement for My Herbal Guide app).
- `favicon.svg` — original corporate icon.
- `CNAME` — target custom domain.
- `robots.txt` & `sitemap.xml` — search engines.

**Note:** GitHub Pages deployment and DNS changes have not been executed by this source-code commit.

GitHub Pages official instructions: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
