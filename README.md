# Byte Beasts — Amplitude demo browser game

A tiny, playable browser game wired to Amplitude project **829663** (`[OW]_BrowserGame_Demo`).
Tap to feed the beast, browse the store (skins, power-ups, gem packs, the **Premium Pass**
subscription, seasonal bundles), and run the purchase funnel. Guests hit the
**Account Sign-Up Required** wall at checkout; signed-in players skip it.

It is a single `index.html` — no build step.

## What's instrumented

- **Analytics** — every event fires through real interactions and matches the
  `byte_beasts` taxonomy exactly (so it lines up with your saved funnel, notebook,
  dashboard and the guest-checkout experiment):
  `Game Started → Premium Item Viewed → Purchase Started → Payment Started → Purchase Completed`,
  plus `Account Sign-Up Required`, `Store Searched`, `Store Section Browsed`,
  `Item Wishlisted`, `Recommended Item Clicked`, `Offer Viewed`, `Item Reviews Read`,
  `Promo Code Entered`, `Purchase Abandoned`, `session_ended`.
- **Session Replay** — added at `sampleRate: 1` (100%), so every demo session is replayable.
- **Heatmaps** — powered by Session Replay + autocapture click tracking
  (`autocapture: true`). No extra code needed.
- **Identity** — sign-in sets a deterministic Amplitude user ID and the
  `is_registered_player` user property (`true` signed-in / `false` guest).

## Deploy to GitHub Pages

**Option A — drag & drop (no git):**
1. Open your repo `Amplitude_demo_browser_game` on github.com.
2. **Add file → Upload files**, drop in `index.html` (and this `README.md`), commit to `main`.
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   pick `main` / `/ (root)`, **Save**.
4. After a minute your site is live at
   `https://<your-username>.github.io/Amplitude_demo_browser_game/`.

**Option B — git CLI:**
```bash
git clone https://github.com/<your-username>/Amplitude_demo_browser_game.git
cd Amplitude_demo_browser_game
cp /path/to/index.html .
git add index.html README.md
git commit -m "Add Byte Beasts demo site with Amplitude analytics + session replay + heatmaps"
git push origin main
# then enable Pages in Settings → Pages (source: main / root)
```

## Verify it's working

1. Open the live URL and **play**: feed the beast, open the store, view an item,
   click **Buy** as a guest (you'll hit the sign-up wall), create an account, pay.
2. **Analytics** — in Amplitude, run the *Byte Beasts — Game Started to Purchase
   Completed* funnel. Your live events appear within a minute or two.
3. **Session Replay** — Amplitude → **Session Replay**. Your session shows up; play it back.
4. **Heatmaps** — Session Replay → **Heatmaps** → choose the Byte Beasts page.
   As soon as one replay exists for the page you can generate click / move / scroll maps.
   (Heatmaps use Session Replay data, so make sure step 3 worked first.)

## Notes

- Purchases are **simulated** — the card form is a dummy; no payment is taken. Don't enter a real card.
- The deterministic user ID is scoped to the day (`name_demonumber_YYYYMMDD`), matching the
  demo-generator convention, so cross-device identity works within a demo day.
- If you ever fork this behind a strict Content Security Policy, allowlist
  `https://*.amplitude.com` in `script-src` and `connect-src`. GitHub Pages needs no change.
