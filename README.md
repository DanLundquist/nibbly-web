# Nibbly — website

The public site for Nibbly: a marketing landing page plus the Privacy Policy and Terms of Service pages used for App Store Connect and in-app links.

Static HTML/CSS — **no build step, no dependencies**. Each page is self-contained (CSS inlined) so it deploys anywhere and previews on its own.

## Structure

```
nibbly-web/
├── index.html      # landing page
├── privacy.html    # Privacy Policy  → /privacy
├── terms.html      # Terms of Service → /terms
├── 404.html        # not-found page
├── favicon.svg     # the score-chip mark
├── .gitignore
└── README.md
```

## Deploy (Cloudflare Pages — recommended)

1. Push this folder to a GitHub repo (e.g. `nibbly-web`).
2. Cloudflare dashboard → **Workers & Pages → Create → Pages → Connect to Git**, pick the repo.
3. Build settings:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
4. Deploy, then **Custom domains → Set up a domain** and add `nibbly.app` (or your domain). SSL provisions automatically.

### Netlify alternative
Connect the repo, set **Build command** empty and **Publish directory** to `/` (root), then add your custom domain under Domain settings.

## Stable URLs for App Store Connect

After deploy your pages live at:
- `https://your-domain/privacy.html`
- `https://your-domain/terms.html`

Put the privacy URL in App Store Connect and link both from the app's Settings screen. **Don't move these paths later** — store metadata and in-app links depend on them. (Optional: add a redirect so `/privacy` and `/terms` work without `.html` — on Cloudflare Pages add a `_redirects` file with `/privacy /privacy.html 200`.)

## Customize before launch

- **App Store / TestFlight links:** in `index.html`, the two `href="#"` buttons in the `#get` section, and the nav/`href="#get"` CTAs — point them at your real App Store listing and TestFlight invite.
- **Real screenshots:** the hero phone uses CSS-drawn mock cards as placeholders. To use real screenshots, replace the `.phone .screen` block with an `<img>` of a device frame, or swap the `.photo` gradient blocks for `<img>` tags.
- **Contact emails:** `hello@nibbly.app`, `support@nibbly.app`, `abuse@nibbly.app`, `privacy@nibbly.app` appear across the pages — set these to addresses you actually monitor.
- **Legal pages:** `privacy.html` and `terms.html` are **draft scaffolds, not legal advice.** Replace every `[placeholder]`, fill in your legal entity name/address, dates, retention periods, and processor regions, and have them reviewed. Section 5–6 of the Terms are written to satisfy App Store Guideline 1.2 (UGC moderation) — keep their substance.

## Notes

- Fonts load from Google Fonts (Bricolage Grotesque, Inter, Space Mono). To self-host for privacy/performance, download them into a `/fonts` folder and swap the `<link>` for `@font-face`.
- CSS is inlined per page for portability. If the site grows, extract the shared tokens into a `styles.css` and link it.
