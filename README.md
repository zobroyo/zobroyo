# Hi, I'm Zobro 👋

A developer in Dubai 🇦🇪. I build my own software and run it on my own hardware: the app, the
database, the server, the network, the domain, the deploy pipeline and the backups. Most of it lives
under one name: **The Zverse**.

```
The Zverse monorepo   ~166k lines · 1,100+ commits · 115 SQL migrations · 450+ tests
Runs on               my own Debian server, deployed automatically on every push
Ships to              web · PWA · Windows · macOS · iOS · Android
```

**Jump to:** [Z Chat](#-z-chat) · [The Zverse](#-the-rest-of-the-zverse) · [ZAKS Home](#-zaks-home--home-automation) ·
[Home lab](#️-home-lab--network) · [Personal tools](#-personal-tools) · [Game servers](#️-game-servers) ·
[Mijo](#️-mijo--my-own-voice-assistant) · [AI tooling](#-ai-tooling) · [Timeline](#-how-i-got-here)

---

## 💬 Z Chat
**[ZChat at zchat.men](https://zchat.men)**, owned and run by Zohan (Zobro).

A real-time chat platform used by a few dozen people. It started in September 2026 as a generated
scaffold and grew into a self-hosted product. Built together with a collaborator; the server,
domain and deploy pipeline it runs on are mine.

**Stack:** React 19 · TanStack Start (SSR on Nitro) · TypeScript · Tailwind v4 · shadcn/ui ·
Supabase (Postgres + RLS, Auth, Realtime, Storage) · Node · Docker · Cloudflare

**Chat**
- Public room, announcements, DMs and groups. Read receipts, typing indicators, unread counts,
  mentions, reactions, edits with history, pins, search, polls, slow mode, mutes and blocks.
- Discord-style markdown, rich link previews (SSRF-guarded), image lightbox, voice notes, file
  previews, cursor-paged history and day dividers.
- **A full redesign** (December 2026): new tabs, chat list, bubbles and bottom sheets, built
  phone-first and tried on a private read-only preview before it went live.

**Calls**
- WebRTC voice and video with Supabase Realtime signalling, TURN, ringtones, active-speaker
  detection, guest invite links and a native CallKit bridge on iOS.

**Accounts, safety and moderation**
- Email/password, Google, passkeys, password recovery and account deletion. Z Chat is also an
  **OAuth 2.1 / PKCE provider** that gives single sign-on to every other Z tool.
- AI moderation before a message is sent, with an editable prompt, link blocklists and auto
  timeouts. Device-fingerprint bans (never IP), ban reasons and appeals. Invite codes, an approval
  gate and a full admin audit log.
- **Upload moderation on my own server:** every picture and sampled video frame goes through a
  self-hosted ONNX classifier (about 60 ms an image), and borderline ones wait for an admin.
- About 18 admin pages: users, conversations, reports, applications, appeals, uploads, logs,
  settings and more.

**Security**
- Approval, blocking and send-rate limits are enforced in Postgres with RLS and triggers, so calling
  the API directly can't get round them. Verified by impersonating users inside rolled-back
  transactions.
- JWT signature verification, server secrets stored as SHA-256 hashes, and anonymous execute
  revoked on `SECURITY DEFINER` functions.
- Uploads checked by magic bytes, with executables rejected. HSTS, security headers, self-hosted
  fonts (GDPR), legal pages that name every data processor, and a 13+ gate.

**Everywhere**
- Installable PWA with offline shells and web push. Push is sent from the app server and skips the
  device where you already have that chat open.
- Native shells: a **C# WebView2 tray app** with an NSIS installer for Windows, **Electron** for
  macOS, and **Capacitor** for iOS and Android, built by GitHub Actions.

**Zaps: the in-app economy (play money)**
- Wallets, instant transfers, per-friend streaks, invite rewards and a leaderboard.
- Player-run shops with escrowed payment, refunds and custom shop pages (a no-code block builder or
  sandboxed HTML), and a cosmetics shop for name colours and badges.
- A savings bank, a practice stock market, and a Showroom for collections.
- An **AI-judged court** with lawyers, witnesses and chat messages as evidence.
- Pong with 1v1 wagers, and an arcade that pays out from in-game scores.

**Performance and refactoring**
- Main bundle cut from **204 → 131 KB** gzipped. Database advisor warnings **50 → 0**: RLS
  rewritten across 48 policies plus 19 new indexes. Daily realtime egress cut from **1.8 GB to
  under 4 MB**.
- Two *untangle* refactors of the whole codebase into feature folders. In the first, a 3,343-line
  chat screen became a 35-line route plus modules, with a server-render smoke test and two-account
  browser tests proving it behaved like the old build.

## 🧰 The rest of the Zverse
| Tool | What it is |
|---|---|
| **Zogo** | AI assistant in the app and in chat (`@zogo`), with saved conversations and per-user limits. Runs on Cloudflare Workers AI, with automatic fallback between providers |
| **Reels** | A vertical video feed mixing uploads and YouTube links, with likes, comments and channels |
| **Z Entertainment** | My own movies, shows, books and apps library |
| **Zaps Arcade** | Self-hosted HTML5 games portal on a zero-dependency Node server. Sign-in through Z Chat, saves synced to Postgres, scores turned into Zaps. Includes a daily guessing game with multiplayer |
| **ZPN** | My own VPN: a Windows client, a Chrome extension, and a no-app setup for iPhone and iPad using Apple's network relay, with sign-in through Z Chat |
| **Zlides** | AI presentation maker with quotas and a budget cap |
| **Z Book** | A readable file library with a VS Code extension |
| **Z Mail** | My own mail panel: Cloudflare Email Worker for inbound, Resend for outbound, SQLite, and a dependency-free MIME parser with tests |
| **Z Console** | Admin console with OAuth sign-in |
| **Z Media** | Upload service on my own server, with byte-range streaming |
| **Z Meet bridge** | Brings Google Meet audio into Z Chat calls using headless Chromium and PulseAudio |
| **Tools** | Expense splitter (tested) and unit converter |

**Z Ink** is the shared design language: a written spec, a token sheet and `zcheck`, a conformance
checker that runs in CI, with each tool keeping its own accent colour. I also built a matching Figma
file and a Figma plugin that generates the tint ramps.

## 🚀 Shipping and ops
- **Push to live in about a minute.** My server polls every 30 s, does a clean build, checks the
  rendered page's assets and health-checks the app. It **rolls back automatically** if anything
  fails. Several services deploy from one push.
- **Moved production to a new database region with zero data loss:** 40 users, 4,582 messages,
  policies, functions, triggers and files, checked with row-hash parity before the old project was
  deleted.
- **Backups that have been tested:** encrypted restic backups of the server and laptop with off-site
  copies, nightly database dumps, a test restore and written recovery guides.
- **Self-healing and alerts:** tunnels and integrations recover by themselves after an internet
  outage, outside uptime monitoring emails me, and a failed backup sends an alert.
- Diagnosed production stalls from the evidence (database timeouts and client polling storms) and
  fixed them with throttling and heartbeat changes instead of a paid upgrade.

---

## 🏠 ZAKS Home — home automation
My family's home app, running on my own server with Home Assistant as the engine.

- **One app for the house** on phones, tablet and PC: lights, TV remote, speaker announcements,
  vacuum, printer, PlayStation power, shopping list, reminders and prayer times.
- **Family accounts with Face ID**, with what each person can do enforced on the server.
- **Automations built from scratch** in the app (*When → Only if → Do*), run by Home Assistant, with
  push notifications to chosen phones and laptops.
- **Router control across different brands:** pause a person or a device, bedtimes, ad and website
  blocking, block single apps, guest Wi-Fi QR code, and an alert when an unknown device joins.
- **Who's home and a family map:** GPS plus Wi-Fi presence, end-to-end encrypted, with off switches
  and no location history kept.
- **Coby**, an AI house assistant that knows who is talking and can check the house's history.
- A **native Android app built without Gradle** (aapt2 / javac / d8 by hand) for the wall tablet,
  which I debloated over ADB and can deploy to and control remotely.

## 🖥️ Home lab & network
A spare laptop turned into a headless **Debian 13** server that hosts production.

- Benchmarked before moving to it: **~2.7× single-thread and ~7× throughput** over the VM it
  replaced.
- Docker per service with log caps, a hardware watchdog, `ufw`, unattended upgrades and
  power-on-after-outage.
- Cloudflare Tunnels for the public apps, and **Tailscale** for everything private: real HTTPS names
  that only my own devices can open. Also ran my own **Headscale** control server.
- Hardened: a read-only Docker proxy instead of handing containers the Docker socket, services bound
  to localhost, passkey gates on admin pages and image-update alerts.
- **Moved the whole house network to a UniFi gateway** without changing a single device address:
  fixed reservations, one Wi-Fi name across floors, guest network and intrusion detection.
- Also runs: Home Assistant, Vaultwarden (passwords), Uptime Kuma, a dashboard and PDF tools.

## 🧳 Personal tools
- **Zaks Trip:** an installable family travel app that works offline, with boarding passes and
  tickets, a day-by-day plan and push reminders before flights, cars and check-outs.
- **A travel agent persona** for planning trips, with its own mailbox, that has to ask me before it
  books, cancels or pays anything.
- **A secrets page** that puts passwords and keys onto my machine from my phone, so they never go
  through a chat, and shows them again only behind a passkey.
- **Passkey-protected remote access** to my AI coding setup, with device approval and a per-folder
  lock for borrowed laptops.
- **Android remote:** a web app that controls an Android tablet from anywhere on my private network.
- **Family mail panel:** creates addresses on my domain, with a sending gateway that only lets each
  person send as themselves.
- **Zaks Connect:** a native Windows app that toggles my home VPN, with a tray icon, a global hotkey
  and its own updater.

## ⛏️ Game servers
Two Minecraft servers for friends, on my own hardware.

- **Java (every version from 1.8) and Bedrock** (PC, iPad, console) on the same world.
- **They sleep when empty** (about 80 MB instead of 510) and **wake when someone joins**, with a
  Cloudflare Worker waking them for Bedrock players.
- My own web panel: whitelist, settings and game rules, console, an inventory editor, item backups
  and past seasons you can bring back.
- Wrote a small fix mod for old client versions, and a manhunt game mode server.

## 🎙️ Mijo — my own voice assistant
"Hey Mijo" → the laptop does it → a spoken reply in a dry butler voice.

- Split across two machines: the **wake word and actions** run on Windows (openWakeWord); the
  **speech-to-text, intent router and text-to-speech** run on the server (faster-whisper, Piper).
- No cloud and no LLM in the hot path: **~0.4 s** replies (6 ms cached), and about 15% of one core.
- It opens and closes apps, types, controls volume and media, sets timers and locks the PC. It
  reads and clicks web pages over the **Chrome DevTools Protocol**, and **joins Google Meet calls
  by voice**. It checks each action actually happened before saying so.
- Also has a tray app, a control panel, a mic badge and a hold-to-talk phone page.

## 🤖 AI tooling
- Turned hundreds of past AI coding sessions into an Obsidian "second brain" with project histories
  and decision logs, plus a search tool over the whole chat archive.
- Wrote agent skills and rules for my own workflows, including one that refuses to ship unless types
  and tests pass, and another that makes agents ask before anything risky.
- Connected agents to real tools over **MCP** (browser, desktop, mail, calendar, design), switched on
  only when needed to save memory.
- Ran a **head-to-head between two AI models**, each building a browser racing game from the same
  brief, then judged them on gameplay and efficiency.
- Built **Z Spend**: a Cloudflare Worker relay plus a dashboard that measured my AI spend, priced
  13,800+ calls, and enforced a spending cap. Retired when I moved to Workers AI.
- Built a car and a boss NPC in Roblox Studio driven over MCP.

## 🔧 Smaller things
- **Windows crash forensics:** analysed 46 unexpected shutdowns from the event log. Traced three
  BSODs to an anti-cheat driver and one to a virtual audio driver, and ruled sleep out with evidence.
- **keylight:** one switch that darkens my keyboard, mouse and laptop screen, talking to the
  hardware over HID.
- **An admin panel for a Firebase app**, with user management and a SQL-style console over Firestore
  that previews every write before running it.
- **tv-debloat:** scripted, reversible clean-up of a Google TV over ADB.
- **x-mass-delete:** a userscript that bulk-deletes your own posts on X, dry-run by default.

---

## 📈 How I got here
| When | What |
|---|---|
| 2023 | First websites: a Tim Berners-Lee tribute page, a games page, a Bootstrap blog |
| 2024 | JavaScript and canvas: a NASA Mars-rover photo viewer, a **2D Minecraft-style block builder**, a football game, a two-player word game, a **voice-activated selfie app**, **webcam image recognition**, an ASCII keyboard visualiser |
| 2025 | Lua for Roblox, a **translator for a made-up language**, an esports clan site, a Flask app, and **ZOBRO CHAT**, my first chat app (Firebase) |
| 2026 | Rainbow Six operator tier list → **The Zverse**, my own server, Mijo, ZAKS Home, the house network |

## 🛠️ Toolbox
**Languages:** TypeScript · JavaScript · Python · SQL · C# · Java · Lua · Bash · PowerShell
**Web:** React · TanStack Start · Tailwind · Node · WebRTC · PWA / Web Push · OAuth 2.1 · Passkeys
**Data:** Postgres · Supabase (RLS, Realtime) · SQLite
**Infra:** Docker · Debian · Cloudflare (Workers, Tunnels, Email, Workers AI) · Tailscale · Caddy · UniFi · restic · GitHub Actions
**Home:** Home Assistant · Android SDK · ADB
**Apps and testing:** Electron · Capacitor · WebView2 · Vitest · Playwright · Figma
