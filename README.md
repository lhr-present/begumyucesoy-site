# begumyucesoy.com — website project

Owner: Dr. Begüm Yücesoy Güneysu (YAKIT co-author). Work done by H. Akbulut.
Panel login: in `.env` (mode 600, never commit).

## State found 2026-12-12
- Domain registered 2025-02-10, expires 2030-02-10, registrar Realtime Register (reseller: hosting.com.tr).
- Nameservers: ns1/ns2.hosting.com.tr — but both answer **REFUSED** for the domain:
  no DNS zone exists, so there is no A record, no website and no mail on it today.
- Likely cause: the domain was bought without a hosting package, or the hosting/zone was removed.

## Next steps
1. Log in to hosting.com.tr panel → check Services: is there an active hosting package?
2. If no hosting: buy a package there (or point DNS elsewhere), which creates the zone.
3. Decide site content/structure, build, deploy.

## Hosting decision 2026-12-12
- Site source: `docs/` on `main` of github.com/lhr-present/begumyucesoy-site (public repo; free plan has no Pages for private repos).
- GitHub Pages is on, custom domain `begumyucesoy.com` (docs/CNAME). Push to main = deploy.

## DNS to add in hosting.com.tr panel (Alan adı → DNS yönetimi)
| Type  | Name | Value |
|-------|------|-------|
| A     | @    | 185.199.108.153 |
| A     | @    | 185.199.109.153 |
| A     | @    | 185.199.110.153 |
| A     | @    | 185.199.111.153 |
| CNAME | www  | lhr-present.github.io |

If the panel offers no DNS management without a hosting package, move the nameservers to a free DNS provider (e.g. Cloudflare) and add the same records there.
After DNS works: repo Settings → Pages → tick "Enforce HTTPS".

## 2026-12-12 temporary preview
DNS not set yet, so the custom domain was removed: site is at https://lhr-present.github.io/begumyucesoy-site/
When the DNS records above exist: re-add docs/CNAME (begumyucesoy.com), set the domain in repo Settings → Pages, then Enforce HTTPS.
