# FarAbove.aero — Deployment Guide

Static site for GitHub Pages with Cloudflare in front for DNS, SSL, and security.

## 1. Push to GitHub

```bash
cd farabove-aero
git init
git add .
git commit -m "Initial FarAbove.aero site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/farabove-aero.git
git push -u origin main
```

## 2. Enable GitHub Pages

1. Repo → **Settings → Pages**
2. Source: **Deploy from a branch**
3. Branch: `main`, folder `/ (root)` → **Save**
4. The `CNAME` file in this repo already sets the custom domain to `farabove.aero`.
   Confirm it appears under Settings → Pages → Custom domain.
5. Check **Enforce HTTPS** once the certificate is issued (can take up to an hour).

## 3. Cloudflare setup

1. Add `farabove.aero` as a site in Cloudflare (Free plan is fine).
2. Change your domain registrar's nameservers to the two Cloudflare gives you.
3. In Cloudflare **DNS**, add these records:

   | Type  | Name | Content                | Proxy |
   |-------|------|------------------------|-------|
   | A     | @    | 185.199.108.153        | DNS only (gray cloud) at first |
   | A     | @    | 185.199.109.153        | DNS only |
   | A     | @    | 185.199.110.153        | DNS only |
   | A     | @    | 185.199.111.153        | DNS only |
   | CNAME | www  | YOUR_USERNAME.github.io | DNS only |

4. **Important — do this in order:** leave the records "DNS only" (gray cloud)
   until GitHub finishes issuing the HTTPS certificate for farabove.aero.
   Then switch them to **Proxied** (orange cloud) to activate Cloudflare's
   protection.

## 4. Cloudflare security settings

Once proxied:

- **SSL/TLS → Overview**: set mode to **Full (strict)**
- **SSL/TLS → Edge Certificates**: enable **Always Use HTTPS** and
  **Automatic HTTPS Rewrites**
- **Security → Settings**: Security Level **Medium**, enable
  **Bot Fight Mode**
- **Security → WAF**: the free managed ruleset is on by default
- Optional: **Speed → Optimization** → enable Auto Minify (HTML/CSS/JS)
  and Brotli

## 5. Adding your YouTube videos

In `index.html`, find the three iframes in the `#videos` section and replace
`VIDEO_ID_1` / `VIDEO_ID_2` / `VIDEO_ID_3` with the ID from each YouTube URL.

Example: for `https://www.youtube.com/watch?v=dQw4w9WgXcQ`, the ID is
`dQw4w9WgXcQ`, so the src becomes:

```html
src="https://www.youtube-nocookie.com/embed/dQw4w9WgXcQ"
```

Add more video slots by copying a whole `<div class="video-slot">…</div>`
block. The `youtube-nocookie.com` domain is used for better visitor privacy.

## 6. Updating the site

Any push to `main` redeploys automatically:

```bash
git add .
git commit -m "Update content"
git push
```

Cloudflare caches aggressively — after big changes, use
**Caching → Purge Cache → Purge Everything** to see updates immediately.
