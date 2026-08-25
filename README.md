# Game Day Words — Clinician & Family One-Pager

A private, offline iPad app that turns short-sentence aphasia practice into a fantasy-football lineup game. Built as a personal tool for **Allen** (stroke survivor, expressive aphasia + fine-motor deficits, currently at the **short-sentence level**).

**Runs entirely on the device.** No accounts, no cloud, no internet required after install.

---

## Three practice modes (Allen picks on the home screen)

The home screen is a **mode selector**. All three modes share the same offline speech, the four difficulty dials + therapist caps, the 💡 Help cue hierarchy, the black/green theme, errorless (no-penalty) scoring, and passcode-gated logging.

1. **▶ Sentence Tiles** — the original short-sentence builder (below).
2. **🏟️ Play Board — Field** — place players onto a **formation diagram** by position (OFFENSE / DEFENSE / SPECIAL TEAMS).
3. **📋 Play Board — Depth Chart** — sort teams and players through an **org board**: conference → division → team → roster spot.

The two Play Board modes are a **notch more football-literate** — good for a former coach and lifelong fan. See "Play Board modes" below.

---

## What it does (the sentence-tile loop)

Each trial mirrors Allen's current therapy app:

1. A short sentence is spoken aloud (device speech synthesis — works offline).
2. Allen can **Play / Pause / Replay / Slow down** the audio as many times as he wants.
3. Scrambled word **tiles** appear. He **taps** tiles to build the sentence in order to match what he heard (tap-to-place — **no dragging required**).
4. Wrong taps are **never punished** (errorless learning). A **💡 Help** button gives graduated cues on request.
5. Finishing a sentence that names one of his players **locks that pick** into the week's lineup. At the end he sees his assembled lineup.

**Football vocabulary ladder (the on-ramp):** jersey **NUMBERS** → **POSITIONS** (QB/RB/WR) → player **LAST NAMES** → **short sentences** that combine them (e.g., *"Start Hurts at QB," "Barkley runs for six," "Hurts throws deep"*). Sentences are generated from the roster you enter, so every rep uses real, personally-relevant players.

---

## The four difficulty dials

The app auto-adjusts difficulty based on **accuracy** and **response latency**, and **never exceeds the ceiling the therapist sets**. Each dial moves independently:

| Dial | Easiest → Hardest |
|---|---|
| **1. Sentence length** | 3 words → 9 words |
| **2. Audio support** | Unlimited replays → 1 replay → faded (no autoplay) |
| **3. Distractor closeness** (cueing hierarchy) | none → a few obviously-wrong decoys → semantically/phonetically similar decoys |
| **4. Motor demand** | large, widely-spaced tiles → smaller, closer tiles |

**Auto-adjust rule:** after a short run of trials, if recent accuracy is high **and** responses are quick, the app steps **one** dial up (length → distractors → audio → motor). If accuracy drops, it eases the hardest active dial back down. The therapist can turn auto-adjust off and drive the dials manually.

The **cueing hierarchy** (💡 Help, escalating on each tap): (1) replay slowly → (2) highlight the next correct tile → (3) reveal its first letter → (4) model the full answer. The highest cue level used is logged per trial.

---

## Play Board modes (Field & Depth Chart)

Both Play Board modes use the **same loop**: a coach's call is spoken (offline), and Allen moves the named **token** (a player, or a team) into the correct **slot**. He can Play / Replay / Slow / Pause and use 💡 Help exactly as in sentence mode.

- **Field:** e.g. *"Put Barkley at running back," "Line up Hurts at quarterback."* He places the player token on the matching position slot within OFFENSE / DEFENSE / SPECIAL TEAMS.
- **Depth Chart:** two kinds of calls — *"Place the Eagles in the NFC East"* (team → division) and *"Put Hurts at quarterback"* (player → roster spot).

**Placement input — drag OR tap (accessibility toggle).** Because Allen has fine-motor impairment, the app **defaults to tap-to-place** (tap the player, tap the slot). A one-tap toggle on the board — and a setting in **Roster & Settings → Board placement** — switches to **drag-and-drop** whenever he wants it. Both use **generous hit areas and snap-to-slot**. Wrong drops are **never penalized**: the token returns and 💡 Help is offered.

**How the shared dials map to the board:** sentence-length → number of slots on the board (visual scan load); distractors → number and closeness of decoy tokens/slots; audio → replays/fade; motor → token & slot size and spacing. The therapist's caps apply here too.

**Logging:** every placement is logged as a trial with the same fields as sentence mode, **plus** `mode` (`board-field` / `board-org`), `targetSlot`, and `inputMethod` (`drag` / `tap`) — so the care team can see which layout and input method Allen used.

**Sample data:** defense/special-teams players and the conference/division/team groupings are **clearly-labeled fictional SAMPLE seeds** (offense still uses the editable Eagles/Utes roster). Nothing is presented as a real 2026 roster; edit any of it in Settings.

---

## Motor accessibility built in

Oversized touch targets, generous spacing, a **left / center / right** hand-side toggle for tile placement, a **tap ⇄ drag** toggle for the Play Board, **adjustable audio speed**, unlimited replays, and **no error penalties**. Audio uses the iPad's built-in speech engine, so it works with no internet.

---

## Fantasy-football setup (Roster & Settings)

- Pick the platform (**ESPN — now official NFL fantasy, Yahoo, Sleeper, CBS**) and paste the league URL (a button opens it in the browser).
- Hand-enter Allen's weekly roster: **last name, jersey number, position, NFL team.**
- The app ships with **seed example players** — a mix of **Philadelphia Eagles and Utah Utes**. **These are clearly-marked placeholders to edit, not a real 2026 roster.** Replace them with Allen's actual weekly picks; use **Reset to seed examples** to restore them.
- Practice sentences pull from whatever roster you enter.

---

## Therapist view (passcode-gated, on-device)

Tap **🔒 Therapist** and enter the passcode.

- **Default passcode: `2468`** — please change it after first use (Therapist → Passcode).
- **Progress:** trials logged, overall accuracy, median latency, sessions, current level, picks locked; plus **accuracy-over-trials** and **latency** trend charts.
- **Mediate difficulty:** set the ceiling ("cap") on each of the four dials, toggle auto-adjust, or reset live difficulty to easiest.
- **Every trial is logged** (sentence *and* board): timestamp, sentence/call, target length, correct/accuracy, response latency, replays used, cue level used, the four dial values, session ID, player, and — for Play Board — `mode`, `targetSlot`, and `inputMethod` (drag/tap).
- **Export CSV** (full trial log) and **Printable summary** (overview, accuracy by level, session dose, current caps) — this is the **"by record" review path**.

---

## Data & privacy

- All data is stored **locally on the iPad** (browser `localStorage`). It stays on the device.
- The clinician view is **passcode-gated**. Treat the passcode like any health-adjacent credential.
- **No third-party analytics, no tracking, no network calls.** The app is fully self-contained.
- The passcode is a **soft gate** to keep Allen out of the clinician screens on a shared iPad — it is not encryption. Exported CSV/printouts are plain files; handle per your practice's PHI norms.

---

## Installing on the iPad (Add to Home Screen)

The app is a set of static files. To install it as a home-screen app that runs offline, it needs to be **served over HTTPS** (iOS requirement for home-screen web apps and offline caching).

**Recommended (simple) path:**
1. Put this whole folder (all files below) on any static web host — e.g. drag-and-drop to **Netlify Drop**, **GitHub Pages**, or any web server the family already uses. You'll get an `https://…` link to `index.html`.
2. On the iPad, open that link in **Safari**.
3. Tap the **Share** button → **Add to Home Screen** → name it *Game Day Words* → **Add**.
4. Launch it from the home screen. It opens full-screen, and after the first load it works with **no internet** (the service worker caches everything).

**Files that must stay together in the folder:**
`index.html`, `manifest.webmanifest`, `sw.js`, `apple-touch-icon.png`, `favicon-64.png`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`.

**First-audio note (iOS):** iPadOS requires a tap before speech plays. The **▶ Start Practice** and speaker buttons handle this — the first tap unlocks audio for the session.

> If you can't host it, you can still open `index.html` in a desktop browser to try it, but true iPad home-screen install + offline requires the HTTPS step above.

---

## v1 vs. v2 — what "remote monitoring" would take

**v1 (this build) is on-device only.** The therapist reviews progress **on the iPad** (passcode view) or via **exported CSV / printed summary**. There is **no live remote monitoring** — a clinician cannot watch Allen's sessions from their own device in real time, and nothing syncs off the iPad. This is deliberate and honest: real remote access requires infrastructure this offline gift doesn't include.

**The data layer is already architected for a clean upgrade.** All storage goes through a single `DataAdapter` interface (`load/save/remove`), with a `LocalAdapter` today and an inert `Sync` stub that marks the exact seam where an upload queue would attach. Swapping in a `RemoteAdapter` would not require touching the exercise or UI code.

**v2 (secure remote login) would require:**
1. **A hosted backend + database** (e.g., a small API + Postgres) to store trials server-side.
2. **Real authentication** — accounts for Allen and each clinician, sessions/tokens, password reset. (A true auth provider, not the local passcode.)
3. **Role-based access & consent** — clinician vs. patient roles, explicit consent, and an audit log.
4. **Security & compliance for health data** — encryption in transit and at rest, and a **HIPAA / BAA** review if a covered entity is involved. The current soft passcode is **not** sufficient for remote PHI.
5. **Sync logic** — flush the local outbox when online, resolve conflicts, and support offline-first use so the iPad still works with no signal.
6. **A clinician dashboard** served from the backend for live/near-live review across patients.

Until that exists, the supported review paths are the **on-device passcode view** and the **CSV / printable export**.

---

## Quick reference

- **Pick a mode:** Home → ▶ Sentence Tiles · 🏟️ Play Board — Field · 📋 Play Board — Depth Chart
- **Switch drag ⇄ tap:** toggle on the Play Board, or Settings → Board placement
- **See the lineup:** Home → 🏈 This Week's Lineup
- **Edit roster / speed / hand side:** Home → ⚙️ Roster & Settings
- **Therapist tools:** Home → 🔒 Therapist → passcode **2468** (change it)
- **Export data:** Therapist → ⬇ Export CSV log / 🖨 Printable summary

Built with care for Allen. 🏈
