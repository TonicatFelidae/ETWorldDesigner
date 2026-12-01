# Late Chilling Night — Collaborative Task Roadmap (Human + AI)

> **Engine:** Unity 3D (URP) — Workspace: `/Users/taniafelidae/UnityProjects/CozyRoomGame`  
> **Companion Doc:** `Late Chilling Night - GDD.md`  
> **Legend:**  
> - `[Human]` = Art curation, Unity Editor scene assembly, Blender asset prep, visual sign-off  
> - `[AI]` = C# architecture, Unity scripts, URP shaders/HLSL, UI wiring code, optimization checklists  
> - `[Both]` = Joint review / iteration

---

## Phase 0: Project Setup & Pipeline Foundation (URP + WebGL Ready)
- [ ] `[Human]` Create a new **Unity 3D (URP)** project inside `/Users/taniafelidae/UnityProjects/CozyRoomGame` (recommended: Unity 6 LTS or 2022.3 LTS) with the **WebGL Build Support** module installed in Unity Hub.
- [ ] `[Human]` Switch/verify WebGL player settings early: **WebGL 2.0**, **Brotli** compression, URP Forward Renderer (disable heavy SSAO/DOF).
- [ ] `[Human]` Install core packages via Package Manager / Asset Store:
  - Cinemachine
  - UniVRM (for `.vrm` VRoid import — use pre-imported Prefab for WebGL)
  - DOTween (Free)
  - TextMeshPro (import essentials)
- [ ] `[AI]` Set up clean Unity folder structure under `Assets/_Project/` (`Scripts/`, `ScriptableObjects/`, `Shaders/`, `Prefabs/`, `Art/`, `Audio/`, `UI/`, `Scenes/`).
- [ ] `[AI]` Create core data-driven `ScriptableObject` definitions (`LightingPresetSO`, `DecorItemSO`, `MusicTrackSO`, `SpiritRecipeSO`).

---

## Phase 1: Hero Window Nook & Asset Cohesion ("Make the Scene Perfect")
- [ ] `[Human]` Select & download key furniture from **NVIDIA SimReady / free 3D assets**:
  - Window bay / frame, cushioned bench or cozy armchair, wooden side table, bookshelf/wall shelves, books, desk lamp, mug, pillows/blanket, potted plants / winter pine garland.
- [ ] `[Human]` Prep NVIDIA USD assets in Blender (convert to `.fbx`/`.glb`, **aggressively decimate meshes for WebGL < 150k total scene tris**, cap textures to 512–1024px, clean pivots) and import into `Assets/_Project/Art/Room/`.
- [ ] `[Human]` Block out & dress the **Hero Window Nook** (tight framing matching the *Spirit City* reference: bay window center, side table right, decorated accent wall right, curtains + hanging plants framing top).
- [ ] `[Human]` Add winter / pre-Christmas hero touches: draped fairy string lights mesh around window, mini tabletop pine tree, calendar/polaroids on wall.
- [ ] `[Human]` Create or source a simple **2.5D Exterior Backdrop** outside the window (layered snowy pine silhouettes + distant warm city lights plane + sky dome).
- [ ] `[AI]` Provide a **Material Cohesion Guide & URP Post-Processing Preset** (tuning NVIDIA PBR textures to matte/cozy roughness, ACES Tonemapping, soft Bloom, warm Color Grading, Vignette).
- [ ] `[AI]` Write `LightingMoodController.cs` supporting smooth real-time transitions across all 4 winter presets (*Crisp Winter Morning*, *Cozy Dusk*, *Snowy Evening*, *Late Chilling Night*).
- [ ] `[AI]` Write `CameraShowcaseController.cs` (Cinemachine preset switching + clamped subtle mouse parallax + gentle showcase drift).
- [ ] `[Both]` **Milestone 1 Review:** Scene alone looks like a finished cozy winter postcard at 60 FPS.

---

## Phase 2: Character (VRoid) & Animations
- [ ] `[Human]` Create/export 1 cozy winter **VRoid** character (`.vrm` — oversized sweater/hoodie, knitted socks, glasses) and import via UniVRM into `Assets/_Project/Art/Character/`.
- [ ] `[Human]` Download 3 seated animations from **Mixamo** (Humanoid rig, no skin):
  1. Reading / Studying seated idle
  2. Sipping hot cocoa / Relaxing seated idle
  3. Looking out the window / Resting idle
- [ ] `[Human]` Place character on the window bench/nook and align seated pose with cushions & props.
- [ ] `[AI]` Write `CharacterActivityController.cs` (Animator crossfade between the 3 activities, procedural auto-blink using VRM blendshapes, subtle celebration smile/nod trigger on task completion, plus **Daily/Weekly Presence Schedule**: Mon–Fri 5:00 PM–8:00 AM, Sat–Sun all day, with a Demo Override toggle).
- [ ] `[AI]` Add mini **Wardrobe Swapper** logic (2–3 instant sweater material/color swaps + glasses toggle).
- [ ] `[Human]` Tune VRoid material rim light & shadow tint so character blends seamlessly with the URP room lighting.

---

## Phase 3: Shaders, VFX & Winter Atmosphere
- [ ] `[AI]` Build **Frosted Window Glass + Condensation/Snow Shader** (URP Shader Graph / HLSL) for the window panes.
- [ ] `[AI]` Build **Gentle Curtain Wind Shader** (URP vertex displacement) for subtle cloth movement.
- [ ] `[AI]` Provide setup & scripts for 4 lightweight VFX Particle Systems:
  1. Exterior 3D falling snow (rate driven by `LightingMoodController`)
  2. Rising hot cocoa steam
  3. Subtle indoor warm dust/sparkle motes
  4. Pop-in sparkle burst (for decor swaps & spirit spawns)
- [ ] `[Human]` Assign shaders/materials to window panes & curtains, position particle emitters, and tweak bloom intensity on fairy lights.

---

## Phase 4: Audio & Cozy Soundscape
- [ ] `[Human]` Source royalty-free audio files and drop into `Assets/_Project/Audio/`:
  - 3–5 Winter Lo-Fi music tracks
  - 5 seamless ambient loops (*Fireplace*, *Winter Wind*, *Snow/Sleet on Glass*, *Page Turn / Keyboard*, *Wind Chimes*)
  - 3–4 soft UI foley clips (*wood click*, *task chime*, *pomodoro bell*, *lamp switch*)
- [ ] `[Human]` Compress Lo-Fi tracks as Vorbis (96–128 kbps) for fast WebGL loading and configure audio clip import settings.
- [ ] `[AI]` Write `AudioSoundscapeManager.cs` (Lo-Fi playlist with crossfade + 5-stem volume slider control + WebGL-safe volume crossfade for window open/close + first-click browser autoplay unlock + foley triggers).

---

## Phase 5: Core Gameplay Systems & Spirit City–Style HUD
- [ ] `[AI]` Write `RoomDecorManager.cs` (slot-based prop switching with DOTween bouncy pop-in + sparkle VFX + active decor tags).
- [ ] `[AI]` Write `DiegeticInteractable.cs` (3D raycast hover outline/highlight + click actions for Desk Lamp, Window, and Companions).
- [ ] `[AI]` Write `FocusSessionManager.cs`:
  - Pomodoro timer state machine + **Demo Fast-Forward (5s)** dev/pitch hotkey
  - To-Do List CRUD + XP/Level progression
- [ ] `[Human]` Source or create 2–3 simple cute **Winter Spirit** 3D models (e.g., Snow Bunny/Frost Fox, Ember Spirit, Starlight Spirit) with basic idle bob/blink.
- [ ] `[AI]` Write `SpiritDiscoveryManager.cs` (evaluates Lighting + Audio + Decor tags against `SpiritRecipeSO`, spawns spirit with VFX, updates Spiritdex).
- [ ] `[AI]` Write `SaveSystem.cs` (JSON serialization via `PlayerPrefs` so saves work seamlessly in WebGL `IndexedDB` and Desktop).
- [ ] `[AI]` Write `UIManager.cs` & modular UI panel scripts (with DOTween slide/fade animations, **"Click to Enter Room"** WebGL audio unlock overlay, and 1-click **Zen Mode** hide-all).
- [ ] `[Human]` Assemble the Canvas UI layout matching the *Spirit City* blueprint (Top-Left XP, Left 5-icon rail + Lighting sky pill, Top-Right Eye/Settings, Bottom-Center Music bar + Mixer, Bottom-Right Productivity buttons + Active Session pill) and assign crisp icons/fonts.

---

## Phase 6: Client Showcase Polish & Build
- [ ] `[Both]` Full 3-minute live demo dry-run (verify every button, lighting transition, spirit unlock, audio slider, and Zen Mode).
- [ ] `[AI]` Run performance & polish checklist (draw calls, texture sizes on NVIDIA meshes, shadow cascades, AudioSource pooling, 60 FPS frame cap, zero console errors).
- [ ] `[Human]` Bake final URP lightmaps, verify post-processing & WebGL build size (< 50 MB Brotli) on Chrome & Safari.
- [ ] `[Human]` Deploy **WebGL build** (e.g., itch.io / Netlify / Cloudflare Pages) for instant client browser link + record a 60-second highlight trailer as backup.
