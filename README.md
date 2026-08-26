# DIS ONLINE — Doorbell International School

**Motto:** Christ is our light  
**Repo:** https://github.com/goldberg-online/dis-online  
**Test site:** https://goldberg-online.github.io/dis-online/

[![CI](https://github.com/goldberg-online/dis-online/actions/workflows/ci.yml/badge.svg)](https://github.com/goldberg-online/dis-online/actions/workflows/ci.yml)
[![Deploy DIS ONLINE](https://github.com/goldberg-online/dis-online/actions/workflows/pages.yml/badge.svg)](https://github.com/goldberg-online/dis-online/actions/workflows/pages.yml)

## GitHub Actions deployment

Every push to `main` runs:

1. **CI** — checks the landing page exists  
2. **Deploy DIS ONLINE** — publishes the `gh-pages` branch, then tries official GitHub Pages

### One-time setup (required)

1. Open [Settings → Pages](https://github.com/goldberg-online/dis-online/settings/pages)
2. Under **Build and deployment**:
   - **Source:** Deploy from a branch
   - **Branch:** `gh-pages`
   - **Folder:** `/ (root)`
3. Save
4. Wait about a minute, then open https://goldberg-online.github.io/dis-online/

Optional: change **Source** to **GitHub Actions** so the second job in the workflow is the live publisher.

You can also run it by hand: **Actions → Deploy DIS ONLINE → Run workflow**.

## DNS for a custom domain

| Type | Host | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `goldberg-online.github.io` |

Then: Pages → Custom domain.

## Note

This Pages site is the **public test landing**. Logins, fees, and marks need a live app host (for example Vercel) later.
