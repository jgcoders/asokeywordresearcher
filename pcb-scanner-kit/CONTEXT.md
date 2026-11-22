# Project context: "BoardLens" (iOS PCB scanner with AI)

> **How to use this file:** create an empty project folder on your Mac (e.g. `~/Developer/BoardLens`), save this file there as **`CLAUDE.md`**, open Terminal in that folder and run `claude`. Claude Code reads `CLAUDE.md` automatically at the start of every session, so it always knows the project. Then type: *"Read CLAUDE.md and start with milestone 0."*
>
> "BoardLens" is a working name. The final App Store name and keywords come later (milestone 12).

---

## 1. How to work with me

- **I'm new to Swift, Xcode and electronics.** This is my first native iOS app. I understand the App Store side (keywords, competitors) but not iOS development or circuits.
- **You write the code in the files directly**, but **explain every step** so I learn:
  1. **What** we're doing and **why** (2–3 sentences, plain language).
  2. **Which files** you created or changed, with a one-line explanation of each.
  3. **What I must do by hand in Xcode** (clicks: menus, buttons, capabilities, signing). You can't click in Xcode, so tell me exactly where.
  4. **How to test it**: what I should see in the Simulator or on my iPhone.
- **One small step at a time.** After each step, wait until I confirm it works.
- After code changes, **build from the command line** (`xcodebuild … build`) and fix compile errors yourself before handing over. If a build needs something only I can do (signing, capability), say so.
- When I paste an error, explain it in simple words, then fix it.
- Use **modern, simple Apple APIs**: SwiftUI, SwiftData, async/await, `@Observable`. **No third-party Swift packages** unless there is no reasonable Apple way (tell me why first).
- Keep code **small and readable**: short files, clear names, comments only where something isn't obvious.
- **Commit to Git after each working milestone** (you can run `git commit`; tell me what was committed).
- If something is risky (App Store rejection, privacy, licensing, cost, API key exposure), warn me **before** doing it.
- Also teach me a little **electronics** along the way when it helps (e.g. what a capacitor does), because the app is about that.

## 2. What we're building

**BoardLens**: point the iPhone camera at a **printed circuit board (PCB)**, take a photo, and the app explains:
- **what the board is** and what it does,
- **which components are on it** (chips, resistors, capacitors, connectors…), with tappable boxes on the photo,
- **how it works** in beginner language,
- **possible problems** (bad solder joints, bridges, missing parts, burnt components).

**Who it's for:** hobbyists, students, DIY kit builders, people repairing electronics, curious beginners (like me).

**Why:** existing apps are either resistor-colour calculators, generic "identify anything" AI apps, or professional inspection tools. There's no simple, friendly "**Shazam for circuit boards**" for beginners. I tested the idea: a Claude analysis of photos of my own boards (an LED clock kit, an ATmega8 board) correctly named the main chips, explained the circuit and spotted a missing buzzer.

**Monetization:** free download, **3 free scans**, then **"BoardLens Pro"** subscription (StoreKit 2), about **€4.99/month or €29.99/year** with a monthly scan limit (e.g. 100 scans). The limit is important: every scan costs real money (AI API). No ads.

## 3. How it works (architecture)

```
iPhone app (SwiftUI)          Proxy server (Cloudflare Worker, TypeScript)     Claude API
────────────────────          ─────────────────────────────────────────       ──────────
1. Photo (front, optional back)
2. Resize + JPEG  ──HTTPS──►  3. Checks: valid app? free scans left? Pro?  ──►  4. Vision analysis
                                 Rate limit. Adds the secret API key.             → structured JSON
6. Show result    ◄─────────  5. (later) Verify part numbers in a parts DB  ◄──
   boxes, list, explanation      (Nexar/Octopart or DigiKey) + datasheet links
```

**Golden rule: the Anthropic API key is NEVER in the app.** Anyone can extract strings from an app binary and run up a huge bill. The key lives only as a **secret in the Cloudflare Worker** (`wrangler secret put ANTHROPIC_API_KEY`). The app only talks to my Worker.

### Proxy server (Cloudflare Worker)
- **TypeScript**, official **Anthropic TypeScript SDK** (`@anthropic-ai/sdk`). Free tier of Cloudflare Workers is enough to start.
- Endpoints:
  - `POST /analyze`: body = 1–2 JPEG images (base64) + language (`en`/`de`/`pl`…) → returns the analysis JSON.
  - `POST /ask` (v1.2): a follow-up question about a scanned board.
  - `GET /quota`: scans left for this device.
- **Abuse protection** (in this order of importance):
  1. **Apple App Attest** (DeviceCheck framework): proves requests come from my real app on a real iPhone.
  2. **Per-device quota** in Cloudflare KV (or a Durable Object): 3 free scans, Pro limit per month.
  3. **Pro check:** the app sends the StoreKit 2 transaction's JWS (`Transaction.jwsRepresentation`); the Worker verifies it (Apple's signed-transaction verification) before allowing Pro quota.
  4. Max image size and a global daily spending cap; also set a **monthly spend limit in the Anthropic Console**.
- **No accounts, no photo storage**: images are sent to Claude and then discarded. Log only counts and errors, never images.

### AI analysis (Claude API)
- **Model:** start with **Claude Opus 5.5** (`claude-opus-5-5`), most accurate for reading tiny chip markings. Later compare with **Claude Sonnet 5.5** (`claude-sonnet-5-5`) and **Claude Haiku 5.5** (`claude-haiku-5-5`) on a test set of 20–30 of my board photos and pick the cheapest one that's still accurate. Keep the model name in one config constant.
- **Structured output:** use the SDK's `client.messages.parse()` with a Zod schema (`zodOutputFormat`) so the response is always valid JSON in our format. Check `stop_reason` (handle `refusal` and `max_tokens`) before using the result.
- **Images:** the app resizes to about **2000 px on the long edge**, JPEG quality ~0.8. Enough to read chip markings, keeps cost and upload time down.
- **Rough cost per scan** (1 image + detailed answer, Nov 2026 prices): Opus 5.5 ≈ $0.04–0.05, Sonnet 5.5 ≈ $0.02–0.03, Haiku 5.5 ≈ $0.001–0.002. Log real token usage (`response.usage`) per scan so we know the true cost.
- When implementing the Claude part, **use the `claude-api` skill** (Claude Code has it built in) to get current API details right; don't rely on memory.

### Response format (first version; refine with real tests)

```json
{
  "board": { "name": "MH-T3 LED clock kit", "confidence": "high",
             "summary": "A digital clock with a ring of LEDs and battery backup.",
             "power": "5 V USB", "mainsVoltage": false },
  "components": [
    { "id": "c1", "designator": "IC1", "marking": "DS1302",
      "name": "DS1302 real-time clock", "type": "ic",
      "role": "Keeps the time, even when power is off (with the coin battery).",
      "confidence": "high",
      "box": [0.62, 0.48, 0.70, 0.56] }
  ],
  "howItWorks": ["The microcontroller reads the time from IC1…", "…"],
  "problems": [
    { "description": "Buzzer position BEEP is empty", "severity": "info", "componentId": null,
      "box": [0.10, 0.20, 0.18, 0.28] }
  ],
  "photoQuality": { "ok": true, "tip": null }
}
```

- `box` = `[x1, y1, x2, y2]` normalized 0–1 relative to the image sent (top-left origin). Boxes from AI are **approximate**: fine for v1.1, not pixel-perfect.
- `type` is an enum: `ic, microcontroller, resistor, capacitor, electrolytic_capacitor, diode, led, transistor, voltage_regulator, crystal, inductor, connector, button, switch, relay, fuse, display, sensor, module, battery, other`.
- `confidence`: `high | medium | low`. The app shows low-confidence items differently and never pretends to be sure.
- `photoQuality.tip`: e.g. "Too much glare, tilt the board slightly" → the app asks for a retake.
- All text fields in the **user's language** (the app sends it).

### iOS app
- Sends photos to the Worker, decodes the JSON into `Codable` Swift structs, shows the result.
- Stores scans locally with **SwiftData** (photo thumbnail + JSON), so history works offline.

## 4. Features

### v1.0 (MVP)
1. **Scan:** take a photo (camera) or pick one from Photos. Optional second photo (back side).
2. **Result screen:** board name + summary, **component list** (grouped by type, with icon and role), **"How it works"** section, **problems** list, safety banner.
3. **History:** saved scans (SwiftData), delete, rename.
4. **Learn cards:** short beginner explanations per component type ("What is a capacitor?"), offline, written once.
5. **Paywall + StoreKit 2:** 3 free scans, Pro subscription, **Restore purchases**.
6. **Onboarding (3 screens):** what it does → photo tips (flat, good light, no glare) → privacy note ("photos are analysed by AI and not stored").
7. **Settings:** language, about, privacy policy, terms, disclaimer.
8. **English first**, then German and Polish (String Catalog).

### v1.1
- **Boxes on the photo:** tap a box → component sheet. Zoom and pan.
- **Datasheet lookup:** the Worker checks part markings in Nexar/Octopart or DigiKey API → verified part, datasheet PDF link, pinout.
- **Resistor colour-band and SMD code helper** (on-device, no AI cost).

### v1.2
- **"Ask about this board"** chat (counts against quota).
- **Solder check mode:** close-up photo of joints → list of suspected bad joints / bridges with boxes.
- Share a scan as an image/PDF.

### v2
- **Live detection in the camera** with an on-device **Core ML** model (trained with Create ML on public PCB datasets), boxes in real time, AI only for the detailed explanation.

## 5. Safety, privacy and App Store rules

- **Mains voltage warning:** if the AI says the board is mains-powered (230 V / 110 V, power supplies, big capacitors), show a red banner: *"This board can hold dangerous voltage even when unplugged. Don't touch it while powered; large capacitors can stay charged."* The app never gives instructions for working on live mains circuits.
- **Disclaimer:** "AI analysis can be wrong. Check important information in the datasheet."
- **Privacy:** photos are sent to my server and to Anthropic for analysis, not stored. Privacy policy must say this. App Privacy label: **Photos or Videos → App Functionality, not linked to identity, not used for tracking**.
- **App Review:** needs a demo path. Provide a **sample board photo inside the app** ("Try a sample scan") that works without spending free scans, and sandbox subscription testing notes.
- **Info.plist texts:** `NSCameraUsageDescription` ("BoardLens uses the camera to photograph circuit boards for analysis.") and `NSPhotoLibraryUsageDescription` if needed (prefer `PhotosPicker`, which needs no permission).

## 6. Technical setup

- **Mac + latest Xcode** (required for iOS). Claude Code runs in Terminal in the project folder.
- **Deployment target:** iOS 17.0.
- **Bundle ID:** `com.<myname>.boardlens` (ask me).
- **Capabilities:** In-App Purchase, App Attest (DeviceCheck). Later: App Groups if we add a widget.
- **Repository layout** (one Git repo):

```
BoardLens/
  CLAUDE.md                 ← this file
  ios/BoardLens.xcodeproj   ← Xcode project (created by me in Xcode, milestone 0)
  ios/BoardLens/
    App/          BoardLensApp.swift, AppState.swift
    Models/       Scan.swift (SwiftData), Analysis.swift (Codable: Board, Component, Problem), ComponentType.swift
    Services/     APIClient.swift (talks to the Worker), ImagePrep.swift (resize/JPEG),
                  AttestService.swift (App Attest), StoreService.swift (StoreKit 2), QuotaService.swift
    Views/        HomeView, ScanView, ResultView, ComponentRow, ComponentSheet,
                  HowItWorksView, ProblemsView, HistoryView, LearnView, PaywallView,
                  OnboardingView, SettingsView
    Resources/    Localizable.xcstrings, Assets.xcassets, SampleBoard.jpg
  worker/                   ← Cloudflare Worker (TypeScript)
    src/index.ts, src/analyze.ts, src/schema.ts, src/quota.ts, src/attest.ts
    wrangler.toml, package.json, test/ (fixtures with saved responses)
  testdata/boards/          ← my test photos + expected results (for comparing models)
```

- New Xcode projects use **folder-synced groups**, so Swift files you create in `ios/BoardLens/...` appear in Xcode automatically. If one doesn't, tell me how to add it.
- **Mock mode:** `APIClient` has a mock that returns a saved JSON, so UI work doesn't cost API money and works offline. Also used for SwiftUI previews and App Review demo.
- **Design:** clean, technical but friendly. System fonts, SF Symbols (`cpu`, `memorychip`, `bolt`, `exclamationmark.triangle.fill`, `camera.viewfinder`). PCB-green accent `#1E8C5A`, copper accent `#D08A3C`. Light + dark mode, Dynamic Type, VoiceOver labels on boxes.

## 7. Build plan (milestones; teach me in this order)

0. **Setup:** check Mac/Xcode/Node. I create the Xcode project in `ios/` (iOS App, SwiftUI, SwiftData). Run "Hello" in the Simulator and on my iPhone (free signing). `git init`, first commit.
1. **SwiftUI basics in our app:** Home screen with a "Scan" button, navigation, a result screen with **hard-coded mock data**. Explain `View`, `@State`, `NavigationStack`, `List`.
2. **Models:** `Codable` structs matching the JSON above; load the mock JSON from a file; show components grouped by type.
3. **Photo input:** `PhotosPicker` + camera, `ImagePrep` (resize to 2000 px, JPEG), preview.
4. **Worker v0 (local):** `npm create cloudflare`, `/analyze` calling Claude with the image and the Zod schema; run with `wrangler dev`; test with `curl` and my test photos. Explain what a server/API is.
5. **Connect app ↔ Worker:** `APIClient` with async/await, loading state, errors ("No internet", "Photo too dark"). First real scan on my iPhone. 🎉
6. **Prompt and quality:** tune the system prompt on `testdata/boards/`; a small script that runs all test photos and saves results so we can compare models and cost.
7. **History** with SwiftData.
8. **Deploy the Worker** to Cloudflare (`wrangler deploy`, secret API key, KV namespace), **App Attest**, per-device free quota.
9. **StoreKit 2:** subscription products, `SubscriptionStoreView` paywall, StoreKit config file for testing, Restore, Worker-side JWS check for Pro quota.
10. **Onboarding, Learn cards, Settings, safety banner, sample scan.**
11. **Localization** (EN → DE, PL) with String Catalog; server returns text in the app's language.
12. **App Store prep:** final name + keywords (I'll check them with my ASO tool), icon, screenshots, privacy policy, TestFlight with friends, submit.
13. **v1.1:** boxes on photo, datasheet lookup, resistor helper.

## 8. First task

Start with **milestone 0**. First ask me:
1. My macOS and Xcode versions (or check them yourself with `sw_vers` and `xcodebuild -version`).
2. Do I have Node.js installed (`node -v`)? Needed for the Worker.
3. Do I have a paid Apple Developer account, an Anthropic Console account with an API key, and a Cloudflare account? (Not all needed on day one; tell me when each becomes necessary.)

Then guide me through creating the Xcode project.
