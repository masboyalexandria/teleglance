# TeleGlance — Telegram digest + one-tap reply approval on Even Realities G2

**Your phone buzzes all day; TeleGlance puts only the chats that matter on your glasses — and lets you answer with one tap, no phone, no typing.** A Telegram bot plus a G2 app shows a digest of up to 5 chats with unread messages, each with a one-line summary and a reply draft. Tap once to send the draft, double-tap to dismiss, swipe to move between chats and messages.

**Demo video (65 s, with English voiceover):** https://www.youtube.com/watch?v=_AXfKqqsB3M
**DoraHacks submission:** https://dorahacks.io/build/51866
**Telegram bot:** [@teleglance_mas_bot](https://t.me/teleglance_mas_bot)

**Hackathon:** Heads Up: Even Realities (DoraHacks), build week 23–29 Nov 2026.
**Tracks:** 01 Messaging & News + Special Prize: Best Telegram integration.
**Team:** solo — masboyalexandria.

## What it is

- **Read:** up to 5 chats with unread messages, one summary line per chat.
  Swipe past either end of the digest opens the selected chat's full last
  message on a separate message screen.
- **Write:** a reply draft is shown on the glasses; one tap (or ring press)
  sends it via the Telegram Bot API through a small backend. Double-tap
  dismisses. The draft is rule-based for the demo (template stage; an LLM
  draft is optional later) — it is always shown to the wearer before
  anything is sent.
- **Privacy:** the demo uses only a demo group/channel owned by the
  developer. The bot token lives only in the backend environment — never
  in this repo.

## How it works

- **Backend** (`backend/server.js`, zero dependencies, Node 20+): polls the
  Telegram Bot API with `getUpdates` and serves `GET /api/digest`,
  `POST /api/send` (idempotent per chat+message — never double-sends),
  `GET /api/sent` and `GET /api/health` on port 3000. Details:
  [backend/README.md](backend/README.md).
- **Glasses app** (`src/main.ts`, typed client in `src/api.ts`): renders
  the digest and routes gestures — tap sends the selected chat's draft,
  double-tap dismisses (or goes back from the message screen), swipes
  navigate. If the backend is down, the glasses show "Backend offline."
  instead of stale data.

| Gesture | On the digest | On the message screen |
|---|---|---|
| Tap | Send the top chat's draft | Send this chat's draft |
| Double-tap | Dismiss the chat | Back to the digest |
| Swipe up/down | Move between chats; past either end opens the full message | Move between chats' messages |

## Status — built 23–29 Nov 2026, submitted

- **Day 1 (Mon 23 Nov):** scaffold from the official Even Hub `minimal`
  template; "Hello from G2!" proven in the official simulator.
- **Day 2 (Tue 24 Nov):** Telegram bot created — **@teleglance_mas_bot**,
  token verified live via `getMe`, stored in `.bot-token` (chmod 600,
  gitignored, never in the repo).
- **Day 3 (Wed 25 Nov):** backend + read/write flows done and verified
  end-to-end in the official simulator: digest renders on the glasses
  display, a tap sends the draft (mock send recorded, deduped on repeat),
  the display advances to the next chat with "Reply sent.", and a
  double-tap dismisses. Verified against the live backend with a real chat
  and against a mock backend with 5 demo chats. `app.json` declares the
  `network` permission for `http://localhost:3000` (required on real G2
  hardware). Polish the same day: up to 5 chats, swipe navigation
  (touchpad/ring up-down = `SCROLL_TOP` / `SCROLL_BOTTOM`), a separate
  message screen (wrapped, ASCII-only), backend-down and empty states.
- **Demo:** 65 s video with English voiceover (linked above); a silent
  version is in the repo at `demo/teleglance-demo.mp4`, the narrated cut at
  `demo/teleglance-demo-narrated.mp4`, narration script at
  `demo/narration-script.md`.

## Run it (simulator)

Requires Node.js 20 LTS or 22+.

```bash
npm install -g @evenrealities/evenhub-cli @evenrealities/evenhub-simulator
npm install
cd backend && npm start   # http://127.0.0.1:3000 — start FIRST
cd .. && npm run dev      # http://localhost:5173
evenhub-simulator http://localhost:5173
```

**Two-minute judge path:** watch the 65 s video, then run the three
commands above — the digest appears in the simulator, a tap sends a draft,
a double-tap dismisses.

When no real Telegram messages exist yet, the backend serves
clearly-labelled `[DEMO]` mock chats so the flow can be demoed end-to-end;
mock data is never presented as real. With real messages present (verified
25 Nov 2026 with a live DM chat) it serves live data instead. Dev override:
load the app with `?backend=http://localhost:3001` to point it at a
different backend; default is `http://localhost:3000`.

Simulator quirk (v0.7.3): `GET /api/screenshot/glasses` returns a solid
green frame in this build — verify the display through the simulator
window (or an X11 screenshot of it) instead; the app itself renders
fine there. Drive taps headlessly via the automation API:
`POST /api/input {"action":"click" | "double_click"}` on
`--automation-port 9898`, and read `GET /api/console` for app logs.

Headless/CI note: the simulator is a GUI app. On a headless Linux VM it runs
under Xvfb (`Xvfb :99`, `DISPLAY=:99`), and input/screenshots are available
through its automation API (`--automation-port 9898`, `POST /api/input`,
`GET /api/screenshot/glasses`). Screen recording via `ffmpeg -f x11grab -i :99`.

## What existed before 23 Nov 2026 (per hackathon rules)

- The official Even Hub `minimal` template
  (`even-realities/evenhub-templates`), including its hello-world `src/main.ts`.
- The Even Hub SDK (`@evenrealities/even_hub_sdk`), CLI and simulator
  (open-source tooling from Even Realities).
- Third-party APIs used as-is: Telegram Bot API (from 24 Nov onward).
- Everything else in this repo was written during build week, 23–29 Nov 2026.

## Project layout

| File | Purpose |
|---|---|
| `app.json` | Even Hub manifest (`com.masboyalexandria.teleglance`), incl. the `network` permission for the backend origin. |
| `src/main.ts` | App entry: digest rendering + tap-to-send / double-tap-to-dismiss event routing. |
| `src/api.ts` | Typed backend client (`fetchDigest`, `sendReply`); the token never enters this bundle. |
| `backend/server.js` | Backend: Telegram polling, digest + idempotent send endpoints (port 3000, zero deps). |
| `backend/README.md` | Backend notes and endpoint reference. |
| `backend/package.json` | Backend package (`npm start` → `node server.js`). |
| `index.html` | WebView host. |
| `vite.config.ts` | Dev server on port 5173. |
| `demo/` | Demo videos (silent + narrated), narration script and audio. |

## Money safety

TeleGlance never touches money: no payments, no trading, no wallet access.
Demo data is read-only messages from a demo chat; sending is limited to
plain text replies the user explicitly approves.
