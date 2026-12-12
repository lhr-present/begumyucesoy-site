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
