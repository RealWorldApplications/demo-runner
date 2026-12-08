# Presenter & Live-Coding Guide: Dive into Game Development with Flutter & Flame

**Event:** GDG Tampa Bay Virtual Meetup  
**Title:** *Dive into Game Development: Building 2D Web Games with Flutter & Flame*  
**Project:** **Gulf Stream Mini-Sub** (`demo_runner`)  
**Duration:** 60 Minutes (6 runnable checkpoints)

---

## 1. Presenter Pre-Flight Checklist

1. **Clone / open the repo on the `starter` branch:**
   ```bash
   git checkout starter
   flutter pub get
   flutter run -d chrome
   ```
2. **Keep `main` handy** in a second terminal or IDE window in case you want to show the finished experience first (`git checkout main`) or diff a step.
3. **Show the end state for 60 seconds first:** Before live-coding on `starter`, run `main` in Chrome so attendees know what they are building—fly through a couple of jellyfish, collect a pearl, press **`D`** to flash Flame's debug hitboxes, and crash to show screen-shake + Game Over overlay. Then switch to `starter` (`git checkout starter`) and Hot Restart (`Shift+R`).
4. **Hot Reload vs. Hot Restart reminder for attendees:**
   - Editing `render(Canvas)` or `update(double dt)` works with **Hot Reload (`r`)**.
   - Editing `onLoad()` (adding new components or hitboxes) requires **Hot Restart (`Shift + R`)** because `onLoad()` runs once when a component mounts.

---

## 2. Live-Coding Run of Show (60 Minutes)

| Time | Stage | Meetup Agenda Topic | File(s) Edited / Shown |
| :--- | :--- | :--- | :--- |
| **0:00 – 0:11** | **Kickoff** | Intro, Code of Conduct, Repo Setup, Live Demo (`main`), Starter Tour & Architecture | `README.md`, IDE Tree, `lib/main.dart` |
| **0:11 – 0:16** | **Stage 0** | The Flame Game Loop & Procedural Canvas | `ocean_background.dart` |
| **0:16 – 0:26** | **Stage 1** | Mini-Sub Flipbook Animation & Single-Touch Controls | `minisub_player.dart`, `ocean_runner_game.dart` |
| **0:26 – 0:36** | **Stage 2** | Component-Based Architecture (Obstacles & Pearls) | `obstacle_component.dart`, `pearl_collectible.dart`, `ocean_runner_game.dart` |
| **0:36 – 0:44** | **Stage 3** | Collision Detection, Live Hitboxes (`D`) & Flutter Overlays | `minisub_player.dart`, `obstacle_component.dart`, `pearl_collectible.dart`, `lib/main.dart` |
| **0:44 – 0:52** | **Stage 4** | Dynamic Visuals (Particles, Shake) & Zero-Asset Audio | `bubble_particles.dart`, `ocean_runner_game.dart`, `audio_synth.dart` |
| **0:52 – 1:00** | **Stage 5** | Web Optimization, Weekend Challenges & Q&A | Walkthrough & Q&A |

---

## Pre-Stage 0 (`0:07 – 0:11`): Starter Code Tour & Architecture

Before editing any code, walk top-to-bottom through the `starter` branch in your IDE:
- `pubspec.yaml` — Only `flame` and `audioplayers` (zero external `assets:`!).
- `WORKSHOP_GUIDE.md` — Every live-coding snippet in order.
- `lib/main.dart` — Pure Flutter: mounts `GameWidget<OceanRunnerGame>.controlled` with `overlayBuilderMap` (`MenuOverlay`, `HudOverlay`, `GameOverOverlay`) and a shared `FocusNode`.
- `lib/game/ocean_runner_game.dart` — The coordinator: `FlameGame` loop (`onLoad`, `update`, `render`), state, scroll speed, and wave spawner.
- `lib/game/audio_synth.dart` — Pre-built in-memory 16-bit PCM WAV synthesizer.
- `lib/game/components/` — One file per game actor (`ocean_background.dart`, `minisub_player.dart`, `obstacle_component.dart`, `pearl_collectible.dart`, `bubble_particles.dart`).
- `test/widget_test.dart` — Smoke tests for `GameWidget` and `OceanAudio`.

> **Audience Check-In:** Have attendees search `TODO (Stage` (`Cmd+Shift+F` / `Ctrl+Shift+F`) to see the exact workshop checkpoints.

---

## Stage 0 (0:11 – 0:16): The Flame Game Loop & Procedural Ocean Canvas

### What to Say to the Audience
- *"Flutter already uses Skia/Impeller to paint 60–120 FPS widgets onto a Canvas. Flame simply gives us a dedicated game loop (`update(dt)` + `render(canvas)`) wrapped inside a normal Flutter widget: `GameWidget`."*
- Explain `dt` (**delta time**, seconds since the previous frame): multiplying speeds by `dt` ensures the game moves at the exact same speed on a 60 Hz laptop, a 120 Hz ProMotion tablet, or a throttled browser tab.
- Walk through `lib/main.dart` briefly to show `GameWidget<OceanRunnerGame>.controlled` and how `FlameGame` mounts inside `Scaffold`.
- Open `lib/game/components/ocean_background.dart` and look for **`TODO (Stage 0)`**.

### What to Edit in Stage 0
Only **1 file** changes in Stage 0: **`lib/game/components/ocean_background.dart`**.  
*(Note: `lib/game/ocean_runner_game.dart` already mounts `OceanBackground()` in `onLoad()` on the `starter` branch—no edits needed there yet!)*

### Live Code — `lib/game/components/ocean_background.dart`

**Edit 1: Replace `update(double dt)`** (at `// TODO (Stage 0): Advance _elapsedTime, _scrollDistance, and rising _bubbles.`):

```dart
  @override
  void update(double dt) {
    super.update(dt);
    _elapsedTime += dt;
    _scrollDistance += game.currentScrollSpeed * dt;

    for (final bubble in _bubbles) {
      bubble.yRatio -= (bubble.speedY * dt) / max(size.y, 1.0);
      if (bubble.yRatio < -0.05) {
        bubble.yRatio = 1.05;
      }
    }
  }
```

**Edit 2: Replace `render(Canvas canvas)`** (replacing the flat `Color(0xFF031B36)` rectangle and `// TODO (Stage 0): Replace flat background...` comment):

```dart
  @override
  void render(Canvas canvas) {
    if (size.x <= 0 || size.y <= 0) return;

    final rect = Rect.fromLTWH(0, 0, size.x, size.y);

    // 1. Deep Gulf Stream vertical gradient
    final bgPaint = Paint()
      ..shader = ui.Gradient.linear(
        Offset.zero,
        Offset(0, size.y),
        const [
          Color(0xFF06325C),
          Color(0xFF031B36),
          Color(0xFF010B18),
        ],
        const [0.0, 0.55, 1.0],
      );
    canvas.drawRect(rect, bgPaint);

    // 2. Shimmering surface sunbeams
    _drawSunbeams(canvas);

    // 3. Far parallax reef ridge (0.35x scroll speed)
    _drawParallaxRidge(
      canvas: canvas,
      offset: _scrollDistance * 0.35,
      baseHeight: size.y * 0.78,
      amplitude: 28,
      wavelength: 210,
      color: const Color(0xFF042442),
    );

    // 4. Near parallax seabed ridge (0.85x scroll speed)
    _drawParallaxRidge(
      canvas: canvas,
      offset: _scrollDistance * 0.85,
      baseHeight: size.y * 0.89,
      amplitude: 18,
      wavelength: 135,
      color: const Color(0xFF021428),
    );

    // 5. Rising ambient bubbles
    final bubbleFill = Paint()..color = const Color(0x2890E0EF);
    final bubbleStroke = Paint()
      ..color = const Color(0x45CAF0F8)
      ..style = PaintingStyle.stroke
      ..strokeWidth = 1.0;

    for (final bubble in _bubbles) {
      final bx =
          (bubble.xRatio * size.x + sin(_elapsedTime * 1.6 + bubble.driftPhase) * 8) %
              size.x;
      final by = bubble.yRatio * size.y;
      canvas.drawCircle(Offset(bx, by), bubble.radius, bubbleFill);
      canvas.drawCircle(Offset(bx, by), bubble.radius, bubbleStroke);
    }
  }
```

### Walkthrough Only (Already Wired in `starter`) — `lib/game/ocean_runner_game.dart` (`onLoad`)
Show attendees how `OceanRunnerGame.onLoad()` mounts `OceanBackground()` and `MiniSubPlayer()`:
```dart
  @override
  Future<void> onLoad() async {
    await super.onLoad();
    await OceanAudio.instance.init();
    await add(OceanBackground());
    player = MiniSubPlayer();
    await add(player);
  }
```

### Checkpoint 0 Verification
Run **Hot Reload (`r`)** in the Flutter terminal (or **Hot Restart (`Shift+R`)**). Chrome shows the animated Gulf Stream gradient, swaying sunbeams, scrolling seabed silhouettes, rising bubbles, and the **GULF STREAM MINI-SUB** start overlay.

---

## Stage 1 (0:16 – 0:26): Mini-Sub Player, Flipbook Animation & Touch Physics

### What to Say to the Audience
- **The 4-Page Flipbook Analogy (`MiniSubSprites.createAnimation()`):**
  - *"Think of a sprite animation like a tiny flipbook—you draw a few slightly different pictures and flip through them fast. Normally you'd load a PNG sprite sheet from Figma or Aseprite. Tonight, so nobody has to download image files, we build that 4-page flipbook right in Dart at startup:"*
    1. `ui.PictureRecorder` + `Canvas` gives us an invisible sketchpad in memory, and we draw the yellow sub 4 times—changing just the propeller blade spread on each frame.
    2. `picture.toImage(96, 56)` snaps a frozen texture of each drawing so Flame doesn't redraw those shapes 60 times a second—it's now a real `Sprite`.
    3. `SpriteAnimation.spriteList(frames, stepTime: 0.08)` tells Flame to flip to the next frame every 80 ms.
    4. Later, you can swap this one method for a PNG sprite sheet without touching a single line of physics or collision code.
- Explain single-touch runner physics:
  - Constant downward gravity (`velocityY += gravity * dt`).
  - Tap / Space applies an upward impulse (`velocityY = thrustImpulse`, `-320.0` since `y = 0` is the top edge).
  - Pitch rotation (`angle`) maps vertical velocity so the sub noses up when climbing and pitches down when diving.

### Live Code — `lib/game/components/minisub_player.dart`
Fill in **`TODO (Stage 1)`** in `thrust()` and `update(double dt)`:

```dart
  void thrust() {
    velocityY = thrustImpulse;
  }
```

```dart
  @override
  void update(double dt) {
    super.update(dt);

    if (game.state == GameState.menu) {
      _idleTime += dt;
      final safeHeight = max(game.size.y, 120.0);
      position.y = safeHeight * 0.5 + sin(_idleTime * 2.5) * 10;
      angle = sin(_idleTime * 2.5) * 0.05;
      return;
    }

    if (game.state != GameState.playing) {
      return;
    }

    velocityY += gravity * dt;
    position.y += velocityY * dt;

    final maxY = max(48.0, game.size.y - 48.0);
    if (position.y <= 48.0) {
      position.y = 48.0;
      if (velocityY < 0) velocityY = 0;
    } else if (position.y >= maxY) {
      position.y = maxY;
      if (velocityY > 0) velocityY = 0;
    }

    angle = (velocityY / 650.0).clamp(-0.42, 0.52);
  }
```

### Live Code — `lib/game/ocean_runner_game.dart` (Input Callbacks)
`triggerPlayerThrust()` is already wired on `starter` (`player.thrust();`). Fill in **`TODO (Stage 1)`** inside `onTapDown` and `onKeyEvent`:

```dart
  @override
  void onTapDown(TapDownEvent event) {
    super.onTapDown(event);
    if (state == GameState.playing) {
      triggerPlayerThrust();
    } else if (state == GameState.menu) {
      startGame();
    }
  }

  @override
  KeyEventResult onKeyEvent(
    KeyEvent event,
    Set<LogicalKeyboardKey> keysPressed,
  ) {
    if (event is KeyDownEvent) {
      if (event.logicalKey == LogicalKeyboardKey.space ||
          event.logicalKey == LogicalKeyboardKey.arrowUp ||
          event.logicalKey == LogicalKeyboardKey.keyW) {
        if (state == GameState.playing) {
          triggerPlayerThrust();
        } else {
          startGame();
        }
        return KeyEventResult.handled;
      }

      if (event.logicalKey == LogicalKeyboardKey.keyD) {
        toggleDebugHitboxes();
        return KeyEventResult.handled;
      }

      if (event.logicalKey == LogicalKeyboardKey.keyM) {
        toggleMute();
        return KeyEventResult.handled;
      }
    }
    return KeyEventResult.ignored;
  }
```

### Checkpoint 1 Verification
Hot Reload (`r`), click **DIVE IN**, and tap/click or press `Space`. The animated yellow Mini-Sub tilts up on thrust and sinks smoothly under gravity!

---

## Stage 2 (0:26 – 0:36): Component-Based Architecture — Obstacles & Pearls

### What to Say to the Audience
- *"Right now our sub dives and thrusts smoothly, and the ocean background scrolls behind us—but the Gulf Stream is completely empty! In Stage 2, we're going to populate the ocean with bioluminescent jellyfish, jagged coral spires, and bonus pearls, and wire up a wave spawner to keep them coming."*
- *"If you're coming from Flutter, Flame's **Component Tree** will feel right at home—it works just like Flutter's **Widget Tree**. Instead of stuffing giant arrays of obstacles and pearls into `OceanRunnerGame.update()` and looping through them manually, every obstacle and pearl is its own self-contained `PositionComponent`."*
- *"Once our game drops a component into the tree with `add(...)`, that component takes full ownership of its lifecycle: it moves itself left every frame, animates its own bobbing motion, checks when the player has safely cleared it, and cleans itself up with `removeFromParent()` once it drifts off-screen."*
- *"One quick heads-up before we code: at the end of Stage 2, our mini-sub will still fly straight through jellyfish and pearls without crashing or collecting them. That's completely on purpose! We're separating **movement, spawning, and cleanup** (Stage 2) from **collision hitboxes** (Stage 3) so we can verify the pacing and difficulty curve first."*

### What We're Editing in Stage 2
We'll touch **3 files** in order—first teaching each component how to move on its own, then teaching the game when and where to spawn them:
1. `lib/game/components/obstacle_component.dart` — scroll left, bob jellyfish, award pass points, and self-destruct off-screen.
2. `lib/game/components/pearl_collectible.dart` — scroll left with a gentle floating bob and clean up off-screen.
3. `lib/game/ocean_runner_game.dart` — ramp speed and spawn rate over time in `update(dt)` and build fair, varied waves in `_spawnWave()`.

### Live Code — `lib/game/components/obstacle_component.dart`

**Walkthrough as you edit `update(double dt)` (replacing `TODO (Stage 2)`):**
- **Freeze when paused or crashed:** We start with `if (game.state != GameState.playing) return;`. That way, the moment you hit a hazard on Game Over, every obstacle freezes right where it is so you can see what you ran into instead of everything sliding off-screen behind the overlay.
- **Drive the animation clock (`_phase`):** If you peek down at `_renderJellyfish`, it already uses `sin(_phase + i * 0.9)` to wave its four tentacles—and `onLoad()` seeds `_phase` from `position.x` so neighboring jellyfish don't pulse in robotic lockstep. Incrementing `_phase += dt * 3.0` brings both the tentacles and the bobbing motion to life.
- **Scroll at the game's live speed:** Thanks to `HasGameReference<OceanRunnerGame>`, the obstacle just reads `game.currentScrollSpeed` and moves left by `currentScrollSpeed * dt`. As the run goes on and the game speeds up, every obstacle automatically speeds up with it.
- **Bob jellyfish, keep coral anchored:** Coral spires stay planted on the ceiling (`fromTop: true`) or seafloor (`fromTop: false`), while jellyfish drift up and down ±26 px around their starting `_baseY`. We clamp `position.y` between `36.0` and `game.size.y - size.y - 36.0` so a jellyfish never bobs out of sight on a shorter browser window.
- **Award +1 point exactly once:** As soon as the obstacle's trailing edge (`position.x + size.x`) slips past the sub (`game.player.position.x`), we flip `_passed = true` and call `game.incrementObstacleScore()`. That `_passed` flag is important—without it, you'd score +1 on *every single frame* after passing one obstacle!
- **Clean up after yourself:** Once the obstacle clears the left edge (`position.x < -size.x - 40`), it calls `removeFromParent()` to pull itself out of the component tree. No leaked components, no creeping memory usage.

```dart
  @override
  void update(double dt) {
    super.update(dt);
    if (game.state != GameState.playing) return;

    _phase += dt * 3.0;
    position.x -= game.currentScrollSpeed * dt;

    if (type == ObstacleType.jellyfish) {
      final maxTop = max(36.0, game.size.y - size.y - 36.0);
      position.y = (_baseY + sin(_phase) * 26).clamp(36.0, maxTop);
    }

    if (!_passed && position.x + size.x < game.player.position.x) {
      _passed = true;
      game.incrementObstacleScore();
    }

    if (position.x < -size.x - 40) {
      removeFromParent();
    }
  }
```

### Live Code — `lib/game/components/pearl_collectible.dart`

**Walkthrough as you edit `update(double dt)` (replacing `TODO (Stage 2)`):**
- Notice how clean and familiar this is! Just like `ObstacleComponent`, a pearl is its own `PositionComponent` with `HasGameReference<OceanRunnerGame>`.
- We advance `_phase` a bit faster (`dt * 4.0`) than the jellyfish. That single value drives *two* visual details: the subtle ±12 px vertical bob around `_baseY`, and the golden halo pulse already coded inside `render(Canvas)`.
- It scrolls left at the exact same `game.currentScrollSpeed * dt` so pearls stay aligned with the obstacles they spawned beside, and calls `removeFromParent()` once it exits past `x < -50`.
- *(Fun detail to point out to attendees: `PearlCollectible` already has a `collect()` method ready to award +5 points and remove itself—we'll hook that up to the player's hitbox in Stage 3.)*

```dart
  @override
  void update(double dt) {
    super.update(dt);
    if (game.state != GameState.playing) return;

    _phase += dt * 4.0;
    position.x -= game.currentScrollSpeed * dt;
    position.y = _baseY + sin(_phase) * 12;

    if (position.x < -50) {
      removeFromParent();
    }
  }
```

### Live Code — `lib/game/ocean_runner_game.dart` (Wave Spawner)

**Walkthrough as you edit `update(double dt)` and `_spawnWave()` (replacing `TODO (Stage 2)`):**
- **Part 1 — Pacing & progressive difficulty in `update(double dt)`:**
  - While `state == GameState.playing`, we tick `elapsedRunTime += dt`. That one timer quietly ramps the whole game: `currentScrollSpeed` starts at `210` px/s and climbs by `10` px/s every second up to a cap of `430` px/s (`+220`).
  - Meanwhile, `_spawnTimer` counts down toward zero (notice `startGame()` initializes it to `0.6` seconds so the first wave shows up right away instead of leaving an awkward empty stretch).
  - Each time `_spawnTimer <= 0`, we call `_spawnWave()` and schedule the next wave: `minInterval` tightens gradually from `1.65s` down to a `0.85s` floor so the game stays intense without ever turning into an impossible wall, and adding `_rng.nextDouble() * 0.55` gives the waves a natural, non-robotic rhythm.
- **Part 2 — Spawning fair, readable waves in `_spawnWave()`:**
  - We spawn everything at `size.x + 60.0`—just off the right edge of the viewport—so obstacles glide smoothly onto screen instead of popping into existence mid-frame.
  - A weighted random roll (`roll < 0.52`) picks roughly **52% coral spires** and **48% jellyfish**:
    - **Coral spires** randomly hang from the top (`fromTop: true`, `y = 0`) or rise from the seafloor (`fromTop: false`, `y = size.y - height`). Crucially, we cap their height at `44%` of `size.y` (`max(90.0, size.y * 0.44)`) so there's always plenty of room to fly past, even if someone resizes their browser window short. About **65% of the time**, we drop a companion pearl out in the open water on the *opposite* side of the spire to reward daring lines.
    - **Jellyfish** spawn in a safe vertical band (`64` px from the top down to `132` px from the bottom so their bobbing stays onscreen), and **55% of the time** spawn a pearl slightly behind them (`spawnX + 95`) in the opposite half of the screen—above a low jellyfish or below a high one—giving players a fun weave pattern to chase.
  - **Tiny pro tip (`..debugMode = debugModeNotifier.value`):** Notice that cascade operator on every newly created obstacle and pearl! If you've already pressed **`D`** to show Flame's debug bounds, newly spawned waves automatically inherit `debugMode` instead of spawning without outlines. *(And `startGame()` already clears out old `ObstacleComponent` and `PearlCollectible` children on restart, so every new dive starts with a clean ocean.)*

```dart
    if (state != GameState.playing) return;

    elapsedRunTime += dt;
    _spawnTimer -= dt;

    if (_spawnTimer <= 0) {
      _spawnWave();
      final minInterval = max(0.85, 1.65 - elapsedRunTime * 0.014);
      _spawnTimer = minInterval + _rng.nextDouble() * 0.55;
    }
```

```dart
  void _spawnWave() {
    if (size.x <= 0 || size.y <= 0) return;

    final spawnX = size.x + 60.0;
    final roll = _rng.nextDouble();

    if (roll < 0.52) {
      final fromTop = _rng.nextBool();
      final maxSpireHeight = max(90.0, size.y * 0.44);
      final height = 90.0 + _rng.nextDouble() * (maxSpireHeight - 90.0);
      final obstacleY = fromTop ? 0.0 : size.y - height;

      final spire = ObstacleComponent(
        type: ObstacleType.coralSpire,
        position: Vector2(spawnX, obstacleY),
        fromTop: fromTop,
        height: height,
      )..debugMode = debugModeNotifier.value;
      add(spire);

      if (_rng.nextDouble() < 0.65) {
        final pearlY = fromTop
            ? min(size.y - 60.0, height + 75.0 + _rng.nextDouble() * 60.0)
            : max(60.0, obstacleY - 75.0 - _rng.nextDouble() * 60.0);
        final pearl = PearlCollectible(
          position: Vector2(spawnX + 24, pearlY),
        )..debugMode = debugModeNotifier.value;
        add(pearl);
      }
    } else {
      final minY = 64.0;
      final maxY = max(minY + 10, size.y - 132.0);
      final jellyY = minY + _rng.nextDouble() * (maxY - minY);

      final jellyfish = ObstacleComponent(
        type: ObstacleType.jellyfish,
        position: Vector2(spawnX, jellyY),
      )..debugMode = debugModeNotifier.value;
      add(jellyfish);

      if (_rng.nextDouble() < 0.55) {
        final pearlY = jellyY > size.y * 0.5
            ? max(64.0, jellyY - 85.0)
            : min(size.y - 64.0, jellyY + 130.0);
        final pearl = PearlCollectible(
          position: Vector2(spawnX + 95, pearlY),
        )..debugMode = debugModeNotifier.value;
        add(pearl);
      }
    }
  }
```

### Checkpoint 2 Verification
Hot Reload (`r`), click **DIVE IN**. Bioluminescent jellyfish, coral spires, and pearls scroll smoothly from right to left, jellyfish bob gently in the current, and your **SCORE** ticks up as each obstacle clears your mini-sub! (You'll still pass harmlessly through hazards and pearls—we'll turn on collisions next in Stage 3.)

---

## Stage 3 (0:36 – 0:44): Collision Detection & Flutter Overlays

### What to Say to the Audience
- *"Notice the sub passes right through obstacles right now—let's turn on Flame's collision system!"*
- Explain **3 key Flame collision patterns**:
  1. Mix `HasCollisionDetection` onto `OceanRunnerGame`.
  2. Attach a forgiving `CircleHitbox` to `MiniSubPlayer` (smaller than the `88×52` hull feels *fairer* to players!) and `CollisionType.passive` hitboxes to obstacles/pearls so obstacles don't waste CPU colliding with each other.
  3. Mix `CollisionCallbacks` onto `MiniSubPlayer` and react in `onCollisionStart`.
- **Bridging Flame State & Flutter Overlays (`lib/main.dart`):**
  - Never call `setState()` every frame inside `update(dt)`—use `ValueNotifier<int>` + `ValueListenableBuilder` so only the tiny `_HudPill` widgets rebuild when score/pearls change.
  - Show how `GameWidget.overlayBuilderMap` toggles `MenuOverlay`, `HudOverlay`, and `GameOverOverlay`, and how a shared `FocusNode` (`_gameFocusNode.requestFocus()`) returns keyboard focus to Flame right after clicking **DIVE IN**!

### Live Code — Hitboxes (`minisub_player.dart`, `obstacle_component.dart`, `pearl_collectible.dart`)
1. In `MiniSubPlayer.onLoad()` (`lib/game/components/minisub_player.dart`):
```dart
    add(
      CircleHitbox(
        radius: 19,
        position: Vector2(46, 26),
        anchor: Anchor.center,
      ),
    );
```
2. In `MiniSubPlayer.onCollisionStart(...)`:
```dart
  @override
  void onCollisionStart(
    Set<Vector2> intersectionPoints,
    PositionComponent other,
  ) {
    super.onCollisionStart(intersectionPoints, other);
    if (game.state != GameState.playing) return;

    if (other is ObstacleComponent) {
      game.handlePlayerCrash(position.clone());
    } else if (other is PearlCollectible) {
      other.collect();
    }
  }
```
3. In `ObstacleComponent.onLoad()` (`lib/game/components/obstacle_component.dart`):
```dart
    if (type == ObstacleType.jellyfish) {
      add(
        CircleHitbox(
          radius: 21,
          position: Vector2(27, 25),
          anchor: Anchor.center,
          collisionType: CollisionType.passive,
        ),
      );
    } else {
      add(
        RectangleHitbox(
          size: Vector2(32, max(24.0, size.y - 14)),
          position: Vector2(8, fromTop ? 0 : 14),
          collisionType: CollisionType.passive,
        ),
      );
    }
```
4. In `PearlCollectible.onLoad()` (`lib/game/components/pearl_collectible.dart`):
```dart
    add(
      CircleHitbox(
        radius: 15,
        position: Vector2.all(18),
        anchor: Anchor.center,
        collisionType: CollisionType.passive,
      ),
    );
```

### Checkpoint 3 Verification
Hot Restart (`Shift+R`). Start a dive, then **press `D`** (or click the bug icon in the top right) to display Flame's live hitbox outlines! Collect a pearl to see `PEARLS` + `SCORE (+5)` update instantly in the Flutter HUD, then touch a jellyfish or spire to trigger the **HULL BREACH!** Game Over overlay.

---

## Stage 4 (0:44 – 0:52): Dynamic Visuals (Particles) & Zero-Asset Audio

### What to Say to the Audience
- *"Right now the game works, but it doesn't feel alive yet. Game feel—often called 'juice'—comes from immediate visual and audio feedback."*
- Show `lib/game/components/bubble_particles.dart`: `ParticleSystemComponent` wraps `Particle.generate`, `AcceleratedParticle` (velocity + gravity/drag), and `ComputedParticle` (alpha fade over `particle.progress`).
- Briefly open `lib/game/audio_synth.dart` to show the presenter magic trick: synthesizing 16-bit mono PCM WAV headers + sine sweeps into a `Uint8List` and playing them with `BytesSource(..., mimeType: 'audio/wav')`—zero external `.mp3` or `.wav` files!

### Live Code — `lib/game/components/bubble_particles.dart`
Replace the `BubbleParticles` body with `static final Random _rng = Random();` and all 3 particle factories (`thrustBurst`, `pearlSparkle`, `crashExplosion`):

```dart
class BubbleParticles {
  static final Random _rng = Random();

  static ParticleSystemComponent thrustBurst(Vector2 origin) {
    return ParticleSystemComponent(
      particle: Particle.generate(
        count: 10,
        lifespan: 0.45,
        generator: (index) {
          final speed = Vector2(
            -90 - _rng.nextDouble() * 80,
            (_rng.nextDouble() - 0.5) * 70 - 20,
          );
          final radius = 2.2 + _rng.nextDouble() * 3.4;
          return AcceleratedParticle(
            position: origin.clone(),
            speed: speed,
            acceleration: Vector2(0, -45),
            child: ComputedParticle(
              renderer: (canvas, particle) {
                final alpha = (1.0 - particle.progress).clamp(0.0, 1.0);
                final paint = Paint()
                  ..color = Color.fromRGBO(144, 224, 239, alpha * 0.85)
                  ..style = PaintingStyle.stroke
                  ..strokeWidth = 1.5;
                canvas.drawCircle(
                  Offset.zero,
                  radius * (1 + particle.progress * 0.4),
                  paint,
                );
              },
            ),
          );
        },
      ),
    );
  }

  static ParticleSystemComponent pearlSparkle(Vector2 origin) {
    return ParticleSystemComponent(
      particle: Particle.generate(
        count: 18,
        lifespan: 0.55,
        generator: (index) {
          final angle = (index / 18) * pi * 2 + _rng.nextDouble() * 0.3;
          final magnitude = 60 + _rng.nextDouble() * 110;
          final speed = Vector2(cos(angle) * magnitude, sin(angle) * magnitude);
          final isGold = index.isEven;
          return AcceleratedParticle(
            position: origin.clone(),
            speed: speed,
            acceleration: -speed * 0.9,
            child: ComputedParticle(
              renderer: (canvas, particle) {
                final alpha = (1.0 - particle.progress).clamp(0.0, 1.0);
                final color = isGold
                    ? Color.fromRGBO(255, 209, 102, alpha)
                    : Color.fromRGBO(144, 224, 239, alpha);
                canvas.drawCircle(
                  Offset.zero,
                  3.5 * (1.0 - particle.progress * 0.6),
                  Paint()..color = color,
                );
              },
            ),
          );
        },
      ),
    );
  }

  static ParticleSystemComponent crashExplosion(Vector2 origin) {
    return ParticleSystemComponent(
      particle: Particle.generate(
        count: 28,
        lifespan: 0.7,
        generator: (index) {
          final angle = _rng.nextDouble() * pi * 2;
          final magnitude = 70 + _rng.nextDouble() * 190;
          final speed = Vector2(cos(angle) * magnitude, sin(angle) * magnitude);
          final radius = 2.8 + _rng.nextDouble() * 4.5;
          return AcceleratedParticle(
            position: origin.clone(),
            speed: speed,
            acceleration: Vector2(0, 140),
            child: ComputedParticle(
              renderer: (canvas, particle) {
                final alpha = (1.0 - particle.progress).clamp(0.0, 1.0);
                final color = index % 3 == 0
                    ? Color.fromRGBO(255, 107, 107, alpha)
                    : Color.fromRGBO(255, 230, 109, alpha);
                canvas.drawCircle(
                  Offset.zero,
                  radius * (1.0 - particle.progress * 0.5),
                  Paint()..color = color,
                );
              },
            ),
          );
        },
      ),
    );
  }
}
```

### Live Code — `lib/game/ocean_runner_game.dart` (Particles, Screen Shake & Sound)
Update `triggerPlayerThrust`, `handlePearlCollected`, `handlePlayerCrash`, and `render`:

```dart
  void triggerPlayerThrust() {
    if (state != GameState.playing) return;
    player.thrust();
    final emitterOrigin = Vector2(
      player.position.x - 36,
      player.position.y + 4,
    );
    add(BubbleParticles.thrustBurst(emitterOrigin));
    OceanAudio.instance.playSwim();
  }

  void handlePearlCollected(Vector2 worldPos) {
    if (state != GameState.playing) return;
    pearlsNotifier.value += 1;
    scoreNotifier.value += 5;
    if (scoreNotifier.value > highScoreNotifier.value) {
      highScoreNotifier.value = scoreNotifier.value;
    }
    add(BubbleParticles.pearlSparkle(worldPos));
    OceanAudio.instance.playPearl();
  }

  void handlePlayerCrash(Vector2 worldPos) {
    if (state != GameState.playing) return;
    state = GameState.gameOver;
    _shakeTime = 0.35;

    if (scoreNotifier.value > highScoreNotifier.value) {
      highScoreNotifier.value = scoreNotifier.value;
    }

    add(BubbleParticles.crashExplosion(worldPos));
    OceanAudio.instance.playCrash();
    overlays.add(gameOverOverlay);
  }
```

At the top of `update(double dt)` (right after `super.update(dt);`, at `// TODO (Stage 4): Decrement _shakeTime toward 0.0.`):
```dart
    if (_shakeTime > 0) {
      _shakeTime = max(0.0, _shakeTime - dt);
    }
```

And override `render(Canvas canvas)`:
```dart
  @override
  void render(Canvas canvas) {
    if (_shakeTime > 0) {
      final intensity = (_shakeTime / 0.35) * 9.0;
      final dx = (_rng.nextDouble() * 2 - 1) * intensity;
      final dy = (_rng.nextDouble() * 2 - 1) * intensity;
      canvas.save();
      canvas.translate(dx, dy);
      super.render(canvas);
      canvas.restore();
      return;
    }
    super.render(canvas);
  }
```

### Checkpoint 4 Verification
Hot Reload (`r`), dive in, and test:
- Every tap spawns cavitation bubble rings + plays the hydro-thruster pulse.
- Grabbing a pearl triggers a golden-aqua radial burst + D5→A5 chime.
- Hitting a coral spire shakes the screen, bursts debris particles, and plays the underwater hull thud.

---

## Stage 5 (0:52 – 1:00): Web Optimization, Challenges & Q&A

Walk through these 5 web performance takeaways with your audience:

1. **Minimal Bundle Overhead (Procedural Canvas + In-Memory Audio)**  
   No sprite sheets, texture atlases, or `.mp3`/`.wav` assets to download over slow cellular connections. Initial page load stays lean.
2. **Strict Component Lifecycle Cleanup (`removeFromParent()`)**  
   Every off-screen obstacle, off-screen pearl, and finished `ParticleSystemComponent` automatically removes itself from the Flame tree so memory and frame times stay flat even after 10+ minutes of play.
3. **Broadphase Collision Pruning (`CollisionType.passive`)**  
   Setting obstacles and pearls to `CollisionType.passive` ensures Flame only tests collisions against active hitboxes (`MiniSubPlayer`), avoiding unnecessary $O(n^2)$ obstacle-vs-obstacle intersection checks.
4. **Responsive Web & Tablet Viewports**  
   - Our game adapts fluidly to `game.size` across mobile, tablet, and widescreen desktop browsers using percentage anchors (`size.x * 0.22`) and `SafeArea` Flutter overlays.
   - Tip for pixel-art or fixed-aspect games: Flame also provides `CameraComponent.withFixedResolution(width: 960, height: 540)` when you want locked virtual coordinates inside a `World`.
5. **Testing & Deploying Smoothly to the Web**
   ```bash
   # Verify GameWidget overlays & OceanAudio WAV synthesis before shipping
   flutter test

   # Build with WebAssembly (WASM) for fast startup & 60+ FPS compute
   flutter build web --wasm

   # Or standard JS release build
   flutter build web --release
   ```
   Host the resulting `build/web` directory statically on **Firebase Hosting**, **Cloudflare Pages**, or **GitHub Pages**.

### 4 Weekend Challenges for Attendees
- **Bubble Shield Power-Up:** Spawn an invulnerability ring that absorbs one jellyfish hit.
- **Persistent High Score:** Save best depth score locally using `shared_preferences` on Web.
- **Custom Sprite Sheets:** Swap `MiniSubSprites` for an Aseprite PNG via `images.load()`.
- **Ambient Sonar & Music:** Layer a gentle procedural underwater chord loop in `OceanAudio` with mute toggle.

**Further Reading:** `docs.flame-engine.org`  •  `flutter.dev/games`

---

## 3. Presenter Troubleshooting FAQ

- **No sound in Chrome until first click?**  
  Browser autoplay policies block Web Audio before a user gesture. Clicking **DIVE IN** unlocks browser audio immediately—and `OceanAudio` safely ignores pre-gesture errors.
- **Spacebar doesn't thrust right after clicking "DIVE IN"?**  
  `lib/main.dart` passes a shared `FocusNode` (`_gameFocusNode`) into `GameWidget` and calls `_gameFocusNode.requestFocus()` whenever an overlay button is clicked so keyboard controls stay locked onto Flame.
- **Hot Reload didn't add my new hitbox?**  
  `onLoad()` only executes when a component mounts. Use **Hot Restart (`Shift+R`)** in the Flutter terminal after modifying `onLoad()`.
- **How do I switch `MiniSubPlayer` from procedural Canvas drawing to a sprite sheet?**  
  `MiniSubPlayer` already extends `SpriteAnimationComponent` with `HasGameReference<OceanRunnerGame>`, so you only need three changes:
  1. **Add the image and register assets in `pubspec.yaml`:** Place your PNG in `assets/images/minisub_sheet.png` (Flame automatically prefixes image loads with `assets/images/`) and add:
     ```yaml
     flutter:
       uses-material-design: true
       assets:
         - assets/images/
     ```
  2. **Replace `MiniSubSprites.createAnimation()` in `lib/game/components/minisub_player.dart` (`onLoad`):**
     - *Single animation (simplest):*
       ```dart
       animation = await game.loadSpriteAnimation(
         'minisub_sheet.png',
         SpriteAnimationData.sequenced(
           amount: 4,                    // total frames
           stepTime: 0.08,               // seconds per frame
           textureSize: Vector2(96, 56), // width x height of one frame
           // amountPerRow: 4,           // only needed for multi-row grids
         ),
       );
       ```
     - *Multi-row sheet (e.g., idle/thrust/crash) using `package:flame/sprite.dart`:*
       ```dart
       final image = await game.images.load('minisub_sheet.png');
       final sheet = SpriteSheet(image: image, srcSize: Vector2(96, 56));
       animation = sheet.createAnimation(row: 0, stepTime: 0.08, from: 0, to: 4);
       ```
       *(For multiple switchable states, change `SpriteAnimationComponent` to `SpriteAnimationGroupComponent<SubState>` and assign each row to `animations`.)*
  3. **Clean up & match sizing:** Delete the `MiniSubSprites` class (and unused `dart:ui` / `flutter/material.dart` imports), adjust `size: Vector2(88, 52)` and the Stage 3 `CircleHitbox` if your frame aspect ratio differs, and set `paint.filterQuality = FilterQuality.none;` in `onLoad()` if using pixel art.
