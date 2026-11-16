# Niiiko Village — Master Game Design Document (GDD)

> **Document Type:** Master Game Design Document (GDD) & World Bible  
> **Project Title:** Niiiko Village (*Working Subtitle: A Cozy Demihuman Valley Sim*)  
> **Parent Universe:** Sector-04 Sanctuary Lore  
> **Prequel / Companion To:** [Niiikotopia Human GDD.md](file:///I:/StudioProjects/ETWorldDesigner/GameDesigner/PC%20Game/Niiikotopia%20Human/Niiikotopia%20Human%20GDD.md)  
> **Related Documents:**  
> - [Niiikotopia Human World & Lore.md](file:///I:/StudioProjects/ETWorldDesigner/GameDesigner/PC%20Game/Niiikotopia%20Human/Niiikotopia%20Human%20World%20%26%20Lore.md)  
> - [Niiikotopia Human Characters.md](file:///I:/StudioProjects/ETWorldDesigner/GameDesigner/PC%20Game/Niiikotopia%20Human/Niiikotopia%20Human%20Characters.md)  
> - [Niiikotopia Human Plot.md](file:///I:/StudioProjects/ETWorldDesigner/GameDesigner/PC%20Game/Niiikotopia%20Human/Niiikotopia%20Human%20Plot.md)  
> - [World of Niiiko.md](file:///I:/StudioProjects/ETWorldDesigner/WorldDesigner/World%20of%20Niiiko/World%20of%20Niiiko.md)  
> **Author & Studio:** ET Studio / 2026  

---

## 1. Executive Summary & Product Vision

```mermaid
graph LR
    Crash["Crashed Human Explorer / Ethan"] --> Welcome["Welcomed into Niiiko Village"]
    Welcome --> DailyLife["Cozy Daily Activities & Valley Restoration"]
    DailyLife --> Bonds["Deep Emotional Affinity with Niiikos"]
    Bonds --> Prelude["Emotional Foundation for 'Niiikotopia Human'"]
```

### 1.1 The Core Purpose
**Niiiko Village** is a cozy, third-person life-simulation and light adventure game designed to immerse players into the warm, innocent, and idiosyncratic daily life of the Niiiko species before the grim automated corporate siege depicted in *Niiikotopia Human*. 

While *Niiikotopia Human* delivers a high-stakes, dramatic, bone-breaking struggle for survival, **Niiiko Village** serves as the emotional bedrock. By living among the Niiikos—fixing their tiny thatched huts, sharing root stews, tinkering scrap inventions, and earning their purrs—the player forms an indelible personal connection to every inhabitant. When players later encounter *Niiikotopia Human*, they are not defending abstract NPC assets; they are defending their own family.

### 1.2 The One-Line Hook
*A crashed human giant must learn to live gently in a miniature, sunlit valley populated by whimsical cat-eared demihumans who believe his arrival is a blessing from the stars.*

### 1.3 Key Product Specifications
- **Genre:** Cozy Village Life Sim / Whimsical Adventure / Crafting & Community Builder
- **Target Audience:** Fans of *Animal Crossing*, *Slime Rancher*, *A Short Hike*, *Rune Factory*, and *My Time at Sandrock*.
- **Platform:** PC (Steam), Mobile (Android / iOS), Nintendo Switch / Console friendly.
- **Engine:** Unity 6 / Unreal Engine 5 (stylized cell-shaded pipeline).
- **Camera Perspective:** 3rd-Person Follow Camera with seamless smart-diorama zoom (fixed vertical pitch, free rotation).

---

## 2. World Building: The Contained 3D Diorama Valley

To maximize development scope, maintain tight visual polish, and prevent overwhelming open-world sprawl, **Niiiko Village is strictly designed as a limited, handcrafted 3D diorama valley.** 

```
┌────────────────────────────────────────────────────────────────────────┐
│                        ANCIENT CLIFFS & WATERFALLS                     │
│                                                                        │
│   [Lily's Scavenger Ridge]             [The Ancient Dome Gate]         │
│          ▲                                        ▲                    │
│          │                                        │                    │
│   [Mimi's Terraced Gardens] ─── [Village Plaza] ──┴─ [Tania's Workshop]│
│          ▲                            │                     ▲          │
│          │                            ▼                     │          │
│   [Luminescent Mushroom Grotto]   [Communal Hearth]  [Watermill Docks] │
│                                       │                                │
│                     [Player's Crash Site & Pod Home]                   │
│                                       ▼                                │
│                        SOUTHERN PEBBLE CREEK & SHORE                   │
└────────────────────────────────────────────────────────────────────────┘
```

### 2.1 The Setting: "The Sunken Basin of Sector-04"
The village rests inside a dormant caldera protected by sheer moss-covered basalt cliffs, natural waterfalls, and the overgrown titan skeletons of abandoned 26th-century terraforming machinery. 

- **Natural Boundaries:** 
  - **North:** The impassable *Basalt Palisades* and roaring twin waterfalls.
  - **East:** The *Rusted Piston Canyon* blocked by heavy collapsed terraforming beams.
  - **West:** The *Mist-Veiled Brambles* that shelter wild luminescent mushrooms.
  - **South:** *Pebble Creek Shore*, a serene crystal lake fed by mountain runoffs.
- **Scale Contrast (The "Gentle Giant" Principle):**
  - The player stands at 1.88m, while adult Niiikos stand at only 1.18m–1.22m, and toddlers at 0.95m.
  - Doorways, chairs, and benches in the village are charmingly undersized. The player ducks through cottage frames and sits on the floor beside miniature low tables, emphasizing their protective, giant guardian role.

### 2.2 The 7 Contained Hub Zones

| Zone Name | Visual Theme | Functional Role | Key Characters Present |
| :--- | :--- | :--- | :--- |
| **1. The Crash Clearing** | Charred earth, smoking escape pod, makeshift garden, salvaged tarp awning. | **Player's Home Base.** Customization hub, bed (save/advance time), workbench, item chest. | Ethan / Player |
| **2. The Sunken Plaza** | Cobblestone circle, ancient Great Mother Tree, bulletin board, bell tower. | **Social Hub.** Daily morning announcements, festival gatherings, town gossip. | Evelyn (Eve), Pippin & Coco |
| **3. Tania's Spark Yard** | Riverbank watermill, piles of copper coils, scrap cogs, sparks, smoking furnaces. | **Crafting & Upgrades.** Tools, farm sprinklers, kinetic toys, village mechanics. | Tania |
| **4. Mimi's Herb Terraces** | Tiered raised soil beds, bioluminescent spores, glass apothecary jars, sun-drying racks. | **Botany & Medicine.** Seed shop, herbal teas, soil fertilizing, soothing salves. | Mimi |
| **5. Lily’s Scavenger Ridge** | High cliff ledge, hanging rope ladders, hollowed hollow tree, crow's nest perch. | **Exploration & Exchange.** Rare trinkets, bartering shiny junk, valley overlook. | Lily |
| **6. Pebble Creek Docks** | Wooden boardwalk, floating lily pads, sunbathing flat stones, clear running water. | **Fishing & Relaxation.** Fish catching, pebble skipping, water wheel maintenance. | River Niiikos, Buster |
| **7. The Ancient Dome Gate** | Massive rusted vault door with faded *Bio-Corp* decals, half-buried under ivy. | **Mystery & Endgame.** Locked gate requiring ancient keys; yields lore logs and secrets. | Village Elders |

### 2.3 Environmental Cycles & Weather
- **Day / Night Cycle (24 real-world minutes = 1 game day):**
  - *Morning (06:00 - 11:00):* Roosters chirp (or rather, Niiikos stretching on roofs); villagers head out to work.
  - *Sun-Nap Siesta (12:00 - 14:00):* The village falls into a collective, comical afternoon nap on sunny stone benches.
  - *Active Afternoon (14:00 - 18:00):* Secondary chores, crafting, social visits, marketplace trade.
  - *Hearth Evening (18:00 - 21:00):* Warm lanterns ignite; villagers gather around the central pot for soup and songs.
  - *Quiet Night (21:00 - 06:00):* Bioluminescent flora illuminates the valley; fireflies; night foraging.
- **Weather Variations:**
  - *Sunlit Purr:* Clear skies; +15% crop growth, Niiikos move faster and hum.
  - *Warm Rain:* Puddles spawn everywhere; Niiikos run with oversized leaf umbrellas; river fish become active.
  - *Spore Fog:* Misty luminescent haze; rare cave fungi bloom across the grass.

---

## 3. Narrative & Plot: Integration into the Niiiko Universe

```mermaid
sequenceDiagram
    autonumber
    actor Player as Human / Ethan
    actor Eve as Evelyn / Eve (Caretaker)
    actor Tania as Tania (Inventor)
    actor Lily as Lily (Collector)

    Player->>Eve: Crash lands in smoke and panic
    Eve->>Player: Offers charcoal sketch & bowl of warm broth
    Player->>Tania: Helps hoist heavy metal turbine gears
    Tania->>Player: "You have giant hands! Can you fix this?"
    Player->>Lily: Leaves shiny scrap metal near her tree
    Lily->>Player: Reluctantly stops hissing; shares wild berries
    Player->>Eve: Discovers sacred nature of the Plastic Barcode Tags
    Eve->>Player: "The Tall Ones gave us our soul-names. You are our friend."
    Player->>Player: Makes the silent vow: "I will make this home safe."
```

### 3.1 Prologue: The Falling Star
The player crash-lands in the valley aboard a burning escape shuttle. Expecting hostile alien predators, the player draws their broken survival tool—only to be surrounded by curious, chirping cat-eared girls holding wooden ladles and offering warm sweet-root soup. 

### 3.2 Act 1: The Giant in the Garden
- The player recovers in **Evelyn's (Eve's) Communal Hut**. Because the Niiikos speak a dialect of soft purrs and fragmented colonial terminology, Eve communicates using hand-drawn charcoal slates.
- The player rebuilds their wrecked pod into a livable cottage.
- **Tutorial Loop:** Clear crash debris, fetch fresh stream water, weed the plaza flower beds, and learn how to pat a grateful Niiiko on the head.

### 3.3 Act 2: Earning the Village Paws
- The village has several stalled projects that the tiny 1.2m Niiikos cannot physically manage:
  - Lifting the watermill axle for Tania.
  - Clearing boulder blockages in Mimi's irrigation canal.
  - Rescuing toddler twins (Pippin & Coco) who climbed a sheer cliff.
- The player transitions from a strange alien monster to the beloved "Big Brother / Valley Guardian."
- Lily remains hostile and suspicious, stalking the player from tree branches, demanding proof that the human isn't here to eat their fish.

### 3.4 Act 3: The Secret of the Soul-Tags
- During the annual **Tag Polishing Festival**, the player notices the non-biodegradable corporate polymer tags clipped to every villager's collar (`SPECIMEN-CAT-0012-EVE`, `ASSET-0418-TANIA`, `WILD-0801-LILY`).
- The player investigates the *Ancient Dome Gate* and uncovers old discarded data-pads revealing the dark corporate truth: Sector-04 was an abandoned Bio-Corp genetic breeding sanctuary, and the tags are livestock inventory numbers.
- Yet, to the innocent Niiikos, these tags are sacred blessings of identity bestowed by mythical "Ancient Creators."
- The emotional pivot: The player decides never to shatter their innocence, choosing instead to honor and protect their chosen names.

### 3.5 Act 4: The Peaceful Vow (Ending & Bridge to *Niiikotopia Human*)
- The player finishes restoring the village to its golden age: the watermill spins, crops overflow, the town square lantern glows every night, and even Lily secretly leaves freshly caught trout on the player's porch.
- On a quiet evening atop the highest cliff, looking out over the sleeping valley under two moons, the player looks at their hands and vows: *"Whatever happens from the sky... I will never let anything destroy this place."*
- **Endless Mode Unlocks:** Full creative sandbox mode, high-tier crafting, complete festival cycles, secret friendship events, and decorative town building.

---

## 4. Cast & Character Dramatis Personae

The village is brought to life through distinct, lovable characters with schedules, gift preferences, dialogue trees, and unique affinity perks:

```mermaid
classDiagram
    class NiiikoResident {
        +String name
        +String barcodeTag
        +Int affinityLevel
        +String dailyLocation
        +receiveGift()
        +triggerHeartEvent()
    }
    class Evelyn {
        +Role Village Caretaker
        +Special Charcoal Sketches
    }
    class Tania {
        +Role Inventor Mechanic
        +Special Machine Blueprinting
    }
    class Lily {
        +Role Scavenger Watchdog
        +Special Secret Stash Trade
    }
    class Mimi {
        +Role Herbalist Pharmacist
        +Special Greenhouse Seeds
    }
    class Buster {
        +Role Shield Apprentice
        +Special Heavy Carry Partner
    }
    class Twins {
        +Role Toddler Troublemakers
        +Special Hide and Seek
    }

    NiiikoResident <|-- Evelyn
    NiiikoResident <|-- Tania
    NiiikoResident <|-- Lily
    NiiikoResident <|-- Mimi
    NiiikoResident <|-- Buster
    NiiikoResident <|-- Twins
```

### 4.1 The Village Roster

#### 1. Evelyn / "Eve" (The Village Caretaker)
- **Full Name:** Evelyn | **Common / Short Name:** Eve
- **Tag:** `SPECIMEN-0012-EVE` | **Age:** ~20 | **Height:** 1.20m | **Fur:** Cream-White
- **Visuals:** Oversized human lab coat trailing on the ground, gentle golden eyes, floppy rounded ears.
- **Personality:** Patient, nurturing, contemplative, easily delighted by warm meals.
- **Daily Routine:** Sweeps the central plaza, cooks communal soup at noon, sits by the Great Tree drawing storyboards.
- **Favorite Gifts:** Sun-dried sweet tubers, wild honey chamomile tea, smooth river pebbles.
- **Affinity Perk:** *Mother's Soup* — Daily free stamina meal that buffs player carrying speed by 20%.

#### 2. Tania (The Scatterbrained Inventor)
- **Tag:** `ASSET-0418-TANIA` | **Age:** ~18 | **Height:** 1.18m | **Fur:** Calico (Orange/Black/White)
- **Visuals:** Rusted radio antenna taped to her left ear, grease smudge across her bridge, tool belt full of mismatched bolts.
- **Personality:** Hyperactive, brilliant, easily distracted, screams when finding a shiny spring.
- **Daily Routine:** Banging metal in the workshop, diving into the scrap pile, testing malfunctioning contraptions.
- **Favorite Gifts:** Copper wire, rusted ball-bearings, glowing quartz crystals, crispy fish crackers.
- **Affinity Perk:** *Tinker Spark* — Decreases crafting material requirements by 25% and unlocks automated water sprinklers.

#### 3. Lily (The Watchdog & Scavenger)
- **Tag:** `WILD-0801-LILY` | **Age:** ~19 | **Height:** 1.21m | **Fur:** Charcoal Black
- **Visuals:** Notched right ear, bandaged paws, oversized knife sheath made of bark, fierce yellow feline gaze.
- **Personality:** Tsundere, fiercely territorial, watchful, secretly craves headpats while snarling if approached directly.
- **Daily Routine:** Perches atop Scavenger’s Ridge tree, stalks the human from behind bushes, hunts river fish at dusk.
- **Favorite Gifts:** Fresh silver trout, bird feathers, sharp obsidian flints, jerky meat.
- **Affinity Perk:** *Wild Instinct* — Reveals hidden forage spots on the valley mini-map and increases rare mushroom drop rates.

#### 4. Mimi (The Gentle Herbalist)
- **Tag:** `BIO-0210-MIMI` | **Age:** ~21 | **Height:** 1.19m | **Fur:** Silver-Gray
- **Visuals:** Tiny wire-rimmed spectacles salvaged from a colonial locker, green hemp apron, flower woven behind her ear.
- **Personality:** Soft-spoken, polite, deeply knowledgeable about Sector-04 flora, easily flustered by compliments.
- **Daily Routine:** Tends the terraced garden beds, dries mint leaves in her greenhouse, makes medicinal salves.
- **Favorite Gifts:** Bioluminescent spores, wild lavender, mountain spring water, ceramic bowls.
- **Affinity Perk:** *Green Whispers* — Boosts crop harvest yields by 30% and unlocks medicinal stamina salves.

#### 5. Buster / Goro (The Iron Cub)
- **Tag:** `GUARD-0740-BUSTER` | **Age:** ~15 | **Height:** 1.25m | **Fur:** Brown Tabby
- **Visuals:** Heavy padded leather vest, thick paws, carries a rusted metal shuttle hatch cover as an oversized shield.
- **Personality:** Boisterous, determined, idolizes the human giant, mimics the player's heavy footsteps.
- **Daily Routine:** Lifting river rocks for strength training, saluting the player, guarding the bridge.
- **Favorite Gifts:** Smoked fish sticks, sturdy scrap steel plates, crunchy beetles.
- **Affinity Perk:** *Shield Buddy* — Helps the player carry large 2-person items (boulders, timber trunks) in single-player.

#### 6. Pippin & Coco (The Orphan Toddler Twins)
- **Tags:** `#0912` & `#0913` | **Age:** ~4 | **Height:** 0.95m | **Fur:** Striped Golden Calico
- **Visuals:** Faded nursery smocks, floppy ears that bounce when they run, always holding paws.
- **Personality:** Chaotic, cuddly, curious, sneaky thieves of player boots and shiny screws.
- **Daily Routine:** Running circles in the plaza, hiding inside hollow logs, sneaking into the player's pod to take naps.
- **Favorite Gifts:** Berry candies, soft dandelion fluff, wooden carved toy fish.
- **Affinity Perk:** *Paws of Joy* — Randomly leave cute gifts (wild flowers, shiny marbles) on your doorstep every morning.

#### 7. Elder Barnaby (The Sleepy Historian)
- **Tag:** `ALPHA-0001-BARN` | **Age:** ~60 (Oldest living Niiiko) | **Height:** 1.15m | **Fur:** Wispy White
- **Visuals:** Walking stick carved from a tractor tie-rod, knitted patchwork blanket draped like a shawl.
- **Personality:** Sleeps 18 hours a day, wakes up to deliver enigmatic, heartwarming folklore about the "Tall Ones."
- **Daily Routine:** Basks in the sun on the plaza fountain rim; naps under the Great Tree.

---

## 5. Core Gameplay & Daily Activities Loop

The gameplay loop balances relaxing life-simulation chores with tactile, physical interactions driven by the human's sheer size and strength.

```mermaid
flowchart TD
    Dawn["06:00 - Morning Routine\n(Check Crops, Water Plants, Pod Upgrade)"] --> Morning["09:00 - Village Requests & Giant Chores\n(Lifting Timber, Repairing Huts, Unclogging Canals)"]
    Morning --> Noon["12:00 - Sun-Basking Siesta & Communal Stew\n(Socialize with Eve, Mimi, Buster)"]
    Noon --> Afternoon["14:00 - Gathering, Fishing & Tinkering\n(River Fishing, Scrap Salvage with Tania, Grotto Foraging)"]
    Afternoon --> Evening["18:00 - Night Hearth, Headpat Mini-Game & Gifting\n(Patting Ears, Sharing Snacks, Bedtime)"]
    Evening --> Sleep["22:00 - Sleep in Pod / Night Spore Harvest"]
    Sleep --> Dawn
```

### 5.1 The "Gentle Giant" Chores (Unique USP)
Unlike standard farming games where tools are identical, *Niiiko Village* leverages the player's massive physical scale:
- **Heavy Lift & Place:** The player can hoist whole fallen logs, heavy engine parts, and giant boulders above their head and place them down to create bridges, wall repairs, or garden terraces.
- **Roof & Thatched Repairs:** Niiiko roofs are too flimsy for heavy humans to climb on, so the player stands on the ground and uses their reach to replace roof tiles and patch water leaks.
- **Tree Shaking:** Giving an oversized Sector-04 fruit tree a firm shove causes sweet tubers and plump berries to rain down for cheerily cheering Niiiko kids.
- **Tuck-In Service:** Picking up sleepy toddler Niiikos who fell asleep in the dirt and carrying them gently to their beds in Eve's nursery.

### 5.2 Farming & Bioluminescent Botany
- **Soil Tilling & Seed Sowing:** Cultivate exotic alien-pastoral flora in terraced plots around the pod.
- **Crop Types:**
  - *Sun-Turnips:* Sweet, crunchy root staple eaten raw or boiled.
  - *Whisper Mint:* Soothing herb favored by Mimi for calming herbal teas.
  - *Catnip Lilies:* Aromatic blossoms that make nearby Niiikos sit happily and purr in circles.
  - *Luminescent Spore Mushrooms:* Glows in the dark; used in Tania’s glowing lantern crafting.
- **Watering Mechanics:** From handheld watering jugs to crafting Tania's hydro-powered bamboo pipe irrigation system.

### 5.3 River Fishing & Pebble Skipping
- **Whimsical Line Fishing:** Cast into Pebble Creek and the Mountain Pool using simple lures.
- **Fish Varieties:** *Silver-Stripe Trout*, *Moonbeam Eel*, *Fat-Belly Salmon*, and the legendary *Golden Whisker Catfish*.
- **The Stone Skip Mini-Game:** Aim and throw flat river stones across the water surface. Niiikos gather on the bank to cheer and applaud your high score.

### 5.4 Scrap Salvage & Tania's Workshop
- Explore the safe perimeter of the *Rusted Piston Canyon* to find scrap metal, electronic relays, copper wiring, and glass tubing.
- Bring components to Tania to assemble:
  - **Tool Upgrades:** Reinforced Hoe, Heavy Hydraulic Axe, Spring-loaded Fishing Rod.
  - **Village Infrastructure:** Street lamps, automated grain grinders, warm bathhouse furnace.
  - **Cozy Pod Furniture:** Wooden armchairs, scrap-metal tea stoves, cozy feline rugs.

### 5.5 The Tactile "Headpat & Grooming" Mechanic
One of the core emotional hooks is the **Tactile Ear-Scratch & Headpat System**:
- When interacting with a friendly Niiiko, the player can initiate the grooming mini-game.
- **Control:** Using analog stick or mouse gestures, gently rub behind their ears, scratch under their chin, or brush their coat.
- **Purr Gauge:** A circular "Purr Rhythm Indicator" fills up. Matching the smooth rhythm causes their tail to swish contentedly, ear-tips to flutter, and hearts to pop up.
- **Reward:** Boosts friendship affinity, unlocks unique voice chirps, and grants "Purr Essence" (used to buff crafting quality).

```
        ▲  ▲          [PURR-O-METER]
       ( ◕ ω ◕ )       [████████░░] 80%
      (  "   "  )     "Mewww... purrrr..."
     ( \      / )
```

---

## 6. Village Events & Calendar Festivals

The village follows a 4-season cycle (Spring Blossom, Golden Basking, Rust Leaf, Frost Crystal), with 2 major festivals per season:

| Season | Festival Name | Date | Festival Mechanics & Experience |
| :--- | :--- | :--- | :--- |
| **Spring** | **The Spore Lantern Night** | Spring 7 | The village extinguishes all fire lanterns. Villagers release floating bioluminescent mushroom lanterns into the night sky, creating a glowing canopy above the valley. Players participate in a lantern-making contest. |
| **Spring** | **The Mud-Puddle Grand Prix** | Spring 21 | A playful obstacle race through the rainy spring puddles. Niiikos wear frog raincoats; the player carries Buster on their back through the muddy course. |
| **Summer** | **The Great Sun-Basking Holiday** | Summer 10 | The absolute height of summer. All chores are banned for the day. The entire village lays out woven straw mats in the plaza to sleep, drink iced berry juice, and listen to Elder Barnaby tell ancient legends. |
| **Summer** | **Tania's Wild Invention Derby** | Summer 24 | Tania reveals her latest whimsical contraption (e.g., a pedal-powered wooden helicopter or a spring-loaded potato launcher). Players test the prototypes in hilarious, harmless target mini-games. |
| **Autumn** | **The Sacred Tag Polishing Day** | Autumn 14 | **The emotional centerpiece.** The villagers gather at the sacred spring with polishing cloths and aromatic lavender oil. Each Niiiko carefully polishes their neck barcode tag. Eve gifts the player a handmade carved wooden name tag to welcome them as true family. |
| **Autumn** | **The Great River Run** | Autumn 28 | Salmon swim up Pebble Creek in massive schools. The village holds a friendly fish-catching competition with bare paws and wicker baskets. |
| **Winter** | **The Valley Starfall Night** | Winter 12 | The planetary rings align, creating a breathtaking meteor shower. The village huddles around a massive bonfire in the center of the plaza, singing choral harmonies and sharing spiced hot cider. |
| **Winter** | **The Giant Snow-Niiiko Day** | Winter 26 | Players use their giant strength to roll enormous snow boulders, crafting giant snow cat-sculptures alongside the kids. |

---

## 7. Visual, UI & Audio Design Direction

### 7.1 Visual Art Style (Cozy Stylized 3D)
- **Art Direction:** A painterly, warm, cel-shaded aesthetic combining the pastoral whimsy of Studio Ghibli (*My Neighbor Totoro*) with the soft tactile miniature feel of *Animal Crossing: New Horizons* and *The Legend of Zelda: Link's Awakening (Switch)*.
- **Color Palette:** Warm honey ambers, lush moss greens, gentle sky blues, soft terracotta oranges, and glowing twilight indigos.
- **Character Shaders:** Soft rim-lighting on Niiiko fur, subtle cel-shading, expressive anime facial textures with exaggerated ear twitches and tail wiggles.
- **Scale Rendering:** Subtle tilt-shift depth of field around screen borders to give the player the feeling of looking into a living, breathing miniature terrarium/diorama.

### 7.2 User Interface (Ergonomic, Diegetic & Whimsical)
- **Charcoal Sketch Dialogue Boxes:** Dialogue with Eve and younger Niiikos features hand-drawn charcoal notebook sketches and animated pictograms rather than walls of alien text.
- **Pawed Status HUD:** Top-left stamina bar styled like a curved cat tail that droops as energy depletes.
- **Inventory Backpack:** A worn leather sack salvaged from the shuttle, with grid slots for items, tools, and gifts.

### 7.3 Audio & Soundtrack
- **Music Style:** Warm acoustic guitar, fingerpicked banjos, gentle wooden marimbas, kalimba plucks, and ambient cello swells.
- **Dynamic Music Layering:**
  - In the quiet garden: Soft solo acoustic guitar and chirping mountain crickets.
  - Entering the Plaza: Joyful woodwinds and light percussion join the melody.
  - During the Evening Fire: Heartfelt accordion and ensemble strings.
- **Sound Effects:** Whimsical squeaks, soft paw patters on grass, deep guttural purring through dual-sense haptics, roaring water, and gentle breeze through fern fronds.

---

## 8. Technical Architecture & Performance Budget

```mermaid
graph TD
    Engine["Unity 6 / Unreal Engine 5"] --> SingleScene["Single Streaming Scene (No Loading Screens)"]
    SingleScene --> HubMap["The Sunken Basin (500m x 500m Max Grid)"]
    HubMap --> LOD["Hierarchical LODs & Baked Indirect Lighting"]
    HubMap --> AI["Lightweight NavMesh Niiiko Schedules"]
    HubMap --> SaveSys["JSON Persistent Village Save System"]
```

### 8.1 The Limited 3D World Constraints
Because the user explicitly requested a **limited 3D world**, the technical footprint is kept strictly disciplined:
- **Map Dimensions:** A bounded **500m × 500m** play area enclosed by cliff meshes.
- **Zero In-Game Loading Screens:** Once loaded from the main menu, the entire valley (interior huts, grotto, plaza, workshop) exists in one seamless memory footprint.
- **Target Performance:**
  - **PC:** Solid 120 FPS at 1440p / 4K.
  - **Mobile (Snapdragon 8 Gen 2 / A16 Bionic):** Locked 60 FPS at 1080p.
  - **Draw Calls:** Maintained under 1,500 draw calls via texture atlasing and static batching of natural foliage.

### 8.2 Production Milestones (Roadmap)

```mermaid
gantt
    title Niiiko Village Production Roadmap
    dateFormat  YYYY-MM
    section Phase 1: Core Hub & Movement
    Terrain Mesh & Diorama Cliffs      :2027-01, 2027-02
    Third-Person Controller & Scale Fix:2027-02, 2027-03
    section Phase 2: Simulation Loop
    Farming & Heavy Lift Mechanics    :2027-03, 2027-05
    Niiiko AI Schedules & Headpat Mode :2027-04, 2027-06
    section Phase 3: Characters & Quests
    Eve, Tania, Lily Story Quests     :2027-06, 2027-08
    Festivals & Mini-Games            :2027-08, 2027-10
    section Phase 4: Polish & Bridge
    Audio, Ghibli Post-Processing     :2027-10, 2027-11
    Integration Test with Niiikotopia :2027-11, 2027-12
```

1. **Milestone 1 — The Diorama Playground (Months 1–3):**
   - Implement the 500m × 500m Caldera valley greybox.
   - 3rd-person human controller, scale disparity tuning (1.88m vs 1.20m), camera diorama zoom.
2. **Milestone 2 — Domestic Life & Paws (Months 4–6):**
   - Farming grid, heavy object hauling, watermill river physics.
   - Ear-scratch / headpat mini-game and initial NPC state machines.
3. **Milestone 3 — The Living Village (Months 7–9):**
   - Full narrative dialogue, quest boards, gift giving, and affinity heart events.
   - The Sacred Tag Polishing Festival and seasonal calendar implementation.
4. **Milestone 4 — Final Polish & Universe Release (Months 10–12):**
   - Audio integration, optimization for mobile/Switch, localized story slates, marketing demo leading directly into *Niiikotopia Human*.

---

## 9. Conclusion: The Heart Before The Storm

**Niiiko Village** is not merely a charming farming sim; it is the emotional soul of the entire *Niiikotopia* franchise. By giving the player hours of laughter, peaceful afternoon naps, warm stews, and touching bonds with Evelyn (Eve), Tania, Lily, and the twins, the game builds an emotional fortress. 

When the skies eventually turn dark in *Niiikotopia Human*, the player will not ask *why* they must fight with shattered bones to protect this village. They will already know. Because this village was their home.
