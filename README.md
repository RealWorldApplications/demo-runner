# Gulf Stream Mini-Sub 🌊🚢

**GDG Tampa Bay — Dive into Game Development: Building 2D Web Games with Flutter & Flame**

A lightweight, zero-asset-dependency 2D endless ocean runner built from scratch with **Flutter** and the **Flame engine**. Everything you see and hear—the animated 4-frame yellow mini-submarine, deep ocean sunbeams, bioluminescent jellyfish, coral spires, particle bubble bursts, and retro hydro-thruster sound effects—is generated procedurally in Dart at runtime.

---

## Git Branch Structure

This repository is structured into two branches so attendees can code along smoothly during the live session:

| Branch | Purpose |
| :--- | :--- |
| `main` | **Completed Working Solution.** Default branch with the full game code, particles, audio hooks, and passing widget tests. |
| `starter` | **Attendee Starter Project.** Dependencies, procedural audio synth, Mini-Sub sprite generator, and Flutter UI overlays are wired up, with guided `// TODO (Stage X)` markers where we code live together. |

To switch between branches:
```bash
# Code along with the workshop
git checkout starter

# Return to the completed solution at any time
git checkout main
```

---

## Quick Start

1. **Install dependencies**
   ```bash
   flutter pub get
   ```
2. **Run in Chrome**
   ```bash
   flutter run -d chrome
   ```
3. **Run tests**
   ```bash
   flutter test
   ```

---

## Controls

- **Tap / Click / `Space` / `↑` / `W`**: Fire hydro-thruster (swim upward)
- **`D`**: Toggle Flame hitbox debug outlines live (`debugMode`)
- **`M`**: Mute / unmute synthesized procedural sound effects

---

## Presenter & Attendee Step-by-Step Guide

Follow the full 60-minute step-by-step live coding script, speaker notes, and web optimization guide in [WORKSHOP_GUIDE.md](WORKSHOP_GUIDE.md).

---

## Resources & Further Learning

### Official Flutter & Flame Learning
* **[Flame Engine Docs](https://docs.flame-engine.org)** — Core reference for `FlameGame`, the Flame Component System (FCS), hitboxes, particles, and cameras.
* **[Flame Live Examples](https://examples.flame-engine.org)** — Interactive in-browser demos with source code for parallax, collisions, particles, shaders, and inputs.
* **[Flutter Casual Games Toolkit](https://flutter.dev/games)** — Official templates, architecture guidance, and game showcase.
* **[Brick Breaker with Flutter & Flame Codelab](https://codelabs.developers.google.com/codelabs/flutter-flame-brick-breaker)** — Hands-on Google Codelab great as a follow-up project after the meetup.
* **[Flame GitHub Repository](https://github.com/flame-engine/flame)** — Engine source code and official example games.

### Workshop APIs & Web Deployment
* **[Flutter WebAssembly (WASM) Guide](https://docs.flutter.dev/platform-integration/web/wasm)** — Details on `flutter build web --wasm` and hosting headers.
* **[`flame` on pub.dev](https://pub.dev/packages/flame)** — Package versions and changelog.
* **[`audioplayers` on pub.dev](https://pub.dev/packages/audioplayers)** — Used in [`lib/game/audio_synth.dart`](lib/game/audio_synth.dart) via `BytesSource`.
* **[Flutter `Canvas` API Docs](https://api.flutter.dev/flutter/dart-ui/Canvas-class.html)** — Reference for procedural shapes, gradients, and `ui.PictureRecorder`.

### Free 2D Art & Audio Tools (for Weekend Challenges)
* **[Kenney Assets](https://kenney.nl/assets)** — Public-domain (CC0) 2D sprites, UI packs, and sound effects.
* **[itch.io Free 2D Game Assets](https://itch.io/game-assets/free/tag-2d)** — Community sprite sheets, ocean packs, and tilesets.
* **[Piskel](https://www.piskelapp.com)** — Free browser-based pixel-art sprite sheet editor.
* **[jsfxr](https://sfxr.me)** — Browser retro sound synthesizer for prototyping jump, pickup, and crash WAV effects.
