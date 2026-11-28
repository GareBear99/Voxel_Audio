# Banner Bass — $5 Lifetime Add-on

**Status: scaffolding shipped in v1.8.17. Not live for purchase yet.**

Banner Bass is a **$5 USD one-time lifetime add-on** for Voxel Audio. Pay once, keep it forever — no subscription. It sits alongside the existing tiers (Free / $3 USD/month / $7 USD/month); it is an add-on, not a fourth tier, and it does not change any export quota.

## ⚠️ Open question — Banner Bass exact behavior is NOT defined

**"Banner Bass" appears nowhere in the repo and Gary has not defined what it does.**

No file, doc, comment, or README in Voxel Audio defines "Banner Bass" or a "banner" feature. The word "bass" in the codebase refers only to the low-frequency band of the audio visualizer (bass/mid/treble), not to a product feature.

What this build ships is the **scaffolding around the most sensible interpretation**: a $5 one-time add-on that unlocks the Banner Bass feature, with a purchase flow, a license-key unlock, and Google sign-in. **Do not present that interpretation as Gary's definition.** Gary still needs to define:

1. What Banner Bass actually does in the app (what the buyer gets).
2. Whether it changes exports (watermark? a visual treatment? an export option?) or is account-only.
3. The public copy for the GitHub.io page (the page currently says the feature is still being defined).

## What was built (v1.8.17)

### In-app (`index.html`)
- **Banner Bass section in the export panel**: "Get Banner Bass — $5 Lifetime" button, license-key input + "Unlock with License Key" / "Lock Banner Bass" buttons, live locked/unlocked state.
- **License-key entitlement** (`bannerBassUnlocked`, localStorage `voxel_audio_banner_bass_unlocked_v1`), same pattern as the existing admin watermark unlock. Dev key: `VOXEL-AUDIO-BANNER-BASS`. The key check is a **development scaffold only** — production license verification must happen server-side.
- **Stripe-ready checkout stub** (`openBannerBassCheckout`, `STRIPE_CHECKOUT_ENABLED=false`, `BANNER_BASS_STRIPE_PRICE_ID=''`). The Buy button is live in the UI but checkout is disabled until Stripe is connected; it shows a "not live yet — no payment is taken" message and opens the Banner Bass docs.
- **Google Auth scaffold**: Google Identity Services script loaded in `<head>`; "Sign in with Google" / "Sign out" row in the export panel; `GOOGLE_OAUTH_CLIENT_ID=''` (placeholder — no client ID yet). Sign-in decodes the ID token payload client-side for display only; production must verify the ID token server-side.
- **Entitlement flows into exports**: `bannerBassUnlocked` is recorded in the MP4 kit manifest and the vault record metadata, next to `adminNoWatermarkUnlocked`.
- **Docs overlay**: new `bannerbass` route; the `pro` pricing route now lists the add-on.
- **Footer badge**: `BANNER BASS $5 LIFETIME` next to the `USD TIERS: $0/$3/$7` badge.
- **Bug fix (found while wiring this up)**: the admin watermark unlock buttons (`Unlock No-Watermark` / `Lock Watermark`) and `loadAdminWatermarkState()` were defined but **never bound or called** — the buttons did nothing and the saved unlock was never restored at boot. They are now bound in `safeBindControls()` and loaded at boot alongside the Banner Bass / Google state.

### Public GitHub.io page (`banner-bass.html`)
- Standalone static landing page for the add-on: $5 one-time lifetime price, Google sign-in, Buy button (Stripe stub), license-key unlock. Served at `https://garebear99.github.io/Voxel_Audio/banner-bass.html` once GitHub Pages is enabled.
- The page shares the app's localStorage keys, so unlocking on the page also unlocks the app on the same site/origin.
- `.nojekyll` added at repo root so GitHub Pages serves the site as-is.

### Docs
- `docs/MONETIZATION_AND_ACCOUNTS.md` and `docs/PRO_VERSION.md`: Banner Bass add-on section added.
- `README.md`: Banner Bass listed in the pricing scaffold and the $3/$7 sections' roadmap context.

## What is NOT done (needs Gary)

1. **Define Banner Bass** — what the buyer actually gets (see open question above).
2. **Stripe** — create the Stripe product + Price for the $5 one-time add-on, then set `STRIPE_CHECKOUT_ENABLED=true` and `BANNER_BASS_STRIPE_PRICE_ID` in `index.html` and `banner-bass.html`. No live charges were made; nothing here takes a payment.
3. **Google OAuth client ID** — create a Google Cloud OAuth 2.0 client ID (authorized origin `https://garebear99.github.io`) and paste it into `GOOGLE_OAUTH_CLIENT_ID` in `index.html` and `banner-bass.html`. Until then sign-in shows "not configured yet".
4. **Server-side license verification** — the local key check is a dev scaffold. Production needs a server endpoint that verifies the Stripe purchase and issues/validates license keys.
5. **Push + deploy** — nothing was pushed to GitHub and nothing deployed. To go live: commit, push to `main`, enable GitHub Pages (Settings → Pages → Deploy from branch `main`, root `/`), then open `https://garebear99.github.io/Voxel_Audio/banner-bass.html`.

## Verification (v1.8.17)

- `npm run check:js` — the repo's own JS syntax check (extract + `node --check`) passes.
- Local server smoke test: `index.html` and `banner-bass.html` both serve 200 and contain the Banner Bass / Google Auth strings.
- Node unit test (`/tmp` — not shipped in the repo) extracts the real Banner Bass + Google Auth block from `index.html` and runs it against DOM/localStorage stubs: valid dev key unlocks and persists, wrong key rejects, lock clears storage, state restore on load works, checkout stub refuses with Stripe disabled, Google credential JWT decodes to name/email, sign-out clears. All cases pass.
