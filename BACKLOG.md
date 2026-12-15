# SummitCams Backlog

Single source of truth for deferred work and current live state.
Repo: `github.com/ajbalbirnie/summitcams` · Live: `https://www.summitcams.live` (push to `main` = production deploy).

## Current live state (2026-12-14)

- **23 snow stake cameras across 21 Colorado ski resorts** (all 23 live; 22 `validated`, 1 `untested`: Ski Cooper HLS stream).
- **18 of 23 cameras paired with hourly USDA NRCS SNOTEL telemetry** (3-hour median smoothing); Aspen Snowmass (×4) and Sunlight stay on elevation-adjusted Open-Meteo because the nearest SNOTEL stations are 11–19 miles away in other drainages.
- **14 of 21 resorts show officially verified daily stake clear times**; the remaining 7 do not publish a fixed clear time.
- **Direct browser loading (`direct: true`)** for `watch.hdrelay.io` cams (Arapahoe Basin, Eldora) so Cloudflare datacenter-IP rules never 403 them via Vercel.
- **Full SEO + LLM-referral architecture live**: `/epic`, `/ikon`, `/independent`, 21 `/resort/[slug]` pages, `/resorts` directory & FAQ, JSON-LD across all routes, 27-URL `sitemap.xml`, crawler-open `robots.txt` (including `/api/cam`), `/llms.txt`, and `308 Permanent Redirect` on apex.
- **TV View (`/whiteroom`)**: Spotlight / Quad / 3×3 full-bleed castable wall for Apple TV, AirPlay, and Chromecast.
- **Next.js 16.5.0**, `960px` WebP CDN proxy (`s-maxage=120, stale-while-revalidate=7200`), 60s ISR.

## Open quick checks

1. **Off-site indexing (AJ):** Submit `https://www.summitcams.live/sitemap.xml` in Google Search Console and Bing Webmaster Tools; one organic `r/COsnow` share on a powder morning.
2. **Ski Cooper daylight eyeball:** Confirm `https://skicooper.com:8443/stake/` shows the real snow stake in daylight, then flip `verification: "untested"` → `"validated"` in `app/cams.js`.
3. **Optional Vercel DNS badge cleanup:** Update Squarespace A/CNAME records to Vercel's newer recommended values if you want the yellow `DNS Change Recommended` badge cleared in Vercel Dashboard (no functional impact).
4. **Optional disk cleanup:** Delete stale `~/Downloads/summitcams 2/3/4` + `summitcams*.zip` copies when convenient (AJ's call).

## Backlogged (not scheduled)

- **24-hour snow-stake timelapse ("Watch last 24h"):** Capture frames every 15–30 minutes via a free GitHub Action (public repo; note 60-day inactivity pauses crons) into Vercel Blob so visitors can scrub an overnight storm loop on each stake. Revisit once winter traffic grows.
- **Accounts (Phase B decision gate):** Only if cross-device sync or snowfall-alert demand appears. Plan: Supabase free tier, magic-link auth, `user_cam_prefs (user_id, cam_id, rank, hidden)`, migrate `localStorage` on first login.
- **Snowfall alerts:** Push/email trigger when a pinned stake hits e.g. 6"+ overnight.
- **Monarch 2nd stake cam:** `webcam.io` `9RmqeM` ("Storm Cam", Butterfly marker) — decide if two Monarch stakes is worth adding.
- **Storm Mode:** Co-design with AJ before building anything (skip solo designs).
- **Commercial / sponsor gate:** Before any ads, affiliates, or sponsor money, move to Open-Meteo's paid key and recheck each proxied host's terms. A tip jar does not trigger this.
- **Telegram alerting:** Dormant in code; AJ deprioritized (do not re-pitch).
- **i70cams:** Separate project idea (CDOT COtrip corridor traffic cams); backlogged (do not raise unless AJ does).

## Reference: verified-live cams deliberately NOT added (stake-only rule)

- **No public snow stake webcam:** Wolf Creek (scenic/lift cams only), Granby Ranch (base/lift cams only), Echo Mountain (base/park cams only), Silverton Mountain (no webcam), Kendall Mountain (no webcam), Howelsen Hill (no official stake cam), Hesperus (closed since 2023).
- **Scenic resort cams skipped:** Monarch Pioneer/Sundeck/Pano Flats, Crested Butte Base/Paradise/Umbrella Bar, Telluride Plaza/Bon Vivant/Hoot Brown/Joint Point, Wolf Creek Summit, Loveland Basin/Chair 1/Ptarmigan/Valley, Aspen Verkada lift cams (domain-locked).

### Platform-follows-ownership cheat sheet
- Vail Resorts → `cache.snow.com` / `brownrice.com` · POWDR → `hdrelay.com` / `watch.hdrelay.io` · Alterra → YouTube Live · Independents → verify per resort.
- `brownrice` universal snapshot: `{player|liveN}.brownrice.com/snapshot/<name>`
- `ipcamlive`: request the alias `snapshot.php` URL and follow redirects (stream IDs rotate).
- `Powderhorn`: if `b16.hdrelay.com` ever rotates, re-fetch host from `manage.hdrelay.com/player/<playerid>`.

## Done archive

- **2026-07-12:** Flavorbasin label fix, cache-buster bucketing.
- **2026-07-13:** Registry (`app/cams.js`), `/api/status`, `/api/health`, off-season UI, Tier 1–3 cams, `localStorage` favorites/hide, `/api/snow`, PWA manifest, `next/font`, `/whiteroom` TV wall.
- **2026-10-18–19:** Full adversarial review fixes, dead cam URL replacements, sharp WebP/JPEG proxy, mobile-first redesign, pass filter, Vercel Analytics.
- **2026-12-03:** Alpine charcoal redesign, USDA SNOTEL integration (16→18 cams), Breck/A-Basin/Eldora/Crested Butte/Beaver Creek stake rescues, Granby/Wolf Creek non-stake removals, TV View v2 (Spotlight/Quad/3×3 + AirPlay safe areas), OG preview cards & PWA icons, Next.js 16.5.0 upgrade, 308 apex redirect, full SEO/GEO suite (`/epic`, `/ikon`, `/independent`, 21 `/resort/[slug]`, `/resorts`, JSON-LD, 27-URL sitemap, `/llms.txt`), 14 verified clear times.
- **2026-12-14:** Switched `watch.hdrelay.io` cams (A-Basin, Eldora) to `direct: true` browser loading to eliminate Cloudflare AWS-IP 403s; added McCoy Park (Beaver Creek) & Tower (Steamboat Summit) SNOTEL pairings; updated git remote to `ajbalbirnie/summitcams`.
