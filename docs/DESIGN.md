# Cybermates: Design Document & Verification Checklist

*Written Dec 24, 2026 against `main` commit `5f02595` (v58, service worker `cm-v58-2026-11-19`). Live site: https://cybermates.vercel.app (serving `cm-v58-2026-11-19`).*

This is the single place to check what was discussed, what was built, and what is still open. It pulls together:

- our conversation history and saved project decisions
- the repo docs (`README.md`, `docs/*.md`, `MONETIZATION.md`)
- David's spec notes (the v51 additions and the v57 profile spec)
- the four Cybermates Pages: Build Checklist (Oct 28), status Nov 3, live-site UX review (Nov 10), and mesh design improvement ideas (Dec 1)

Every checklist item was checked against the code on `main` `5f02595` where it could be, and the file is cited. This document holds no keys, tokens or secrets.

---

## 1. Product overview & standing rules

**Product.** Cybermates is a global social networking app for friends, gaming and dating (no hookups). It is a social network with dating as one feature. It matches people on shared interests and acts as a hub for gamer tags and social accounts, handing off to Discord, Twitch, Kick and other platforms. Launch is US-only, with payments through Stripe on the web.

- **Modes**, in this order: Friends, Gaming, Dating.
- **Distance defaults:** Friends same state/region, Gaming global, Dating 50 miles.
- **Look:** a cyberpunk style with clear glass panels and a subtle Tron-like neon bloom.

**Standing rules (David):**

| Rule | Detail |
|---|---|
| Age rule (set 2026-10-29) | Games mix minors and adults by default, and a parent can turn that off in the minor's account. Friends and dating stay strictly split by age. All disclosure text must match this rule. |
| Minors | Dating is removed entirely. Chat, pictures and voice default ON, and parents disable features with a PIN code. |
| Secrets | No client secrets, keys or tokens in the repo or the client bundle. Server keys live only in server env vars. |
| Dual push | Every push goes to both `dstewart3919/cybermates-app` and `StewartFutureTech/cybermates-app`. |
| Production | Nothing goes to production without David's OK ("push" counts as the OK). |
| Look & games | Leave the glass, glow and games looks alone unless David asks. Games are fine as they are: change only what he asks for. |
| Cost | Keep costs low: free hosting and free-tier services. |
| Quality | Quality over speed. Submit plans and checklists for approval before building, and go one careful step at a time. |
| Newest wins | David's newest instructions override older ones. |

---

## 2. System architecture

**Clients**
- **PWA:** Vite build, `index.html`, `public/sw.js` (cache `cm-v58-2026-11-19`), `public/manifest.webmanifest`.
- **Android:** a Capacitor 6 wrapper in `android/` (app id `com.cybermates.app`) with the custom `EmulatorCheckPlugin` (`src/device-gate.js`).
- **iOS:** Safari / installed PWA. David tests on an iPhone with Safari.

**Hosting**
- **Vercel:** team `stewart-future-tech`, project `cybermates`. Pushing `main` auto-deploys.
- **API:** serverless functions in `api/` (`api/[fn].js` routes to `api/_fn/*`: bootstrap, attest, ban, kill, checkout, refund, report, link, help, voice-session, cron-inactive, cancel, entitlement; plus `api/stripe-webhook.js`).

**Backend: Supabase** (project in the Stewart Future Tech org)
- Postgres schema and migrations in `supabase/` (profiles, social, messaging/safety, mesh links, report review, global rate limits, boost refunds, ID bindings, CSAM evidence, Realtime gate, E2E devices).
- Edge Function `supabase/functions/grok-profile` for Grok-assisted profile setup. The xAI key stays server-side.

**Living Mesh** (peer-to-peer over the internet, not a radio MANET)
- **Entry point:** `/api/bootstrap` is the only way in. It checks halt, bans, US-only and the ID-binding proof (`api/_fn/bootstrap.js`, `api/_lib/idbind.js`).
- **MeshGate admission:** `src/mesh-admit.js`. A time-windowed proof of work (lighter with attestation), an age-checked account and no suspension are needed to join the private Supabase Realtime topic `mesh` (v46).
- **Presence and transport today:** signed presence rows and most envelopes, including gossip and chat, ride the shared Realtime broadcast (`src/net.js`, `src/backend/supabase-realtime.js`). Without Supabase env the app falls back to a same-browser LocalBus.
- **Membership:** SWIM-style gossip in `src/membership.js` (incarnations, suspicion with a 30 s timeout, IHAVE/IWANT, shards above 100k).
- **Discovery:** the living mesh in `src/livemesh.js` (a bucket of about 200 best matches, soft-tag packets, soft-to-hard check) and anonymous broadcast discovery in `src/bdisc.js` (v38).
- **WebRTC:** `src/p2p.js`, `src/call.js`, `src/rtc-config.js` and `src/rtc-voice.js` use relay-only ICE for IP privacy. **The TURN server is still a placeholder.** Moving chat onto data channels is a TODO in `src/net.js`.
- **Abuse controls:** `src/shield.js` RxGate, `src/rx-cookie.js` CookieGate and FloodReporter (v51), `src/conncap.js` and `src/sweep.js`.

**Identity & encryption**
- **Two-key design:** a private encryption key and a shareable ID key (`src/identity.js`).
- **ID binding:** each ID is bound to one signing key, with a proof-of-work join cost (`src/idbind.js`, v43).
- **End-to-end encryption:** signed + AES-GCM envelopes with forward secrecy (`src/e2e.js`, v47). The server-relayed Supabase chat path has forward secrecy and per-device keys too (`src/backend/supabase-e2e.js`, v48).
- **Storage at rest:** on-device AES-GCM, with per-field keys derived from device info plus a random non-extractable install secret in IndexedDB (`src/vault.js`). Moving this to Android Keystore / iOS Keychain is a known gap.
- **Device linking:** QR or 8-character code, up to 5 devices (`src/linking.js`, v37). A PAKE protects the 6-digit transfer (`src/pake.js`, `src/transfer.js`). Linked devices get every mesh chat (`src/devsync.js`, v49).

**Builds & moderation**
- **Public vs admin build:** `npm run build` is public. `npm run build:admin` sets `VITE_ADMIN=1`. The admin ("master") build adds the Dev tab, kill switch controls, the Peer network card and demo users (`src/main.js`, `src/admin.js`).
- **Kill switch:** signed halt/resume that fails closed without a production key (`src/killswitch.js`, `api/_fn/kill.js`, `scripts/mod.mjs`).
- **Bans:** tiered ban levels 1–5 (`src/ban.js`, `src/banlist.js`, `api/_fn/ban.js`). Mesh suspensions (`mod_mesh_suspend`, v46).
- **Reports:** team review queue (`src/reports.js`, v39). CSAM evidence holds (`src/evidence.js`, v45).

---

## 3. Feature specifications by module

### 3.1 Onboarding & age gate (UX-WALKTHROUGH §2)
Birthday age gate, then the acknowledgement/terms screen:
- "Read to me" at the top.
- Accept needs scrolling to the end, a minimum timer (20–30 s) and the tick box.
- Terms are re-accepted on every new app version.

After that comes device-identity creation, forced profile completion, and the account-loss warning (first use, then about every 10 logins). Mood picker at JACK IN.

### 3.2 Profile & multi-device linking
**v57 profile rework (spec items 1–11):**
- Remove the Sensitive info and Peer network sections.
- Top card: photo, starter character, name, and birthday with age calculated from it.
- Location: GPS button plus City/State/Country dropdowns.
- Multiple Discord invites (+ Add), with Twitch and Kick links.
- "Add something else" on choice lists, and typed big lists with removable chips.
- Keyword-triggered category sections, and duplicate legacy rows removed.
- "Only after match" visibility and "Importance" on all categories.

**v58 fixes:** blank new device, fields persist after reload, and an adult can't change to an under-18 birthday.

**Photos:** up to 4 shown, extras roll each login and stay on the phone.

**Linking:** linked devices (QR / short code, max 5), multi-device chat delivery, and friends/blocks sync.

### 3.3 Discovery & matching
- **Discover:** list by default, with a swipe mode. Tap to load a profile ("Loading their profile..." plus an online check). Swipe left passes and cuts the peer.
- **Matching (v33/v34):**
  - Per-mode weights, and soft vs hard compare per mode.
  - Deal-breaker toggles.
  - Hidden fields apply a compounding ×0.75 penalty.
  - Per-mode age ranges.
  - Minimum match % per mode (defaults Dating 50 / Friends 40 / Gaming 40).
- **v51:** soft-to-hard live-mesh Discover. Soft tags carry each side's minimums, and the full profile is fetched and hard-scored locally before it shows.
- **Gender filter:** Dating only.
- **Also:** Looking-for-group board and Friends Events.

### 3.4 Chat, voice, media, safety numbers, retention
- **Accept before any message:** only a bare connection request is allowed before acceptance. Paid starters are retired.
- **Offline recipients:** messages are held up to 7 days, pending until delivered.
- **Retention (v51):** three choices, keep forever / keep a while (~30 days) / hide instantly. All keep an encrypted 7-day safety copy. Minors always keep retention.
- **Safety numbers (v52):** quiet compare, no nagging.
- **Mood badges** on header, inbox and friends.
- **Calls:** voice/video calls, and Round-robin Connect (18+ only).
- **Proximity voice** in the arcade (v44), same age band only.

### 3.5 Games, Mass Arena, 3D visuals, controls, matchmaking
- **Arcade:** mesh-joined .io-style games. Mass Arena sub-maps, and 1v1/2v2/4v4 lobbies.
- **Games:** Snake Battle, Light cycles / Tron Duel, Air Hockey, Chess/Checkers/Connect Four/Star Fleet boards, Ultimate TTT, Trivia, Draw & Guess, Brawl, Bingo, Mega Fleet / Battleship.
- **Visuals:** true 3D only (2D only as a silent no-WebGL fallback), fullscreen on/off, per-game SFX, same-theme distinct shades.
- **Networking:** host rotation + join-anytime (v36). Networked Brawl (v42). Mass-arena presence sync, Bingo waiting queue, and 15 s bot start + Join invite (v51).
- **v58:** no arrow pad on Tron Duel / Snake Battle, a crash/game-over card for Light cycles and Snake, and Mega Fleet steers by mouse.

### 3.6 Parental controls & trust/safety
- **Parent PIN:** PBKDF2 hash, lockout after 5 tries.
- **Toggles** (`src/parental.js`): photos, video calls, voice calls, gaming discovery, voice setup, proximity voice, and cross-age gaming. All default ON.
- **Report and block** everywhere. Team review queue. CSAM evidence preservation. Safety contact shown in the app.
- **State dating-safety notices** (NJ/NY/IL/TX) and the UK age-assurance hook.

### 3.7 Shop, monetization, Stripe
- **Prices** (`docs/SHOP-PRICING.md`): boosts, starter packs, remove ads, cosmetics, and Cybermates+ ($4.99/mo, $29.99/yr). Rewarded house ads give boosts.
- **Payments are stubbed.** The production path is Stripe Checkout, then webhook, then a signed receipt (`api/_fn/checkout.js`, `api/stripe-webhook.js`, `src/entitlements.js`).
- **Refunds:** server-side conservative boost refunds (v41).
- **Ads:** house ads only, no ad SDK.

### 3.8 Theme, audio, cursor, loading, navigation
- **Themes:** 11 themes (`src/theme.js`), including neon cyan, pink, blue, green, red, purple and light.
- **Effects:** Tron-style cursor and click/tap shockwave (`src/fx-pointer.js`, `src/fx-shock.js`), respecting reduced motion.
- **Loading:** Matrix-style loader (`src/loader.js`).
- **Audio:** app sound settings and SFX (`src/sfx.js`, `src/game-audio.js`).
- **Navigation:** bottom nav with Discover, Inbox, Arcade, Friends, Connect (18+), Profile, Shop, Help, plus Dev in the admin build.

### 3.9 Admin build
A private admin build, separate from the public app, with:
- the kill switch (server first, then a kill message to phones)
- a multi-profile switcher
- moderation (ban/unban, mesh suspend)
- the reports queue
- evidence tools

Admin-only code is stripped from public builds.

---

## 4. Verification checklist

Legend: `[x]` verified in `main` · `[~]` built but has a known bug or gap · `[ ]` open / not done · `[-]` canceled or overridden by a newer instruction.

### 4.1 Infrastructure & hosting
- [x] PWA with versioned service worker, live on `cm-v58-2026-11-19` (`public/sw.js`, `public/manifest.webmanifest`)
- [x] Vercel serverless API (`api/[fn].js`, `api/_fn/*`, `api/stripe-webhook.js`)
- [x] Supabase schema + 16 migrations in repo (`supabase/schema.sql`, `supabase/migrations/`)
- [x] Supabase env on Vercel (preview + production) and migrations applied (status Nov 3 Page). The old "set Supabase env" TODO is superseded.
- [x] Live 3-node mesh simulation passed: anon sign-in, age check, ID-bind login, MeshGate, private Realtime, broadcast messaging (status Nov 3 Page)
- [x] Dual push to both GitHub repos (`DUAL_PUSH_NOTES.md`; `origin` pushes to both)
- [x] Android Capacitor project committed (`android/`, `capacitor.config.json`)
- [x] Global rate limits shared across Vercel instances (`api/_lib/globalrl.js`, migration 000008)
- [x] US-only server gate with travel grace (`api/_lib/geo.js`)
- [~] `public.send_message` / `public.inbox` RPCs missing in the schema cache (status Nov 3 Page). This affects only the signed-in account-store chat path, not mesh envelopes.
- [ ] Android build tested on a physical phone (onboarding, emulator gate, audio, arcade performance)
- [ ] iOS Safari/PWA real-device pass (`scripts/ios-*.mjs` are simulations only)
- [ ] iOS native wrapper for the App Store (only `android/` exists; `capacitor.config.json` has iOS options only)
- [ ] Play Store pre-launch items: release signing, `targetSdkVersion` 34 → required level, privacy policy and account-deletion URL, closed testing (`docs/PLAY-LISTING.md`)
- [ ] Vercel Firewall rate-limit rules for `/api/*`, and Supabase Realtime quotas + "private channels only" (dashboard settings)
- [ ] Custom SMTP for auth email, and CAPTCHA on signup/OTP (Supabase dashboard)

### 4.2 Living Mesh & networking
- [x] Server is the only entry point: `/api/bootstrap` with halt, ban, US-only and ID-binding checks (`api/_fn/bootstrap.js`)
- [x] MeshGate admission: PoW, age-checked account, suspension check, 12 h admission (`src/mesh-admit.js`, migration 000013)
- [x] ID ↔ key binding + proof-of-work join cost (`src/idbind.js`, `api/_lib/idbind.js`, v43)
- [x] SWIM-style gossip membership (`src/membership.js`)
- [x] Living mesh: ~200 best-match bucket, soft tags, tentacles, swipe cut, staggered/adaptive presence (`src/livemesh.js`)
- [x] Anonymous broadcast discovery + RxGate shield (`src/bdisc.js`, `src/shield.js`, v38)
- [x] Cookie challenge + flood reporter wired (`src/rx-cookie.js`, `src/shield-wire.js`, v51)
- [x] Lone phone becomes a mesh node (`src/app-mesh.js`, v56)
- [x] Multi-device linking, QR / 8-char code, max 5 (`src/linking.js`, `src/link-ui.js`, v37)
- [x] Mesh chats delivered to all online linked devices; friends/blocks sync (`src/devsync.js`, v49)
- [~] **Mesh bug 1: bind key mismatch.** `new Member({...})` at `src/app-mesh.js:101` passes no `keys`, so `Member` mints a throwaway keypair (`src/membership.js:74`). `/api/bootstrap` returns 400 "bad id binding proof", server and gossip presence lists stay empty, and mood badges never show.
- [~] **Mesh bug 2: presence hidden by mode.** `src/app-mesh.js:96` strips the profile vector from pings that fail `acceptVector` for the current Discover mode (`src/discovery.js:16-18`). "Live now" only renders peers with a full profile (`src/mesh-ui.js:34`). This is the likely cause of the iPad not seeing the phone.
- [~] **Mesh bug 3: slow first join.** `src/mesh-admit.js:42` refuses a missing age check for a fixed 60 s, so the first join takes about 65–75 s.
- [~] **Mesh bug 4: no rejoin after focus change.** `wireLeave` (`src/membership.js:263-264`) rejoins on `visibilitychange` but is never called. `src/app-mesh.js:221-222` only logs off on `pagehide`, and `src/net.js` only reacts to channel status. There are no `pageshow` / `online` / `freeze` handlers.
- [~] **Placeholder TURN.** `src/p2p.js:20` falls back to `turns:turn.example.invalid` with `PLACEHOLDER` credentials. `src/rtc-config.js` has an empty TURN slot. Calls, roulette video, P2P and proximity voice fail on strict/carrier NATs.
- [~] Chat, gossip and mood still ride the shared Realtime broadcast. Moving chat to WebRTC data channels is a TODO (`src/net.js:5`).
- [~] Suspicion timeout is 30 s (`SUSPECT_TIMEOUT_MS`, `src/membership.js:8`), so a short radio sleep or frozen tab can look like a crash.
- [~] The legacy 20 s ping still carries the full signed profile. The "full profile only on tap" rule holds for the living mesh but not the old ping path (`docs/LIVING-MESH.md`).
- [~] Mass-arena presence is one-way: a newcomer doesn't learn players already on the map (`README.md`, proximity voice limits)
- [~] Gender in soft tags is one letter, so Trans man / Trans woman can collide (`docs/TODO.md`, v51)
- [ ] Two real phones / iPad + phone test on v58 (separate people, and linked same account). David planned to re-run this.
- [ ] Mesh design improvements from the Dec 1 research, not yet approved: Lifeguard-style suspicion, degree-capped partial mesh, ICE restart on resume, battery-aware peering, digest catch-up after rejoin, CRDT linked-device sync, SFU for group voice only
- [ ] Linked-device history sync to devices that were offline (product decision)
- [ ] Play Integrity / App Attest verified server-side before bootstrap (`src/attest.js` is a hook)
- [ ] Production ID-binding certificate key
- [ ] Auto-join mesh / remove the mesh-join buttons (UX §7: leave the buttons for now)

### 4.3 Onboarding & age gate
- [x] Birthday age gate; only the adult flag is stored, never the DOB (`src/compliance.js`)
- [x] Terms: Read to me, scroll to end, minimum timer, tick box, re-accept per app version (`src/terms.js`, `src/login-seq.js`, `src/ftue.js`)
- [x] Forced profile completion before matching (v32)
- [x] Account-loss warning on first use, then about every 10 logins
- [x] Mood picker; asked once per session (`src/mood.js:17`)
- [x] Minor mode copy matches the age rule: friends under-18 only, games can include 18+ unless a parent turns that off (`src/main.js:61`, v56)
- [~] UK age assurance is a hook only (`ukAgeAssurance`, `src/compliance.js:22`, "pending-vendor"). Needs a legal decision.
- [ ] Legal review of onboarding, terms and age-check wording (Law bot / counsel)
- [ ] Remove the `CM_FTUE_RESET` testing flag / `?ftue=reset` before production (`src/ftue.js`)
- [ ] Suggested UX polish not requested: center onboarding dialogs, explain the Accept countdown, show the mood prompt once a day

### 4.4 Profile & multi-device
- [x] v57 profile rework, spec items 1–11 (`src/profile-v57.js`, `src/main.js`; the "Sensitive information" section is gone from `src/`)
- [x] "Peer network (beta)" card removed from Profile; admin builds still show it in Dev (`src/main.js:450`)
- [x] Device linking and Advanced settings kept on Profile (v57)
- [x] New device starts blank, not the "Tox (TEST)" demo user (`src/store.js:13-15`, v58)
- [x] Profile fields persist after reload; adult account can't set an under-18 birthday (`src/main.js:443`, v58 tests)
- [x] Starter characters; up to 4 photos shown, extras roll each login (v32)
- [x] Header avatar opens Profile (`src/main.js:187`, v58)
- [x] Grok-assisted profile setup client, key server-side (`src/grok-profile.js`, `supabase/functions/grok-profile`)
- [~] "Get verified" card says "Coming soon" (`src/main.js:429`). The UX review suggested hiding it until it works.
- [ ] xAI key for Grok profile/help/voice (David's account)
- [ ] Hardware-backed keys: Android Keystore / iOS Keychain (`src/vault.js:6` notes the gap)
- [ ] Profile duplicates noted in the UX review, not requested: Favorite games vs Favorite multiplayer games, and two name/age areas

### 4.5 Discovery & matching
- [x] Modes Friends / Gaming / Dating; minors never see Dating (`src/main.js:213`)
- [x] Per-mode weights, soft/hard compare, deal breakers, per-mode age ranges (v33, `src/match-v2.js`, `src/ux-ui.js`)
- [x] Hidden-field compounding ×0.75 penalty (v34)
- [x] Minimum match % per mode, defaults 50/40/40 (`src/match-v2.js:91`)
- [x] Soft-to-hard live-mesh Discover using each side's minimums (`src/livemesh.js`, `src/app-mesh.js:243`, v51)
- [x] Gender filter chips in Dating only; dating-only fields shown only while Dating is on (v33)
- [x] Tap-to-open "Loading their profile..." + online check (`src/discover-view.js`)
- [x] Looking-for-group board and Friends Events (`src/lfg.js`, `src/ux-ui.js:64,69`)
- [x] seed-3 developer text shown only in admin/dev builds (`src/mesh-ui.js:100`, v58)
- [~] State dating-safety notices (NJ/NY/IL/TX) now use plain wording instead of the bracketed placeholder, but are marked UNVERIFIED pending counsel (`src/compliance.js:23-32`)
- [~] Discover vs Profile online/offline mesh status can disagree. Tied to mesh bug 1 (empty server presence list).
- [ ] Exact-name search on Discover (UX §11) with its open harassment question. Friends search by name or friend code exists (`src/friend-link-ui.js`).
- [ ] Default minimum match % decision: keep 50/40/40 or use the walkthrough's 70/60/90
- [ ] Events form labels and clear selected chip states (UX review suggestion)

### 4.6 Chat, voice, media, safety
- [x] Accept before any message; starters retired (`src/mesh.js:36,66,83`)
- [x] End-to-end encryption with forward secrecy on mesh envelopes (v47) and on the server chat path (v48)
- [x] PAKE-protected device transfer (`src/pake.js`, v47)
- [x] Retention bubbles forever / while / instant, all with a 7-day safety copy (`src/retention.js`, v51)
- [x] Quiet safety-number compare (`src/safety-number.js`, `src/mesh-ui.js:104`, v52)
- [x] Single inbox with friends pinned and boosts below (item a)
- [x] Friends list with online/offline, message and game invite (`src/inbox-ui.js:108`)
- [x] Friend links with expiry, age-group refusal (`src/friend-link.js`, `src/friend-link-ui.js`)
- [x] Round-robin Connect, strict 18+ (`src/roulette.js`)
- [x] Proximity voice transport, same age band only, parent toggle for minors (`src/rtc-voice.js`, `src/arcade/proximity.js`, v44)
- [~] Voice/video calls and roulette video need real TURN (see 4.2)
- [~] Mood badges never show on other people's cards while mesh bug 1 keeps presence lists empty
- [ ] Real proximity voice / calls over TURN on real phones
- [ ] One name for Connect everywhere: the nav says "Connect" and the page says "Round-robin connect" (`src/main.js:182`, `src/roulette-ui.js:9`)

### 4.7 Games
- [x] True 3D only, 2D only as silent no-WebGL fallback (item c)
- [x] Fullscreen on/off with iOS CSS fallback (`src/fullscreen.js`)
- [x] Per-game synthesized SFX following mute/gate rules (`src/sfx.js`, `src/game-audio.js`)
- [x] Same-theme distinct player shades (item a)
- [x] Host rotation + join-anytime (v36); networked multi-human Brawl (v42, `src/arcade/brawl-net.js`)
- [x] Original-name 3D games share mesh joining/matchmaking (v55)
- [x] Mass-arena presence sync, Bingo waiting queue, 15 s bot start + Join invite (`src/arcade/presence-sync.js`, v51)
- [x] No arrow pad on Mass Arena Snake / Light cycles (v50), or on Tron Duel / Snake Battle match screens (`src/match-ui.js:123`, v58)
- [x] Crash / game-over card for Light cycles and Snake (`src/arcade-ui.js:165`, v58)
- [x] Mega Fleet steers by mouse (`src/megafleet-ui.js:47`, v58)
- [ ] Per-game player caps from the 2026-10-21 call (real-time games about 20 max, Tron 8–12). Code still caps sub-maps and hubs at 100 (`src/arcade/instance.js:7`, `src/arcade/match.js:112`). Needs David's call.
- [ ] Play/Ready step and one-screen how-to per game (UX review suggestion, not requested)
- [ ] Camera-control toggle: none found in the games
- [-] Smoky / frosted chess-checkers pieces: canceled; clear glass stays
- [-] Restyle or change games beyond an explicit ask: standing rule, games stay as they are
- [-] Original Mega Battleship hidden-ship design: replaced by v35 King of the Hill

### 4.8 Parental controls & trust/safety
- [x] Parent PIN controls, all features default ON for minors (`src/parental.js:5-9`)
- [x] Cross-age gaming default ON with a parent toggle (`src/parental.js:5`, `src/app-mesh.js:266`, v56)
- [x] Friends, dating, chat, voice and Connect stay age-separated (v33, v56, `src/roulette.js`)
- [x] Report + block on profiles and chats; team review queue (`src/reports.js`, migration 000007, v39)
- [x] CSAM evidence holds, preservation and CyberTipline-ready packet, never sent by the app (`src/evidence.js`, migrations 000011–12, v45)
- [x] Tiered bans 1–5 and mesh suspensions (`src/ban.js`, `src/banlist.js`)
- [x] Safety contact set to the Stewart Future Tech address (`src/compliance.js`, v56)
- [ ] Counsel review of the CSAM process, NCMEC registration, and team evidence key (`scripts/evidence-key.mjs`)
- [ ] Moderator / lead picks for the review queue
- [ ] Legal review of state dating notices and UK age assurance (Law bot / counsel)
- [ ] Advertise parent controls at launch
- [-] UX §10 "no cross-age play at all": overridden on 2026-10-29 by games mixed by default with a parent opt-out
- [-] TODO "Minors decision: app is 18+": superseded by the minor mode (under-18 paths kept, dating removed)

### 4.9 Shop, monetization, Stripe
- [x] Shop catalog and prices under half of competitors (`src/shop.js`, `src/shop-ui.js`, `docs/SHOP-PRICING.md`)
- [x] "Payments aren't live yet" instead of the TEST STORE banner; pricing copy "about $0.40 each" / "About $0.33 each" (v58)
- [x] Server-side conservative boost refunds (`api/_fn/refund.js`, migration 000009, v41)
- [x] House ads only, remove-ads purchase, parent PIN for minor purchases (`src/shop.js:9`)
- [x] Stripe checkout + webhook code present, test mode / not configured until keys are set (`api/_fn/checkout.js`, `api/stripe-webhook.js`)
- [ ] Stripe live keys, webhook secret, US-only cards, receipt signing seed
- [ ] Move mesh/local wallet balances to the server ledger (client-side honour system today)

### 4.10 Theme, audio, effects, navigation
- [x] 11 themes with an easy theme picker (`src/theme.js`)
- [x] Cursor and touch shockwave effects (`src/fx-pointer.js`, `src/fx-shock.js`); Matrix loader (`src/loader.js`)
- [x] Nav no longer rebuilds needlessly, which fixes lost clicks; bottom padding clears the nav/ad bars (v58)
- [x] Ad bar tip points to blocking by tapping a name (v58)
- [ ] Theme picks from the 13 extra candidates (`docs/TODO.md`)
- [ ] Eight bottom-nav items with tiny labels (UX review suggestion to slim to about five)
- [-] Per-mode inbox: superseded by the single inbox

### 4.11 Admin build & kill switch
- [x] Separate admin build (`npm run build:admin`, `VITE_ADMIN`), admin code stripped from public builds (`src/main.js:40-41`)
- [x] Signed kill switch / halt-resume, fails closed without a production key (`src/killswitch.js`, `src/admin.js`, `api/_fn/kill.js`)
- [x] Offline signing tools (`scripts/mod.mjs`, `scripts/kill-switch.mjs`)
- [ ] Production kill key (`VITE_KILL_PUBKEY`) generated offline, plus a key-loss/rotation plan
- [-] Seed-list / master-phone warm start: superseded by server bootstrap as the only entry point

### 4.12 Process & release
- [x] v57 + v58 pushed to `main` on both repos with David's OK; production on v58
- [x] Regression harness (`npm run regress`, `scripts/regress.sh`) and v58 tests (`scripts/smoke-v58.mjs`, `scripts/e2e-v58.mjs`)
- [x] Dec 1 mesh research delivered (mesh design improvement ideas Page)
- [ ] Dec 1 cleanup branch `cleanup-dec1` (removes old `archive/` and `shots/` dumps and similar) is uncommitted locally and not tested or pushed. Waiting on David.
- [ ] Four parked mesh fixes: waiting on David's OK
- [-] Promote a preview to production without David's OK: standing rule
- [-] Ship secrets or keys in the repo: standing rule

### 4.13 Counts
| Status | Count |
|---|---|
| `[x]` Verified in main | 84 |
| `[~]` Built with known bug/gap | 17 |
| `[ ]` Open / not done | 37 |
| `[-]` Canceled / overridden | 9 |
| **Total** | **147** |

---

## 5. Gaps & next decisions for David

1. **Mesh fixes (parked, need OK):** bind the Member keys (`src/app-mesh.js:101`), stop the mode filter hiding presence (`src/app-mesh.js:96`), shorten the fixed 60 s admission refusal (`src/mesh-admit.js:42`), and wire rejoin on focus/visibility (`src/membership.js:263`, `src/app-mesh.js:222`). Then re-test iPad + phone on v58.
2. **Real TURN provider and credentials** for calls, roulette video, P2P and proximity voice.
3. **Stripe going live:** live keys, webhook secret, receipt signing.
4. **Production kill key** and ID-binding certificate key.
5. **Legal / safety:**
   - counsel review of the state dating notices, UK age assurance, terms and CSAM process
   - NCMEC registration and the team evidence key
   - moderator picks
6. **Keys and accounts:** xAI key for Grok features; Play Integrity / App Attest; dashboard settings (Firewall, Realtime limits, SMTP, CAPTCHA).
7. **Hardware-backed keys** (Android Keystore / iOS Keychain) before launch.
8. **Real-device testing:** Android phone build, iOS Safari/PWA, and two-device mesh flows.
9. **Product decisions:**
   - per-game player caps (100 built vs ~20 decided for real-time games)
   - default minimum match % (50/40/40 vs 70/60/90)
   - linked-device history sync for offline devices
   - exact-name search
   - theme picks
   - hiding the "Get verified: Coming soon" card
10. **Cleanup branch `cleanup-dec1`:** finish testing and decide whether to push it.
11. **Mesh redesign ideas** from the Dec 1 research (partial mesh, moving chat off the broadcast, Lifeguard suspicion): review and pick which to plan.
