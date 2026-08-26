# DIS ONLINE — Doorbell International School

**Motto:** Christ is our light  
**Test site:** https://goldberg-online.github.io/dis-online/

This repository is the **public GitHub Pages test page**.

GitHub Pages cannot run the full school system (logins, database, fees, marks). It only hosts this static test page.

## DNS (custom domain)

Use GitHub Pages IPs — not a laptop or preview address.

| Type | Host | Value |
|------|------|-------|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `goldberg-online.github.io` |

Then: GitHub → this repo → **Settings** → **Pages** → Deploy from **main** → `/` (root) → add your domain.

## Full working system

Publish the app on a host that runs Node (for example Vercel) when you are ready for live logins.
