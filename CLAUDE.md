# CLAUDE.md — getinvoke.dev (Site Repo)

## What This Is

Marketing site and blog for **Invoke** — a voice-to-prompt desktop app for developers. This repo is the **website only**. The app code lives in a separate repo (`zmroth/invoke`) managed by a different Claude Code session (the "builder").

**Do NOT edit app code.** This session owns the site. The builder owns the app.

## Repos

| Repo | Purpose | Who owns it |
|------|---------|-------------|
| `zmroth/getinvoke.dev` | Landing page + blog (this repo) | This CC session |
| `zmroth/invoke` | Desktop app (Python) | Builder CC session |

The app repo is cloned at `/home/zachroth/invoke` for reference (reading icons, checking features, verifying claims like trial behavior), but **do not commit or push to it**. Read-only.

## Hosting & Deployment

- **Platform:** GitHub Pages (auto-deploys on push to `main`)
- **Domain:** `getinvoke.dev` (custom domain via CNAME file)
- **DNS:** 4 GitHub Pages A records + `www` CNAME → `zmroth.github.io`
- **SSL:** Automatic via GitHub Pages
- **Jekyll:** Enabled (GitHub Pages processes `_config.yml`, `_layouts/`, `_includes/`, `_data/`, `_posts/`; whitelisted plugins only)
- **No build step** — just push HTML/Markdown, GitHub builds it
- **Local build check:** no ruby installed — `docker run --rm -v $(pwd):/srv/jekyll jekyll/jekyll jekyll build`

## Site Structure

```
getinvoke.dev/
├── index.html              # Landing page (single file, embedded CSS/JS; front matter `layout: null` so Liquid runs)
├── _config.yml             # Jekyll config (permalink, topics map, defaults)
├── _layouts/
│   ├── post.html           # Blog post layout (dark theme, end-of-post CTA buttons)
│   └── listing.html        # Listing layout (used by /learn/ + topic hubs)
├── _includes/
│   ├── ga4-consent-head.html  # CSP meta + gtag + delegated click tracking (in <head> of EVERY page)
│   └── cta.html            # In-post CTA box; `variant="screenshot"` param for image-paste cluster
├── _data/
│   └── faq.yml             # SINGLE SOURCE for all FAQ content (11 items)
├── _posts/                 # 29 posts (YYYY-MM-DD-slug.md)
├── download/index.html     # /download — installer CTA + trial-expired strip + #buy section + activation steps
├── thank-you/index.html    # /thank-you — post-checkout page, fires GA4 purchase from ?p= param
├── faq/index.html          # /faq — full FAQ page + FAQPage JSON-LD (both loop over _data/faq.yml)
├── learn/
│   ├── index.html          # Blog listing (/learn/), all posts
│   ├── voice-coding/       # Topic hub
│   ├── whisper/            # Topic hub
│   └── comparisons/        # Topic hub
├── privacy/ terms/ refund/ # Legal pages (refund = 30-day money-back)
├── 404.html                # Custom 404
├── CNAME                   # Custom domain: getinvoke.dev
├── robots.txt sitemap.xml  # SEO plumbing (sitemap is static — add new pages manually)
├── favicon.ico favicon-32.png apple-touch-icon.png icon-nav.png icon-192.png icon-512.png og-image.png
├── INVOKE-PRODUCT-PLAN.md  # Product plan (excluded from Jekyll build)
└── docs/superpowers/       # Design specs (excluded from build)
```

## The Landing Page (index.html)

Single-file HTML with embedded CSS and JS. No framework, no build tools. Title: `Voice to Text for Developers, $49 Once | Invoke` (every page title on the site ends with ` | Invoke`; keep post titles <=51 chars so the total stays under 60). Sections in order:

1. **Nav** — Logo (icon-nav.png + "invoke"), Learn, Features, Pricing, GitHub, "Download free" CTA
2. **Hero** — h1, subtitle, primary "Download free" → `/download/` + ghost → `#pricing`, trial note
3. **Terminal demo** — Animated terminal: invoke run → transcribe → reformat → paste; ends with `Pasted at cursor (243ms)` and the prompt landing at a `claude >` prompt (~12s cycle)
4. **Problem section** — "You think at 150 WPM. You type at 40."
5. **How it works** — 3-step flow (hold key → speak → auto-paste)
6. **Features grid** — 6 cards (local GPU, sub-second, auto-paste, AI reformatter, modes, no subscription)
7. **Comparison table** — Invoke vs Wispr Flow vs SuperWhisper vs Voibe
8. **Pricing** — Two cards: Invoke ($49) and Invoke+ ($79) → LemonSqueezy checkout; "try free for 7 days" links under both
9. **FAQ** — Liquid loop over `_data/faq.yml` (`<details>`/`<summary>` accordion) + pointer line to /faq/
10. **Bottom CTA** — "TRY IT NOW" download/pricing buttons
11. **Footer** — Logo, Releases, FAQ, Twitter/X, Contact, Privacy, Terms, Refunds

### Key Technical Details

- **Font:** JetBrains Mono (Google Fonts)
- **Color scheme:** Dark (#09090b bg, #fafafa text, #22c55e green accent)
- **CSS variables:** `--bg`, `--text`, `--green`, etc. in `:root`
- **Scroll animations:** `.reveal` class + IntersectionObserver (elements start at `opacity: 0`, fade in on scroll)
- **Terminal animation:** JavaScript-driven, single-phase ~12s cycle, types/fades lines sequentially
- **Responsive:** 600px breakpoint, mobile hides most nav links
- **No forms anywhere** — the Formspree waitlist era is over; every CTA is a plain `<a>`

### CDP Screenshots

The site can be screenshotted via headless Chrome with CDP on port 18800 for verification. Nothing runs on 18800 by default — launch it from the puppeteer cache (`~/.cache/puppeteer/chrome/linux-*/chrome-linux64/chrome`) with `--headless=new --remote-debugging-port=18800 --remote-allow-origins='*'` (Chrome 111+ rejects websocket clients without the origins flag). Drive it with python3 + `websocket-client` (installed). When using CDP:
- Must inject JS to force `.reveal` elements visible (IntersectionObserver doesn't fire in headless)
- Start a local HTTP server to serve the files (or use `file:///` URLs)

## Analytics / GA4 Event Taxonomy

- **Property:** GA4 `G-6TH81W7C68`, loaded on every page via `_includes/ga4-consent-head.html`
- That include also carries the **CSP meta tag** — `connect-src` must keep `https://api.github.com` (the /download version/size fetch) and the google-analytics/googletagmanager hosts, or things silently break
- The inline `function gtag(){dataLayer.push(arguments)}` stub means ad blockers never throw; `window.dataLayer` doubles as a local test harness (click, inspect pushes)
- **One delegated capture-phase click listener** in the include handles ALL link tracking. Never add inline `onclick=` gtag handlers — tag links with data attributes instead (both at once = double-fire):
  - `data-loc` — location (falls back to `body`, which auto-covers markdown links in post bodies)
  - `data-variant` — `primary` | `ghost` | `text`
  - `data-buy="invoke|invoke_plus"` — forces `begin_checkout`
  - `data-cta` — forces `cta_click`, value becomes `dest`
- **Href inference** (untagged links still tracked): `lemonsqueezy.com/checkout` → `begin_checkout` (UUID `cc4c5a99` = invoke_plus); `invoke-releases/releases` → `download_click`; href starts with `/download` → `cta_click`
- **Events:**

| Event | Params | Fires on |
|---|---|---|
| `cta_click` | location, variant, dest | any link toward /download or tagged `data-cta` |
| `download_click` | location | GitHub Releases links (the real "got the installer" proxy) |
| `begin_checkout` | product, location, value, currency, items[] | LemonSqueezy checkout links |
| `purchase` | transaction_id, product, value, currency, items[] | /thank-you/ page load (from `?p=` + `&o=`), deduped via localStorage |

- **Location values in use:** `home_nav`, `home_hero`, `home_pricing`, `home_pricing_trial`, `home_bottom`, `dl_hero`, `dl_steps`, `dl_buy`, `dl_expired_strip`, `post_end`, `post_inline`, `post_inline_screenshot`, `listing_bottom`, `faq_bottom`, `nav`, `footer`, `body`
- **GA4 admin state:** key events, custom dimensions (location/variant/product/dest), and the `lemonsqueezy.com` unwanted-referral were configured in the GA4 UI by Zach on 2026-08-05. If events look wrong, suspect the site code first, not missing admin config.
- **Ad-blocker caveat:** this audience runs uBlock — GA is a floor. Ground truth = GitHub asset download counts + LemonSqueezy orders

## Payment / Checkout

- **Provider:** LemonSqueezy
- **Store ID:** 314146
- **Invoke ($49) Product ID:** 1152282 (LIVE) — was 887386 (test, retired 2026-06-17)
- **Invoke+ ($79) Product ID:** 1152277 (LIVE) — was 887402 (test, retired 2026-06-17)
- **Checkout URLs (LIVE):**
  - Invoke: `https://getinvoke.lemonsqueezy.com/checkout/buy/0543f805-8881-462b-b7f7-5c99d56e19c5`
  - Invoke+: `https://getinvoke.lemonsqueezy.com/checkout/buy/cc4c5a99-b4fa-4a22-bb3d-35c64249b12f`
  - NOTE: App (`~/invoke` license.py) must accept product IDs 1152282 & 1152277 or live licenses won't activate.
- **store.getinvoke.dev CNAME:** never went live — site still uses `getinvoke.lemonsqueezy.com` URLs. If it's ever swapped, update the checkout hrefs AND the href-inference string in `ga4-consent-head.html`.
- **Thank-you redirects:** each LS product redirects to `https://getinvoke.dev/thank-you/?p=invoke` / `?p=invoke_plus` (optionally `&o=[order_id]`) — that's how the purchase event knows product + value. Configured in the LS dashboard per product (done 2026-08-05, via each product's Confirmation modal → Button link).
- **Flow:** Buy → LS checkout → pays → redirect to /thank-you/?p=… (purchase event) → license key in email → paste key into the app they already installed (trial users) or download first

## Blog / Content (Jekyll)

- **Config:** `_config.yml` — permalink `/learn/:title/`, posts default to `post` layout
- **Adding a post:** Create `_posts/YYYY-MM-DD-title-slug.md` with frontmatter:
  ```yaml
  ---
  title: "Post Title"
  date: 2026-03-15
  author: Zach Roth
  layout: post
  topic: whisper        # REQUIRED — one of: voice-coding | whisper | comparisons
  excerpt: "One-line summary for listing page."
  ---
  ```
- **Post layout:** `_layouts/post.html` — full dark-theme page matching site aesthetic
- **In-post CTA:** `{% include cta.html %}` (generic) or `{% include cta.html variant="screenshot" %}` (image-paste cluster — 8 posts use it). Each variant carries its own `data-loc`, so conversion by variant is measurable in GA4.
- **Quick answers / FAQ schema:** a post's Q&A lives ONLY in its `faq:` front-matter list (`- q:` / `- a:`, both double-quoted; markdown links allowed in answers). `{% include quick-answers.html %}` renders the visible block wherever you place it in the body; `_layouts/post.html` emits `FAQPage` JSON-LD from the same list automatically. Never hand-write a `## Quick answers` markdown section — it renders its own heading and would duplicate. 14 posts use it. Note Google restricted FAQ *rich results* to gov/health sites, so the value here is machine-extractability (AI answers, other consumers), not SERP stars.
- **Closing boilerplate:** every post's pitch paragraph ends with the identical fact sentence — `Local Whisper on your GPU, Windows, $49 once. [Free 7-day trial](/download/), no credit card.` Keep the lead-in contextual per post, keep that final sentence verbatim (consistent repetition is what makes the facts retrievable).
- **Listing pages:** all use `_layouts/listing.html`. `learn/index.html` = all posts; `learn/<topic>/index.html` = one hub per topic (filters `site.posts | where: "topic"`). Pill bar + `#topic` chips link them together.
- **Topics:** defined in `_config.yml` `topics:` map (slug → pill label). `topic:` is a CUSTOM front-matter key, NOT Jekyll's `categories` — native categories can rewrite post URLs, this never does. Post URLs stay `/learn/:title/` forever. Adding a topic = `_config.yml` line + `learn/<slug>/index.html` stub + sitemap entry. Never slug a topic the same as a post title.
- **Retitling a post is URL-safe** — permalinks derive from the filename, not the title
- **Empty state:** When no posts, shows ">_" icon + "Posts coming soon"

## FAQ (single source)

- **All FAQ content lives in `_data/faq.yml`** (11 items). Edit questions/answers THERE, nowhere else.
- Rendered in two places via Liquid loops: homepage FAQ section and `faq/index.html` (which also builds FAQPage JSON-LD from the same data via `{{ item.q | jsonify }}` / `{{ item.a | strip_html | jsonify }}`).
- Answers may contain inline HTML links (stripped in JSON-LD). Use **literal em dashes**, not `&mdash;` entities, so the JSON-LD text stays clean.

## Platform Copy Policy

- **Windows is shipping.** Say so plainly.
- **macOS: SHIPPING as of v0.10.6 (2026-08-06).** Apple Silicon only (M1 or newer), arm64 — there is NO Intel Mac build, say so wherever a Mac user would otherwise be misled. Transcription runs on the M-series GPU via MLX (mlx-whisper); do NOT claim CPU fallback on Mac (that's Windows only). The .dmg is code-signed and notarized; first launch prompts for Accessibility, Input Monitoring, and Microphone. Approved phrasing: "Windows and macOS (Apple Silicon)" in prose, "Win / Mac (Apple Silicon)" in tables.
- **Linux: never promise it.** No "Linux coming soon" anywhere — copy was scrubbed 2026-08-03; don't reintroduce it. (WSL2 mentions in the Claude Code posts are fine — that's Windows.)

## SEO Keywords (Target)

High-value keywords identified for content strategy:

**Bottom of funnel:** voice to text for coding, whisper desktop app windows, local speech to text app, wispr flow alternative, superwhisper windows alternative

**Mid funnel:** voice coding tool 2026, how to dictate code, push to talk transcription app, speech to text no subscription, voice to text for cursor ai

**Top of funnel:** voice prompts for ai tools, dictation for vibe coding, ai prompt engineering by voice

**What actually ranks (as of Aug 2026):** the Claude Code problem-space posts — `/learn/screenshot-paste-claude-code-terminal/` alone is ~50% of all sessions. More posts in that cluster = the proven traffic play.

## Competitors

| Competitor | Price | Local/Cloud | Platform | Site |
|-----------|-------|-------------|----------|------|
| Wispr Flow | $12/mo | Cloud | Mac/Win/iOS | wisprflow.ai |
| SuperWhisper | $8.49/mo or $250 lifetime | Local | Mac only | superwhisper.com |
| Willow | $12/mo | Cloud | Mac/Win | willowvoice.com |
| MacWhisper | Free / $40 one-time | Local | Mac only | goodsnooze.gumroad.com |
| Talon Voice | Free (Patreon) | Local | All | talonvoice.com |

**Invoke's positioning gap:** Only tool that is local/GPU + Windows-first + one-time price + AI reformatter with project context.

## Design Aesthetic

- **Tone:** Terminal/hacker aesthetic, dark mode, restrained and precise
- **NOT:** Generic SaaS, purple gradients, Inter font, rounded-everything
- **Icon:** Dark teal (#0D1B1E) rounded rect with green (#22c55e) chevron `>` — generated programmatically from app's `installer/generate_icon.py`
- **Visual identity:** Monospace everything, green accent on dark, minimal color palette

## The Product (for reference, not for editing)

Invoke is a desktop app that:
1. Listens for push-to-talk hotkey (Mouse5, Ctrl+Shift+D, etc.)
2. Records audio while key is held
3. Transcribes locally via faster-whisper on GPU (sub-second) or CPU
4. Optionally reformats via LLM (OpenRouter, Claude CLI, Ollama) using project context
5. Auto-pastes at cursor

**Trial:** genuine 7-day full-featured trial, no credit card. At expiry the app hard-blocks and shows an activation dialog whose "Buy a license" link points at `getinvoke.dev/download` (hardcoded in shipped binaries through v0.10.6) — that's why /download has the `#buy` section and trial-expired strip. Reinstall doesn't reset the trial. Settings/history survive activation. An expired update window never disables the app.

**Current version:** v0.10.6 (Windows .exe + macOS .dmg for Apple Silicon; shutdown watchdog, platform-aware updater with per-installer SHA-256)
**Stack:** Python 3.13, faster-whisper (CUDA) / mlx-whisper (Apple Silicon), pynput, pystray, tkinter, Nuitka + Inno Setup (Win) / signed+notarized .dmg (Mac)
**Target audience:** Developers who dictate prompts into AI coding tools (Claude, Cursor, Copilot)
**Download:** github.com/zmroth/invoke-releases/releases

> The download page's `#dl-version` / `#dl-size` are hardcoded fallbacks that JS
> overwrites from the GitHub API. The API is rate-limited (60/hr per IP), so the
> fallback IS what many visitors see — **bump it on every release.**

## Owner

- **Name:** Zach Roth (zmroth)
- **Email:** zach@scrn.co
- **GitHub:** github.com/zmroth
- **Twitter/X:** @zachroth

## Rules

- **This session owns the site only** — do NOT commit to the app repo
- **Don't push without approval** — always show the diff first
- **Keep the single-file approach** — index.html is one file with embedded CSS/JS, don't break it apart
- **Match the aesthetic** — JetBrains Mono, dark theme, green accent, no emojis, terminal vibe
- **Test with CDP** when making visual changes — screenshot before and after
- **Blog posts are markdown** — keep them dev-focused, authentic, not marketing fluff
- **Favicon/icons come from the app** — use `installer/generate_icon.py` from the app repo if regenerating
- **Track via data attributes, never inline onclick** — the delegated listener in `ga4-consent-head.html` is the only tracking code
- **FAQ edits go in `_data/faq.yml`** — never edit rendered FAQ HTML directly
- **Platform copy:** Windows AND macOS (Apple Silicon, M1+) both shipping; never claim Intel Mac or Mac CPU fallback; never promise Linux
