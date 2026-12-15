# Lights Toys Action — Master Project Handoff for Codex Astra 6.3

**Date:** December 15, 2026  
**Owner:** Chris Anastasi (`chris.stas69@gmail.com` / `lightstoysactionny@gmail.com` / `(516) 426-6794`)  
**Legal Business Entity:** Tasty Treats NYC Inc. (Franklin Square, Long Island, NY)  
**Wholesale Partner:** Happy Toys (Maspeth, Queens, NY — Mon/Wed/Fri pickup schedule)

---

## 1. Where Everything Lives
- **This Repository (Static Storefront & Playbook):**
  - Local Path: `/Users/stassm4/Archive/desktop-2026/03 Business/Lights Toys Action/website`
  - GitHub: `https://github.com/chrisstas69-cyber/lights-toys-action` (`main` branch)
  - Live Vercel Deployment: `https://lights-toys-action.vercel.app`
  - Live GitHub Pages: `https://chrisstas69-cyber.github.io/lights-toys-action/`
- **Back-Office AI Video Factory (Separate Next.js App):**
  - Local Path: `~/projects/content-forge-v3` (running locally at `http://localhost:3002`)
  - Audit Notes: `/Users/stassm4/ai-os/shared/projects/content-forge-v3.md`
  - Key Workspace URL: `http://localhost:3002/?workspace=lta&tab=auto`
- **Hermes Skills:** `~/.hermes/skills/lights-toys-action/` (`README.md`, `toy-product-scout.md`, `live-show-planner.md`)
- **NotebookLM Research Notebooks:**
  - `TikTok Shop Success Blueprint (Shop House)` (`b8e6a9a6-a643-40c7-881d-cbb7a75ff0a0`)
  - `TikTok Marketing & Growth Playbook` (`aa56004c-0ad4-4487-a6cb-1025a6a3fe8b`)

---

## 2. Hard Architecture Boundaries (Do Not Violate)
1. **Keep `lights-toys-action` as a lightweight static HTML/Tailwind/JS storefront.** Do **NOT** merge ContentForge's Next.js codebase or LiveStage into this repository.
2. **ContentForge (`~/projects/content-forge-v3`)** is strictly the back-office video factory and reads our catalog/assets (`js/products.js`, `shopify_products_import.csv`, `assets/products/`, `assets/brand/logo.png`).
3. **Zero Extra Monthly SaaS Spend ($0/mo Fixed Cost Strategy):**
   - **No Shopify for now:** Storefront stays free on Vercel. Next payment step is wiring **Stripe Checkout** directly into this static site (`2.9% + 30¢` per transaction) + **Pirate Ship** (`$0/mo`) for 4x6 thermal website labels.
   - **TikTok Shop US Seller Center (`seller-us.tiktok.com`):** Registered as `Tasty Treats NYC Inc.` / Display Name `Lights Toys Action`, currently pending **IRS Letter 147C / CP 575** upload. Once approved, link `@lightstoysaction` as Official Account and register `partner.tiktokshop.com` for a custom Seller MCP.
   - **Hold off on paid tools** (Blotato, Higgsfield monthly plans, paid Cruva Meta Ads, RapidAPI 1688/Alibaba) until revenue is flowing.

---

## 3. File Map Inside `website/`
- **Public Storefront Pages:**
  - `index.html` — Flagship storefront with official 3D neon Darren logo (`assets/brand/logo.png`), NY street-fair photos (`assets/events/`), 3-tier buying modal (`1-Piece`, `3-Pack 15% Off`, `12-Piece Box 25% Off`), cart drawer, promo codes (`TIKTOK15`, `NYPICKUP`), and Long Island `ToyStore` JSON-LD schema.
  - `shop.html` — Full 125-item searchable/filterable toy catalog.
  - `videos.html` — TikTok & video showroom (`assets/video/`).
  - `events.html` — Long Island & NYC street fairs, fireworks & tent booking page.
  - `about.html` — Brand story & Happy Toys Maspeth partnership.
- **SEO Files:**
  - `sitemap.xml` & `robots.txt` (blocks `playbook.html`, `uploader.html`, `scripts/`, `tiktok-blueprint/` from search indexing).
- **Owner Command Center & Tools:**
  - `playbook.html` — 16-step interactive launch checklist (`localStorage` persisted) with clickable How-To modals, packaging supply list, 4 scripts, 2027 AI & TikTok Shop rules, ContentForge `:3002` integration, Long Island Google SEO steps, and "Things to Do Eventually" (Blotato, Seller MCP, `Elevate & Edit`, China sourcing trip).
  - `uploader.html` — Browser-based WhatsApp & Kyte daily drop cleaner (Chinese-to-English dictionary, auto-erase SKU/price stamps, ~3.8x wholesale-to-retail pricing, CSV export).
  - `BUSINESS_AND_TIKTOK_PLAN.md` — Complete 11-section master plan (Shop House blueprints, Master Variant strategy, Higgsfield/ComfyUI hybrid, Mon/Wed/Fri Maspeth logistics, ContentForge + 3-Bot workflow, LiveStage option, Cruva Creators free workflow, and future upgrades).
- **Catalog & Automation Scripts:**
  - `js/products.js` & `js/app.js` — 125 products + 6 video reels + frontend cart/checkout logic.
  - `shopify_products_import.csv` — Master product CSV (also consumed by ContentForge).
  - `scripts/whatsapp-batch-cleaner.py` & `scripts/kyte-importer.js` — Batch image/video cleaners and catalog sync tools.
  - `tiktok-blueprint/` — Imported Shop House strategy markdowns (`prompt1`–`prompt5`).

---

## 4. ContentForge & Multi-Bot Ecosystem Status
- **ContentForge (`~/projects/content-forge-v3` at `:3002`):**
  - Already built & tested: `Auto Create` (`?workspace=lta&tab=auto`), 121-product catalog dropdown, 3 video openings from 1 upload (`1080x1920` MP4), Whisper captions, `LIGHTS TOYS ACTION` watermark, local MMAudio `+ AI SFX`, local RobustVideoMatting `Remove BG`, local ComfyUI `:8188` B-roll & Photo Carousels, `dogs` workspace, `drama` studio, and 21 MCP tools.
  - **Next Requested ContentForge Additions:**
    1. Isolated `elevate` workspace (**Elevate & Edit** — daughter's organizing & cleaning business, accessed via Tailscale from her older MacBook) + ensure `vinyl` (**Vinyl Records**) workspace is preserved.
    2. Category-agnostic **TikTok Link & Product Spy Analyzer + China Sourcing Shortlist** (with 1-click Alibaba/1688 English + Chinese search links for Chris's New Year China trip).
- **Antigravity / Hermes Bots:**
  - **Bot 1 (`lta-catalog-bot`):** WhatsApp/home plushie photo cleanup + `products.js` / CSV sync.
  - **Bot 2 (`lta-scout-script-bot`):** Toy angle sheets, 5 Parent Problem-Solver hooks, 5-slide carousels.
  - **Bot 3 (ContentForge `:3002`):** Video rendering & captions/SFX.
  - **Bot 4 (Pending IRS 147C):** Custom TikTok Shop Seller MCP (`partner.tiktokshop.com`) + `live-show-planner.md`.

---

## 5. What Codex Astra 6.3 Should Review & Audit Here
1. **Storefront & Code Quality (`website/`):** Audit `index.html`, `shop.html`, `playbook.html`, `uploader.html`, `js/app.js`, and `js/products.js` for any broken asset paths, mobile layout issues, JS errors, or SEO/accessibility gaps.
2. **Checkout Readiness ($0/mo No-Shopify Plan):** Review `js/app.js` and `index.html` checkout modal and design the cleanest **Stripe Checkout** integration (via lightweight Vercel serverless function `/api/create-checkout-session` or Stripe Payment Links) without breaking static hosting.
3. **Privacy & Repo Hygiene:** Check `.gitignore` / `.vercelignore` and verify no sensitive personal/tax docs or unused scratch files (`assets/brand/darren_attachments/`, preview JPGs) are accidentally exposed publicly.
4. **End-to-End Integration Check:** Verify that `js/products.js`, `shopify_products_import.csv`, `assets/products/`, and `assets/brand/logo.png` align cleanly with ContentForge (`~/projects/content-forge-v3`) and `playbook.html`.
