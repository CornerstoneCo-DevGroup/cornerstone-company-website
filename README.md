# Cornerstone & Co Development Group LLC — Corporate Website

Official company-owned website intended for **https://cornerstoneco.dev** for business identity and Apple Developer Program organization enrollment.

## Current verified state — December 15, 2026

- [x] Public source repository: `CornerstoneCo-DevGroup/cornerstone-company-website`.
- [x] Responsive corporate homepage, privacy notice, contact and My Herbal Guide venture section.
- [x] `CNAME` is configured as `cornerstoneco.dev`.
- [x] GitHub Pages build and deployment **succeeded** on December 14, 2026: [Actions run 49340033749](https://github.com/CornerstoneCo-DevGroup/cornerstone-company-website/actions/runs/49340033749).
- [ ] **Public DNS/HTTPS verification is not yet complete.** Domain `cornerstoneco.dev` could not be resolved by an independent network check on December 15, 2026.
- [ ] Confirm Apple's organization enrollment accepts the website/domain and complete enrollment; existing company/D-U-N-S registration does not by itself prove Apple Developer membership is active.

## Critical next step — DNS at domain registrar (Squarespace)

Check DNS in the domain manager, compare it with GitHub Pages settings, and correct website DNS **only** if the records are missing or conflicting.

Proposed GitHub Pages records (from [GitHub documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)):

| Type | Host | Target |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `cornerstoneco-devgroup.github.io` |

Check for conflicting existing `@` A, ALIAS/ANAME, `www` A/CNAME and incompatible HTTPS/SVCB records before changing any of them. Preserve all Google Workspace **MX, SPF, DKIM, DMARC**, mail verification and other unrelated TXT records and keep nameservers unchanged. Do not make changes without confirming current records first.

After DNS responds, verify `https://cornerstoneco.dev/`, `https://www.cornerstoneco.dev/`, `/privacy.html`, HTTPS certificate, domain redirect behavior and successful business email send/receive.

## Apple Developer enrollment requirements

Apple requires the organization website to be **publicly available and functional** with a domain associated with the company. The enrolling individual needs signing authority; confirm company legal name and D-U-N-S details match registration. Source: [Apple's enrollment documentation](https://developer.apple.com/help/account/membership/program-enrollment/).

The remaining website issue is domain activation/verification, **not rebuilding the corporate site**.
