# Late Chilling Night — Game Design & Technical Showcase Document (GDD)

> **Purpose:** Client-facing 3D technical & visual showcase proving studio capability to deliver a polished, *Spirit City: Lofi Sessions*–caliber cozy study companion game.  
> **Engine & Render Pipeline:** Unity 3D (Universal Render Pipeline — URP, Forward Rendering)  
> **Target Platforms (Demo):** **Web (WebGL 2.0 — Primary Showcase Link)** + Windows / macOS Desktop (60 FPS target)  
> **Seasonal Theme:** Cozy Pre-Christmas / Winter Night (*Warm Amber Interior vs. Frosty Blue Snowy Exterior*)

---

## 1. High Concept & Client Pitch Goal

**Late Chilling Night** is a 3D cozy productivity & study companion set inside an intimate, fairy-lit winter window nook. While the player works or studies with a Pomodoro timer, to-do list, lo-fi winter beats, and customizable ambient soundscapes, their stylized 3D character studies alongside them—and specific combinations of **lighting, weather, audio, and room decor** attract hidden winter spirits.

### What This Demo Must Prove to the Client
1. **Visual Cohesion & Art Direction:** Seamless blending of **NVIDIA SimReady 3D room assets** with a **VRoid anime character** under unified Unity URP lighting, materials, and post-processing.
2. **Atmospheric Polish:** High-impact shader/VFX craft (frosted window glass, falling snow, fairy-light bloom, swaying curtains, hot cocoa steam).
3. **Tactile UX & Product Quality:** Clean, uncluttered *Spirit City*-inspired HUD with smooth micro-animations, diegetic 3D prop interactions, and 1-click Zen Mode.
4. **Scalable Engineering:** Data-driven `ScriptableObject` architecture (easy to expand to 100+ furniture items, outfits, tracks, and spirits) + clean JSON save/load + stable 60 FPS performance.

---

## 2. Visual Direction & Scene Composition

### 2.1 Camera & Framing (Tight Hero Window Nook)
Inspired by *Spirit City: Lofi Sessions*, the demo focuses 100% of its visual budget on **one richly detailed hero corner**:
- **Centerpiece:** Large wooden bay window with a built-in cushioned window bench & brick/wood base.
- **Framing Elements:** Tied-back heavy winter curtains, hanging potted plants / pine garland, draped **warm amber fairy string lights**.
- **Foreground / Side Props:** Small wooden side table (stacked books, steaming hot cocoa mug, glowing tabletop lamp, mini tabletop Christmas tree).
- **Accent Wall:** Soft muted green/warm wall with holiday calendar, polaroids, star stickers, and floating wood shelf.
- **Exterior Backdrop (2.5D Layered):** Lightweight parallax skyline outside the glass—winter sky gradient, distant softly lit holiday city/pine silhouettes, and 3D falling snow particles.

### 2.2 Art-Style Cohesion Strategy (NVIDIA Assets + VRoid)
NVIDIA's free SimReady assets are photorealistic PBR (USD), whereas VRoid avatars use anime MToon shading. To unify them into one cohesive world:
- **Asset Prep:** Convert selected USD assets via Blender → FBX/GLB, decimate heavy meshes for real-time 60 FPS, and pack/compress textures.
- **Material Unification (URP):**
  - Dial down harsh normal-map noise and metallic/specular glare on NVIDIA room furniture (push toward soft, matte, warm cozy surfaces).
  - Configure VRoid character (UniVRM) with balanced rim lighting and shadow tint so the character receives room lighting naturally while retaining clean silhouette readability.
- **Lighting & Post-Processing:**
  - **Baked Global Illumination (GI)** + real-time accent lights (desk lamp, fairy lights, subtle fireplace bounce).
  - **URP Volume:** ACES Tonemapping, soft Bloom (makes fairy lights & snow highlights glow), warm Color Grading, subtle Vignette.

---

## 3. Core Demo Features (3–5 Minute Client Walkthrough)

### 3.1 Dynamic Lighting & Weather System (4 Presets)
Accessible from the left-rail `Lighting` pill (with circular sky previews):
1. **Crisp Winter Morning** — Pale cool daylight, light snow flurries, subtle frost.
2. **Cozy Dusk** — Warm low winter sunset, fairy lights softly flickering on.
3. **Snowy Evening** — Deep blue hour, steady snowfall, warm indoor lamp glow.
4. **Late Chilling Night *(Default Hero Scene)*** — Midnight winter blue outside, heavy cozy snow + frosted glass edges, bright warm amber fairy lights and fireplace bounce light inside.

### 3.2 Alive Character & Activity Switcher
- **1 Winter-Styled VRoid Avatar** (oversized cozy sweater/hoodie, knitted socks, glasses/accessories).
- **3 Seated Activity States** (via `Activity` button, smooth Animator crossfade):
  1. *Reading / Studying* (lounging on window bench with book or laptop).
  2. *Sipping Hot Cocoa* (warm idle relaxation pose).
  3. *Window Gazing* (watching snowfall outside).
- **Micro-Life Details:** Automatic blinking, subtle breathing idle, spring-bone hair/clothing physics, subtle happy reaction when a to-do task is completed.
- **Mini Wardrobe Demo:** 2–3 instant color/accessory swaps (e.g., sweater color, glasses toggle) to prove the customization pipeline.
- **Daily & Weekly Presence Schedule (Real-Time Rhythm):**
  - **Weekdays (Mon–Fri):** She is away during daytime hours and returns home from **5:00 PM until ~8:00 AM the next morning** (fitting the *Late Chilling Night* after-hours vibe). When away, the room remains usable with ambient music/spirits (plus an optional little note or warm cushion left behind).
  - **Weekends (Sat–Sun):** She stays home **all day**.
  - **Client Demo Override:** Include a quick time/schedule toggle in the demo settings (or automatic evening showcase time) so clients can always see her in the room—and optionally preview the "Away" daytime state on demand.

### 3.3 Diegetic 3D Interactions & Mini Room Customization
- **Direct 3D Clicks:**
  - Click **Desk Lamp / Fairy Lights** → toggle warm light on/off with click foley.
  - Click **Window** → toggle window crack/muffle (shifts exterior wind/snow audio low-pass filter).
  - Click **Spirit / Companion** → plays cute bounce/heart reaction.
- **Decor Swapper (`Decor` button):** Swap 3–4 hero items (lamp style, mug/hot cocoa, mini holiday tree/garland, cushion color) with a bouncy DOTween pop-in + sparkle VFX.

### 3.4 Productivity Suite & Audio Mixer
- **Pomodoro Timer:** Configurable Focus/Break intervals + active session status pill (`Active Session: 1/2 - 25 min left`) + hidden **Demo Fast-Forward (5s)** button for live client pitches.
- **To-Do List:** Add, check off, and delete tasks; checking off a task awards Focus XP, plays a soft chime, and triggers a character smile/nod.
- **Focus Level & XP Bar:** Top-left progression bar that fills as tasks/sessions complete.
- **Music Player & Ambient Soundscape Mixer:**
  - 3–5 royalty-free **Winter Lo-Fi** tracks with smooth crossfading (`Prev / Play / Pause / Next / Loop`).
  - **5 Independent Ambient Stems** routed through Unity `AudioMixer`: *Crackling Fireplace*, *Winter Wind*, *Snow/Sleet on Glass*, *Page Turning / Keyboard*, *Soft Wind Chimes*.

### 3.5 Companion Discovery Loop (The *Spirit City* Hook)
2–3 winter spirits unlocked by matching **Lighting + Audio + Decor** conditions:
1. **Snow Bunny / Frost Fox** — Appears curled on the window cushion during *Late Chilling Night* + *Winter Wind/Snow* active.
2. **Ember Spirit** — Tiny warm glowing sprite floating near the mug/lamp during *Fireplace Audio* + *Hot Cocoa Mug* active.
3. **Starlight / Bell Spirit** — Perched on the mini holiday tree during *Cozy Dusk or Night* + *Mini Tree* active.
- Includes spawn sparkle VFX and a compact **Spiritdex** journal panel showing unlocked spirits and hints for locked ones.

### 3.6 Zen / Showcase Mode
- Top-right **Eye Icon** smoothly fades out all HUD panels so the client can admire the pure 3D scene uninterrupted, paired with gentle clamped mouse-parallax or slow cinematic camera drift.

---

## 4. HUD Layout Blueprint

Mirroring the clean, intuitive layout of *Spirit City: Lofi Sessions*:
- **Top-Left:** Level badge + Focus XP progress bar.
- **Left Vertical Rail (5 Circular Buttons):** `Decor` · `Wardrobe` · `Spiritdex` · `Lighting` (expands vertical 4-preset sky pill) · `Activity`.
- **Top-Right:** `Zen Mode (Eye)` · `Settings`.
- **Bottom-Center:** Compact **Music Player Bar** flanked by `Playlist` (left) and `Ambient Soundscape Mixer` (right).
- **Bottom-Right:** Compact productivity buttons (`To-Do List`, `Pomodoro Timer`, `Notes`) + live **Active Session Pill** directly underneath.

---

## 5. Unity URP Technical Architecture

### 5.1 Required Unity Packages
- **Universal Render Pipeline (URP)**
- **Cinemachine** (curated camera presets + damped transitions + mouse parallax)
- **UniVRM** (VRoid `.vrm` import, spring bones, blendshapes)
- **DOTween** (UI micro-interactions, prop pop-in animations, panel fades)
- **Animation Rigging** (optional IK hand placement on book/mug)
- **TextMeshPro** (crisp UI typography)

### 5.2 Core C# Systems (Data-Driven)
- `LightingMoodController.cs` + `LightingPresetSO.cs` — Smoothly interpolates directional/point lights, skybox blend, fog, emissive fairy lights, snow particle rate, and post-processing overrides.
- `AudioSoundscapeManager.cs` + `MusicTrackSO.cs` — Manages Lo-Fi playlist crossfading, 5-stem ambient mixer sliders, window low-pass filter, and UI foley.
- `CameraShowcaseController.cs` — Switches between 3–4 Cinemachine Virtual Cameras (*Hero Nook*, *Window Close-up*, *Character Close-up*, *Spirit View*) with clamped subtle mouse parallax.
- `CharacterActivityController.cs` — Drives Animator state transitions, procedural auto-blink, wardrobe color/accessory swaps, and real-time **Daily/Weekly Presence Schedule** (Mon–Fri 5:00 PM–8:00 AM, Sat–Sun all day, with Demo Override).
- `RoomDecorManager.cs` + `DecorItemSO.cs` — Swaps props per slot with DOTween pop-in + VFX and exposes active decor tags.
- `DiegeticInteractable.cs` — Raycast hover/click handler for lamp, window, and companions.
- `FocusSessionManager.cs` — Pomodoro state machine (`Idle`, `Focus`, `Break`), Demo Fast-Forward hook, To-Do list state, and XP/Level progression.
- `SpiritDiscoveryManager.cs` + `SpiritRecipeSO.cs` — Evaluates active Mood + Audio + Decor tags, triggers spirit spawn VFX, and updates Spiritdex.
- `UIManager.cs` — Controls side-rail panels, Zen Mode fade, and HUD bindings.
- `SaveSystem.cs` — JSON serialization saved via `PlayerPrefs` (maps automatically to browser `IndexedDB` on WebGL + works identically on Desktop).

### 5.3 WebGL 2.0 Constraints & Budgets (Critical for Instant Client Link)
- **URP Forward Only:** HDRP is unsupported on WebGL; avoid Compute Shaders and heavy SSAO/DOF.
- **Asset & Build Budget:** Decimate NVIDIA SimReady meshes (target **< 150k total scene tris**), cap textures at **512–1024px** with Crunch compression, and target a **< 50 MB Brotli-compressed WebGL build** for fast browser loading.
- **Browser Autoplay Gate:** Add a clean **"Enter Room" / Click to Start** title card so WebGL audio initializes cleanly on first user gesture.
- **WebGL-Safe Audio:** Compress Lo-Fi tracks as Vorbis (96–128 kbps). Avoid `AudioMixer` DSP low-pass filters (unreliable on WebGL); use smooth volume crossfades (or pre-muffled audio stems) for window open/close transitions.
- **VRoid on WebGL:** Pre-import `.vrm` into a Unity Prefab in the Editor rather than loading raw `.vrm` files at runtime.

### 5.4 Custom URP Shaders & VFX (WebGL 2.0 Safe)
1. **Frosted Window Glass + Snow/Rain Shader (Shader Graph):** Subtle frost vignette around pane edges + animated condensation/melting droplets.
2. **Curtain Gentle Wind Vertex Shader (Shader Graph):** Subtle slow cloth sway near the window.
3. **VFX / Particle Systems:** Falling exterior snow, rising hot cocoa steam, subtle indoor dust/sparkle motes, and prop/spirit pop-in burst.

---

## 6. Recommended Live Client Demo Script (3 Minutes)
1. **0:00–0:30 (The Hook):** Open directly in *Late Chilling Night* + Zen Mode. Let the snowfall, glowing fairy lights, steaming cocoa, and lo-fi beats speak first. Toggle subtle camera angles.
2. **0:30–1:15 (Atmosphere & Tech):** Reveal HUD → click through the 4 `Lighting` presets (*Morning → Dusk → Evening → Night*) to show real-time lighting/weather blending. Click the window & lamp directly in 3D.
3. **1:15–2:00 (Character & Customization):** Switch character `Activity` poses, toggle a `Wardrobe` color, and swap 2 `Decor` items (showing DOTween pop-in + VFX).
4. **2:00–2:45 (Core Loop & Spirits):** Open Ambient Mixer (turn up Fireplace), check off a To-Do task (character reacts + XP fills), hit Demo Fast-Forward on Pomodoro → trigger a **Winter Spirit** discovery in Spiritdex.
5. **2:45–3:00 (Wrap):** Click Zen Mode again to leave the client staring at a postcard-perfect 60 FPS winter scene.
