# Johan Thorén

I build practical software end to end: commercial desktop and mobile apps, AI-agent tooling, and infrastructure/monitoring libraries, mostly in Swift and Rust.

## Commercial products

### [Parrot Scribe](https://parrotscribe.com)

**Status:** shipped commercial product, private source (1.1 on macOS; 1.2 in public beta on Windows 11)

**What it is:** private meeting transcription for Mac and Windows. Records the microphone and system audio with no meeting bot, transcribes on the computer in 28 languages, tells speakers apart, and keeps an encrypted, searchable library. Free for personal use. Pro records Zoom and Teams meetings automatically and connects your AI agent to past and live transcripts over MCP. Built solo from app to website to licensing.

**Stack:**
- **Desktop app:** Rust and Tauri, React, TypeScript
- **Transcription:** NVIDIA Nemotron speech models, on device
- **Persistence and security:** SQLite, XChaCha20-Poly1305, macOS Keychain and Windows data protection
- **Licensing:** Rust license server, axum, SQLite
- **Website:** Next.js, React, TypeScript, MDX, Cloudflare/OpenNext
- **Testing:** Rust test suites, Playwright, Vitest

<img src="assets/parrot-scribe.png" alt="Parrot Scribe library with a transcript and speaker timeline" width="500">

### [Dashcam Export](https://dashcamexport.com)

**Status:** shipped commercial product, private source (v2 freemium on the Mac App Store)

**What it is:** a native macOS multi-camera dashcam viewer and exporter. Up to six angles in sync (including Tesla HW4), five export layouts, multi-session trip compile, GPS route overlay with optional speed, and on-device Pro privacy tools (automatic face masking and drawn privacy zones). Reads footage from Tesla, VIOFO, BlackVue, Thinkware, 70mai, Kenwood, and XEGA cameras. Free to use with watermarked exports; Pro is a one-time unlock. Built solo.

**Stack:**
- **macOS app:** Swift 6, SwiftUI/AppKit, AVFoundation/AVKit, CoreMedia
- **Video, privacy, and location:** VideoToolbox, Metal, Vision, MapKit/CoreLocation
- **Persistence and commerce:** GRDB/SQLite, StoreKit
- **Build and release:** XcodeGen, fastlane
- **Website:** Next.js static export, React, TypeScript, Cloudflare
- **Testing:** XCTest, Swift Testing, Playwright, Vitest

<img src="assets/dashcam-export.png" alt="Dashcam Export GPS map view" width="420">

### [Bar Bear](https://barbear.fit)

**Status:** upcoming commercial product, private source (coming to the App Store)

**What it is:** an offline-first barbell strength log for iPhone and Apple Watch. Records a whole workout on the Watch with the phone left behind. Runs your own program, your coach's, or one it builds from a few questions, and works out warm-ups, plates for each gym, and your next weights. Imports and exports history as CSV. Connects to Claude, ChatGPT, and other AI assistants, with the lifter choosing what they may read and change. Built solo.

**Stack:**
- **iPhone and Apple Watch:** Swift 6, SwiftUI, WatchConnectivity, HealthKit, StoreKit
- **Training domain:** shared Swift core with an append-only event journal on each device
- **Backend:** Supabase/Postgres for account sync, Swift planning service (Hummingbird)
- **AI connector:** MCP server in TypeScript on Cloudflare Workers
- **Website:** static HTML/CSS/JS on Cloudflare
- **Testing:** Swift Testing, XCTest, pgTAP

<img src="assets/bar-bear.png" alt="Bar Bear on Apple Watch: warm-up set, work set, and finished workout" width="420">

## Open source

### Actively maintained

#### [jeff](https://github.com/johanthoren/jeff)

**Status:** actively maintained open source (v6)

**Stack:** TypeScript/Node.js CLI, host plugins (Pi / Oh My Pi, Claude Code, Codex), Bats + Node test suites, skills and specialist agents, Make

**What it is:** a model-native quality control plane for coding agents. Fresh specialist contexts per stage, builders never sign off their own work, durable evidence, and deterministic gates before done. Code path: capture → plan + tests (red) → implement → conditional refactor → independent review → conditional security audit. Operation path for bounded non-code work: plan → execute → independent verify. Full and lite project modes; installs as one package across agent hosts.

<img src="assets/jeff.png" alt="jeff terminal workflow" width="360">

#### [logmv](https://github.com/johanthoren/logmv)

**Status:** actively maintained open source

**Stack:** Rust 2024, clap, serde/JSONL, chrono, thiserror

**What it is:** logged atomic file move and trash operations with an append-only JSON-Lines audit trail, built for safer autonomous-agent file operations.

#### [geneos-toolkit-rs](https://github.com/ITRS-Group/geneos-toolkit-rs)

**Status:** actively maintained open source at ITRS Group

**Stack:** Rust 2024, optional AES/CBC/zeroize secure environment support, proptest/pretty_assertions tests

**What it is:** a Rust library for building Geneos Toolkit-compatible applications, written with a small dependency surface for regulated production environments.

#### [geneos-xtender](https://github.com/ITRS-Group/geneos-xtender)

**Status:** actively maintained open source at ITRS Group; pre-release preview / best-effort support

**Stack:** Rust, clap, tokio/futures, serde JSON/YAML, CSV, OpenSSL, perfdata, assert_cmd/predicates tests

**What it is:** a CLI and library that runs Nagios-compatible plugins asynchronously and formats their output for the Geneos Toolkit Plugin.

### Other public work

- [opsview-rs](https://github.com/johanthoren/opsview-rs) - Rust Opsview API client. Stack: Rust, reqwest, tokio, serde, criterion, mockito/httpmock.
- [voxtus](https://github.com/johanthoren/voxtus) - transcription CLI for YouTube and local media. Stack: Rust, whisper-rs, yt-dlp, tokio, clap.
- [bibcal](https://github.com/johanthoren/bibcal), [luminary](https://github.com/johanthoren/luminary), [org.bibcal.www](https://github.com/johanthoren/org.bibcal.www) - biblical calendar libraries, CLI, and website. Stack: Clojure, Leiningen, tick, Ring/Compojure/Hiccup, Docker, GraalVM native image.
- [solar-calendar-events](https://github.com/johanthoren/solar-calendar-events) - Rust library for equinoxes and solstices.
- [check_jitter](https://github.com/johanthoren/check_jitter) and [check_macos_updates](https://github.com/johanthoren/check_macos_updates) - Nagios/Opsview-style monitoring plugins. Stack: Rust, clap, nagios-range.
- [kjv-org](https://github.com/johanthoren/kjv-org) - Authorized King James Version in Org mode.
- [combine-dashcam-cameras](https://github.com/johanthoren/combine-dashcam-cameras) - Python utility for combining separate dashcam camera folders into VIOFO-style outputs.

### Archived or complete

- [parrotscribe-mcp](https://github.com/johanthoren/parrotscribe-mcp) - archived MCP server for early Parrot Scribe agent integration. Stack: TypeScript, Node.js, Model Context Protocol SDK, Vitest.

## Enterprise background

Eight years at ITRS working with banks and exchanges across support, presales, and customer solutions. That work shaped my bias toward operable systems, clear diagnostics, boring automation, and software that survives contact with production users.

## Current focus

AI-agent quality control, auditable automation, Mac, Windows, iPhone, and Watch apps, and practical developer tooling.

Based in Manila, working globally.

[LinkedIn](https://www.linkedin.com/in/johan-thoren)
