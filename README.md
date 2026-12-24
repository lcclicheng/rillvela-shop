# shop.ernestbuilds.top — Rillvela Studio link hub & short links

A zero-dependency static site (one HTML file, no build step) that acts as the single,
permanent link for X posts. Visitors see a bilingual JP/EN link hub; short paths
redirect to the current store, so **if a storefront changes you edit one line here
instead of old X posts**.

## Files

| File | Purpose |
|---|---|
| `index.html` | Bilingual (JP/EN) mobile-first link hub. All button URLs live in the `<script id="link-config">` JSON block at the top of `<body>`. |
| `_redirects` | Short-path redirects for **Cloudflare Pages** and **Netlify**. |
| `_headers` | Security headers for Cloudflare Pages / Netlify. |
| `vercel.json` | Same short-path redirects for **Vercel**. |
| `jp/`, `en/`, `free/`, `k1-jp/`, … (31 folders) | Fallback short-link pages (meta refresh + JS) for hosts that ignore `_redirects`, such as **GitHub Pages**. Cloudflare/Netlify/Vercel keep using their 302 rules. |
| `404.html` | Unknown paths go back to the hub (used by GitHub Pages, Cloudflare Pages, Netlify). |
| `.nojekyll` | Tells GitHub Pages to publish files that start with `_` as-is. |
| `README.md` | This guide. |
| `github-about.md`, `GITHUB_ABOUT_DEPLOY.md` | GitHub About / Website / Topics kit for `lcclicheng/ai-video-frame-extractor` (notes only, not needed by the site). |

## Short links

| Short link | Goes to (current) |
|---|---|
| `https://shop.ernestbuilds.top/jp` | Japanese store — BOOTH `https://ernestli.booth.pm/` |
| `https://shop.ernestbuilds.top/en` | Global/English store — Ko-fi `https://ko-fi.com/ernestli/shop` |
| `https://shop.ernestbuilds.top/kofi` | Ko-fi store `https://ko-fi.com/ernestli/shop` |
| `https://shop.ernestbuilds.top/payhip` | Payhip store `https://payhip.com/ernestLi` |
| `https://shop.ernestbuilds.top/gumroad` | Gumroad store `https://licorice620.gumroad.com/` |
| `https://shop.ernestbuilds.top/itch` | itch.io store `https://lcclicheng.itch.io/` |
| `https://shop.ernestbuilds.top/free` | Free tools section of the hub (`/#free`) |
| `https://shop.ernestbuilds.top/checklist` | Free 15-item QC checklist (BOOTH item 9489107) |
| `https://shop.ernestbuilds.top/quicksheet` | Free 4D QC quick sheet (BOOTH item 9490896) |
| `https://shop.ernestbuilds.top/frames` | GitHub frame extractor |
| `https://shop.ernestbuilds.top/k1` | K1 section of the hub (`/#k1`) |
| `https://shop.ernestbuilds.top/k1-jp` | K1 JP on BOOTH `https://ernestli.booth.pm/items/9498883` (¥2,480) |
| `https://shop.ernestbuilds.top/k1-en` | K1 EN on Ko-fi `https://ko-fi.com/s/9af14fcb69` ($24) |
| `https://shop.ernestbuilds.top/k1-payhip` / `/k1-gumroad` / `/k1-itch` | K1 EN on Payhip `https://payhip.com/b/OqZVU` / Gumroad `https://licorice620.gumroad.com/l/nrqikk` / itch.io `https://lcclicheng.itch.io/ai-video-multi-segment-stitching-seam-drift-repair-qc-pack-k1-v20` |
| `https://shop.ernestbuilds.top/k2` | K2 section of the hub (`/#k2`) |
| `https://shop.ernestbuilds.top/k2-jp` | K2 JP on BOOTH `https://ernestli.booth.pm/items/9498891` (¥1,980) |
| `https://shop.ernestbuilds.top/k2-en` | K2 EN on Ko-fi `https://ko-fi.com/s/5091d6ff53` ($19) |
| `https://shop.ernestbuilds.top/k2-payhip` / `/k2-gumroad` / `/k2-itch` | K2 EN on Payhip `https://payhip.com/b/3UWqO` / Gumroad `https://licorice620.gumroad.com/l/txffg` / itch.io `https://lcclicheng.itch.io/k2-novel-to-storyboard-cinematic-prompt-engineering-kit-v20` |
| `https://shop.ernestbuilds.top/portfolio` | `https://portfolio.ernestbuilds.top/` |
| `https://shop.ernestbuilds.top/x` | `https://x.com/rillvela` |

Aliases: `/booth` = `/jp`, `/global` = `/en`, `/github` = `/frames`, `/k1-booth` = `/k1-jp`, `/k1-kofi` = `/k1-en`, `/k2-booth` = `/k2-jp`, `/k2-kofi` = `/k2-en`.

On GitHub Pages (`https://lcclicheng.github.io/rillvela-shop/`) the same short links work under the project path, e.g. `https://lcclicheng.github.io/rillvela-shop/k1-jp`.

Updated 2026-12-24: store and K1/K2 links moved to the new email-based storefronts. The three free BOOTH downloads (`/checklist`, `/quicksheet`, and the BOOTH frame-tool button) still point to the earlier `rillvela.booth.pm` shop, because they have not been republished on `ernestli.booth.pm` (which lists only K1 and K2).

All host redirects are **302 (temporary)** on purpose, so browsers and apps don't cache an
old store URL after you switch.

## Changing a store URL (10 seconds)

1. Open `index.html`, find the `LINK CONFIG` block, replace the URL (e.g. `"enStore"`).
   Disabled buttons or URLs containing `PLACEHOLDER` are shown greyed out as "coming soon".
2. Update the same destination in `_redirects` **and** `vercel.json` (short links are
   served by the host, not by JavaScript).
3. Update the matching fallback page too (e.g. `jp/index.html`: the `url=` in the
   `<meta http-equiv="refresh">` and the `location.replace(...)` line).
4. Re-deploy (drag the folder again, or push to Git).

## Deploy — option A: Cloudflare Pages (recommended, DNS is already on Cloudflare)

1. **Upload:** Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** →
   **Upload assets** (Direct Upload). Name the project e.g. `rillvela-shop`, drag this whole
   folder in, click **Deploy**. You get `https://rillvela-shop.pages.dev`.
   (Alternative: push the folder to a GitHub repo and connect it; framework preset **None**,
   build command empty, output directory `/`.)
2. **Custom domain:** open the Pages project → **Custom domains** → **Set up a domain** →
   enter `shop.ernestbuilds.top` → **Activate**. Because `ernestbuilds.top` is already on
   Cloudflare DNS, Cloudflare creates the record for you.
3. **Check DNS / HTTPS:** in **DNS → Records** for `ernestbuilds.top` there should be
   `CNAME  shop  →  rillvela-shop.pages.dev` (Proxied / orange cloud). If you use another
   host, add it manually. Wait a few minutes, then open `https://shop.ernestbuilds.top/`
   and `https://shop.ernestbuilds.top/jp`.

## Deploy — option B: Vercel

1. **Upload:** install the CLI (`npm i -g vercel`), run `vercel` inside this folder and
   follow the prompts (or import a GitHub repo containing it in the Vercel dashboard;
   framework **Other**, no build command).
2. **Custom domain:** Vercel project → **Settings → Domains** → add `shop.ernestbuilds.top`.
   Vercel shows the required record.
3. **DNS in Cloudflare:** **DNS → Records** → add `CNAME`, name `shop`, target
   `cname.vercel-dns.com`, set proxy status to **DNS only (grey cloud)** so Vercel can issue
   the certificate. Wait for Vercel to show "Valid Configuration", then test `/` and `/jp`.

## Deploy — option C: GitHub Pages / Netlify

See `GITHUB_ABOUT_DEPLOY.md` for the 3-step guide using `shop_redirect_release.zip`.

## Notes

- `shop.ernestbuilds.top` does not resolve yet (checked 2026-12-24 via public DNS: NXDOMAIN), so
  nothing is overwritten by deploying it.
- `ernestbuilds.top` nameservers: Cloudflare (`anuj.ns.cloudflare.com`, `ryleigh.ns.cloudflare.com`).
- Opening `index.html` directly from disk works for previewing the hub, but short-path
  redirects only work once deployed.
