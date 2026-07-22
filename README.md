# Voya Pack marketing & legal site

Plain HTML + CSS, no build step, no framework, no dependencies. Five pages
sharing one stylesheet (`assets/style.css`) and one favicon
(`assets/favicon.svg`).

```
/
├── index.html      Landing page (marketing URL)
├── support.html    Support page (support URL)
├── privacy.html    Privacy Policy (privacy policy URL)
├── terms.html      Terms of Service
├── contact.html    Contact page
└── assets/
    ├── style.css
    └── favicon.svg
```

## Why plain HTML instead of Next.js/React

For a five-page static site with no dynamic data, no forms with backend
logic, and no CMS, a framework adds a build step, a `node_modules` tree, and
future upgrade burden for zero functional benefit. Plain HTML:

- Loads faster (no JS framework to download/hydrate)
- Has nothing to break on a dependency bump
- Is deployable anywhere, instantly, for free
- Is trivially editable by anyone who can edit a text file

This mirrors the approach taken for the [CheckMate marketing
site](https://github.com) — same structure, same reasoning, just re-skinned
for Voya Pack's brand (indigo/blue instead of mint/gold) and rewritten
copy/legal content for what this app actually does and collects.

## Deploying

Any static host works. Three good free options:

**Vercel** — `npx vercel` from this directory, or connect the repo in the
Vercel dashboard and set the root directory to this folder. Zero config
needed (no `vercel.json` required for a plain static site).

**Netlify** — drag this folder into the Netlify dashboard, or connect the
repo and set the publish directory to this folder.

**Cloudflare Pages** — connect the repo, framework preset "None," build
command empty, output directory `/`.

All three give you free HTTPS, a global CDN, and a `*.vercel.app` /
`*.netlify.app` preview URL immediately — point your real domain at it
once you're ready.

## Launch checklist

**Still placeholder — search for these strings and replace them everywhere they appear:**

| Placeholder | Where | Replace with |
|---|---|---|
| `voyapack.app` | Every `.html` file (canonical links, Open Graph/Twitter URLs, footer copyright is fine as-is) | Your real registered domain, once purchased |
| `support@voyapack.app` | Every `.html` file (mailto links) | Your real support inbox, once the domain/email is set up |
| `apps.apple.com/app/idXXXXXXXXXX` | `index.html` (two buttons) | Your real App Store URL once the app is approved |

**Also still missing, not placeholders:**
- Real app screenshots — every `phone-shot` box in `index.html` is a gray
  placeholder. Drop screenshots into `assets/screenshots/` and swap them in
  the same way CheckMate's site does (see that repo's `index.html` for the
  exact pattern: an `<img>` with `object-fit:cover` inside the
  `.phone-shot`/`.spotlight` containers).
- `assets/og-image.png` was generated from `assets/og-image-source.html` via
  headless Chrome (`"/Applications/Google Chrome.app/Contents/MacOS/Google
  Chrome" --headless --disable-gpu --screenshot=assets/og-image.png
  --window-size=1200,630 file:///path/to/og-image-source.html`) — it's
  text-forward for now since real screenshots weren't ready. Worth
  regenerating with real screenshots once available.
- A real legal entity name if you've incorporated (currently the policies
  just say "Voya Pack").
- Governing law is set to the Commonwealth of Massachusetts (`terms.html`
  §10, `privacy.html` doesn't specify a governing-law section but assumes
  US operation) — update if that's not accurate.
- Subscription pricing/plan names in `terms.html` §5 are written generically
  on purpose (no specific price or trial length asserted) since the actual
  RevenueCat/App Store Connect product configuration wasn't available when
  this was written — double check that section still matches your real
  products before submitting to App Store review.

## What makes this app's policies different from a typical marketing site

Voya Pack has **no accounts** — no login, no password, no email collection.
Identity is an anonymous UUID generated on-device and stored in Keychain.
This shapes both `privacy.html` and `terms.html` noticeably:

- No "Account Information" data category — there isn't one.
- Data deletion requests can't be looked up by email/username; the policy
  is upfront that support has to work with you to identify device-tied
  records instead.
- `privacy.html` §3 discloses **OpenAI** (itinerary documents are sent for
  parsing and packing-list generation), **Open-Meteo** (weather, no PII),
  **Unsplash** (destination photo search query only, no PII), and
  **RevenueCat/Apple** (subscription status) as the real third-party data
  flows in this app — verified against the actual iOS/backend code, not
  guessed.
- `terms.html` §5 has a full Subscriptions & In-App Purchases section
  (required by App Store Review Guideline 3.1.2 for any app with
  auto-renewing subscriptions) since Voya Pack has real RevenueCat-backed
  subscriptions, unlike CheckMate which only had a stubbed premium flag.

## Additional pages worth adding before/soon after launch

Not required by Apple, but worth having:

- **`/status`** or a status-page.io style page, once you have real uptime to report
- **`/press`** — a simple press kit (logo files, one-paragraph company description) once press inquiries start
- **Cookie/tracking disclosure** — only needed if you add a web analytics script to this *site* (the mobile app's analytics are already covered in the Privacy Policy)
- **A real testimonials/reviews section on the homepage** — add real App Store reviews once you have them, not before
