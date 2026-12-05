# Project Specification: The Museum of Us (3rd-Person Retro Corridor Edition)

## 1. Project Overview & Aesthetic Direction

* **Concept:** A mobile-first, interactive romantic museum web experience dedicated to the user's girlfriend. Inspired by classic **1993 *DOOM* pseudo-3D perspectives**, the camera follows a stylized 2D sprite girl from behind in **third-person 3D view while walking** around a bright, sunlit **curved round rotunda museum gallery**—so upcoming framed photos, wall-mounted story plaques, and velvet guard rails stay hidden around the bend and slowly appear from the side—then transitions cleanly into a **flat 2D straight-on wall view** whenever she stops in front of a picture (showing her back as she admires it), culminating in a dark spotlight chamber with spinning 3D binary-code roses.

* **Platform Priority (Mobile-First):** Designed specifically for smartphone screens (**9:16 portrait orientation** primary, responsive on desktop). Touch controls must be thumb-friendly, responsive, and free of accidental scrolling or zooming.

* **Frame Rate & Animation Style:** Deliberately stylized low-frame-rate animation (**8 to 15 FPS**) for character walking, sprite angle turning, and the final binary roses to capture a nostalgic 1993 retro-3D / stop-motion indie feel.

* **Tech Stack:** Single-file HTML5/CSS3/Vanilla JavaScript utilizing HTML5 `<canvas>` (for the pseudo-3D perspective round museum gallery, 2D wall view, character sprite, brass guard rails, falling sparkles, and 15 FPS 3D binary roses), HTML5 Audio / Web Audio API (for background music), and lightweight HUD controls. Zero external asset dependencies required to run out-of-the-box.

## 2. Camera, Bright Museum Hall, Plaques & Guard Rails

### 2.1 Camera Positioning, 3D-to-2D View Switching & Real-Life Scale

* **Hybrid 3D / 2D Perspective (DOOM-Inspired Corridor → Flat 2D Exhibit View):**
  * **While Walking (3D Round Rotunda Gallery):** Behind-the-back **third-person 3D perspective** walking along a **curved, circular round museum gallery**. Because the room curves around a circular arc, upcoming pictures remain hidden behind the inner curve and **slowly appear from the side** around the bend as she walks forward.
  * **When Stopped at a Picture (2D):** Smoothly transitions into a **flat 2D straight-on gallery wall elevation** facing the framed photo directly, with the protagonist standing in front of the guard rail **seen from behind (showing her back)** as she admires the artwork and reads the plaque.

* **Camera Height & Real-Life Girl-to-Picture Proportions:** Positioned at **chest-to-head height** of the protagonist. The girl appears prominently and realistically scaled (larger in the lower-center foreground), paired with tastefully sized, smaller eye-level framed pictures on the wall behind the guard rail to match true real-life museum proportions.

* **Bright Gallery Lighting & Corridor Environment (Pseudo-3D / 2.5D):**

  * **Bright Museum Atmosphere:** The main gallery hall is brightly and evenly lit like a real-world fine art museum—featuring warm ivory/gallery-white walls (`#faf7f2`), bright skylight/recessed ceiling panels casting luminous light pools along the hall, and polished light-oak or marble-accented museum flooring.

  * **Curved Rotunda Perspective Walls:** Smoothly segmented circular walls (`CURVE_R = 14.5`, 2-unit arc segments) bending around the round museum gallery with crisp architectural molding and wainscoting, using inline back-to-front painter's occlusion and backface culling so each framed picture emerges gradually from the side as she walks.

  * **Framed Portraits & Wall-Mounted Story Plaques (No Pop-Ups):**
    * Ornate gold-and-wood frames mounted at eye level along the **outer curved rotunda wall** by default (`side: "right"`, with optional `"left"` inner-wall support) so every upcoming picture stays hidden behind the curve and glides into view from the side as she walks.
    * **Universal Image Format & Aspect-Safe Framing:** Each picture accepts **any browser image format** (`.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.avif`, `.svg`, local relative path, web URL, or base64 `data:image/...` URI) with automatic aspect-ratio-safe `"cover"` center-cropping (or optional `"contain"` mat framing) so landscape, square, and portrait photos never stretch in either 3D or 2D views.
    * **Direct In-World Story Plaque Below Picture:** Each picture's romantic story, title, and chapter date are rendered **directly on a museum plaque mounted on the wall right underneath the picture frame** (matching the exact perspective angle and depth of the wall).
    * **Strictly No Pop-Ups or Modals:** Do **not** use floating modal pop-ups, lightboxes, or separate text overlays to display the story—the text lives naturally on the wall plaque beneath each frame so the girl can stand in front of it and read it in-world.

  * **Background Music (Custom Audio + Built-In Ambient Fallback):**
    * Supports any browser audio file via `GALLERY_CONFIG.music.src` (`.mp3`, `.ogg`, `.wav`, `.m4a`, or URL) with seamless looping and configurable volume.
    * When `src` is left empty, plays a built-in zero-dependency Web Audio API romantic ambient music-box arpeggio out of the box.
    * Auto-starts cleanly on the first user tap or key press (honoring mobile browser autoplay policies), paired with a compact `♪ ON / OFF` toggle button in the top HUD.

  * **Museum Guard Rails (Stanchions & Velvet Ropes):** Each picture exhibit features a classic **little museum guard rail** (two polished brass stanchion posts connected by a draped crimson velvet rope or sleek brass bar) standing just in front of the wall below the picture and its story plaque, adding authentic gallery depth between the girl and the artwork.

### 2.2 Auto-Walk Navigation System (Single-Press / Tap-to-Advance)

* **Click-to-Auto-Walk Behavior:** Pressing the **Next (`>`)** or **Previous (`<`)** button once triggers an automatic walk—the user does **not** need to hold down the button.

  * Pressing **Next (`>`)** causes the girl to automatically turn back toward the corridor (if currently facing a picture) and walk forward at **10 FPS** until she reaches the next exhibit stop (or the final binary rose chamber).

  * Pressing **Previous (`<`)** causes her to turn and automatically walk back to the preceding picture stop.

* **Input Support:** Single tap/click on mobile buttons, or single key press (`ArrowRight` / `ArrowUp` / `D` / `Space` for Next, `ArrowLeft` / `ArrowDown` / `A` for Previous). Buttons visually indicate when she is currently auto-walking or resting at an exhibit.

## 3. Protagonist Sprite & 3D-to-2D Viewing Mechanics

### 3.1 Classic 1993 *DOOM*-Style 2D Sprite (Back View Foreground Framing)

* Rendered as a crisp, real-life-proportioned **2D sprite** (8–12 FPS) framed at chest-to-head height in the lower-center foreground:

  1. `BACK_WALK` (0°): Seen directly from behind with a charming, clunky 4-frame bobbing walk cycle as she auto-walks down the 3D bright corridor.

  2. `TURN_45_LEFT` / `TURN_45_RIGHT` (45° transition cue): Brief intermediate angled frame played while pivoting between the 3D corridor and the flat 2D wall view.

  3. `BACK_IDLE` (Facing Picture — Showing Her Back): Once stopped in the flat 2D exhibit view, she stands centered in front of the brass/velvet guard rail **showing her back** as she faces straight into the framed picture and wall-mounted story plaque.

### 3.2 Exhibit Arrival & 3D-to-2D Transition Sequence

* **Auto-Walk State (3D):** Upon clicking **Next**, the camera follows closely behind her in **3D DOOM corridor perspective** while she walks down the bright museum hall at **10 FPS**.

* **Arrival & 2D Wall View Transition:** As soon as she reaches the viewing coordinate of the next picture:

  * Auto-walk stops cleanly at the exhibit.

  * The view smoothly pivots from the **3D hallway** into a **flat 2D straight-on gallery wall view** (with a brief 45° transition frame on the girl), landing with her **back facing the picture** right outside the brass-and-velvet guard rail.

  * The smaller real-life-proportioned framed picture, the razor-sharp flat wall-mounted story plaque directly beneath it, the guard rail, and the larger foreground girl sprite are all framed cleanly on a phone screen with zero pop-up UI.

* **Leaving an Exhibit (2D → 3D):** When the user taps **Next** or **Previous**, the view smoothly pivots back from the 2D wall view into the **3D DOOM corridor** and she auto-walks to the next stop.

## 4. Lighting Transition & Finale: Parametric 3D Binary Roses

### 4.1 Corridor Darkness Transition & Smooth Reveal

* After leaving the final framed portrait and auto-walking into the final darkened section of the hall, the bright gallery illumination fades smoothly into deep dramatic darkness (`#050408`), leaving only the backlit silhouette of the girl from behind.

* **No Mid-Hall Pop-In:** The overhead volumetric spotlight and floating binary roses remain completely hidden while walking through the bright portrait exhibits, and only **fade in smoothly from zero opacity** once the protagonist enters the darkened finale corridor.

### 4.2 The Floating Binary Roses (Centerpiece — Locked 15 FPS)

* **Setting:** Floating mid-air at the end of the dark corridor beneath a bright downward spotlight cone (`conic-gradient` / soft volumetric glow), with a subtle glowing reflection on the dark floor below.

* **Exact Parametric 3D Point-Cloud Rose Construction (From Prototype):**
  * **3D Parametric Rose Geometry:** Each rose is generated as a 3D point cloud of glowing binary characters (`"0"` and `"1"`) using a parametric blooming petal formula (`u` spiral angle, `v` radial bloom, `petalWave = Math.sin(petalCount * u) * 0.28 + 0.72`, cupped petal height curve) plus a short green binary stem (`#2d6a4f`) beneath each flower.
  * **6-Rose Floating 3D Bouquet Cluster:** Arrange 6 distinct 3D binary roses in an orbiting spatial bouquet cluster with varied tilts, scales, and depths (`offsetX`, `offsetY`, `offsetZ`, `tiltX`, `tiltZ`):
    1. **Center Hero Rose — Crimson Red:** `main: "#ff1e42"`, `highlight: "#ff8fa3"`, `glow: "rgba(255, 30, 66, 0.75)"`
    2. **Left Rose — Obsidian Black:** `main: "#3b3b4f"`, `highlight: "#d4d4e8"`, `glow: "rgba(180, 180, 210, 0.55)"` (with bright silver-white petal edge highlights so the dark petals stand out vividly against the dark room)
    3. **Right Rose — Electric Blue:** `main: "#1e90ff"`, `highlight: "#90e0ef"`, `glow: "rgba(30, 144, 255, 0.75)"`
    4. **Lower-Left Rose — Blush Pink:** `main: "#ff70a6"`, `highlight: "#ffc2d1"`, `glow: "rgba(255, 112, 166, 0.7)"`
    5. **Lower-Right Rose — Royal Gold:** `main: "#ffb703"`, `highlight: "#fff3b0"`, `glow: "rgba(255, 183, 3, 0.7)"`
    6. **Back-Center Rose — Pure White:** `main: "#e2e8f0"`, `highlight: "#ffffff"`, `glow: "rgba(255, 255, 255, 0.8)"`
  * **Ambient Floating Binary Dust, Falling Sparkles & Shimmer:** Surround the bouquet with drifting upward binary dust motes (`0` and `1`) inside the spotlight beam, **falling twinkling 4-point star sparkles** descending gently down through the overhead spotlight cone onto the flowers (in starlight white, champagne gold, blush pink, and soft sky blue, synchronized to the 15 FPS finale cadence), occasional random bit-flipping (`0` ↔ `1`) on petals for digital shimmer, and back-to-front painter's algorithm Z-sorting with perspective foreshortening (`fov = 380 / (380 + wz)`).

* **Motion & Frame Rate:**
  * The entire bouquet gently bobs vertically (`Math.sin(roseAngle * 1.4) * 8`) while spinning continuously around its vertical Y-axis (`roseAngle += 0.065` per tick).
  * **Strict 15 FPS Lock:** Throttled to `1000 / 15` ms per frame for a retro-digital, hypnotic stop-motion feel.
### 4.3 Boy & Girl Dancing and Pacing Around the Room (10 FPS)

* **Arrival Interaction:** When the girl reaches the darkened finale room, a boy sprite steps out from the edge of the spotlight to meet her, taking her hands as they begin slowly dancing and pacing together in a gentle circular/figure-eight path around the floor beneath the floating flowers.

* **Choreography & Pacing Path:**
  * **Orbital Pacing:** The couple glides and paces smoothly around the spotlighted floor (`danceAngle`), moving in a graceful oval loop around the center axis beneath the bouquet so they softly pass in front of and around the glowing floor pool.

  10 FPS Waltz & Sway Animation: Stylized 10 FPS pixel-art animation featuring synchronized step-bobs, gentle body sway, joined hands, and subtle turn angles (left-facing, front-angled, right-facing, back-angled) as they pace around the perimeter of the light beam.

  Atmospheric Rim Lighting: Both characters are shaded in moody low-light tones with warm rose-and-lime rim highlights along their hair and shoulders from the glowing ASCII bouquet above.



* **Final Dedication:** When the girl automatically stops in front of the spotlight, a glowing romantic binary header (`01001100 01001111 01010110 01000101`) and dedication message fade in smoothly beneath the spinning binary roses.

## 5. Configuration & Implementation Plan for Agent

### 5.1 Easy Customization (`GALLERY_CONFIG`)

Include a clean configuration object at the top of the file allowing the user to easily customize:

* `music`: `{ src, volume }` — custom background music path/URL (`.mp3`, `.ogg`, `.wav`, `.m4a`) or `""` for the built-in romantic Web Audio music box.

* `photos`: Array of `{ imageUrl, fit?: "cover" | "contain", side: "right" | "left", title, date, message }` — accepts any image format (`.jpg`, `.png`, `.webp`, `.gif`, `.avif`, `.svg`, URL, or base64 data URI); default `"right"` places exhibits along the outer curved rotunda wall so every frame emerges smoothly from the side.

* `walkFps`: `10` (clunky 5–15 FPS auto-walk & turn frames).

* `roseFps`: `15` (locked 15 FPS spinning binary roses).

* `finalMessage`: Custom romantic dedication at the end.

### 5.2 Step-by-Step Build Plan

1. **Mobile-First Layout:** Build a `100dvh` portrait-friendly viewport with single-tap bottom thumb controls (`< Previous` / `Next >`) that trigger auto-walk without requiring button hold.

2. **Bright Pseudo-3D Round Rotunda Gallery (Walking) & Flat 2D Wall View (Stopped):** Render a bright, curved circular 3D museum gallery (`CURVE_R = 14.5`) with ceiling light panels, curved marble/oak flooring, smaller real-life-proportioned picture frames, wall-mounted story plaques, and brass-and-velvet guard rails occluded inline around the bend so pictures emerge from the side while walking; transition smoothly into a crisp flat 2D straight-on gallery wall view when stopped at an exhibit (no pop-ups).

3. **Real-Life-Scaled 2D Girl Sprite (Chest-to-Head Back View):** Render a larger, realistically proportioned foreground sprite from behind during 3D walking (10 FPS) and standing in front of the guard rail showing her back facing the picture in 2D exhibit view, with a brief 45° pivot frame during 3D ↔ 2D transitions.

4. **Auto-Walk & 3D/2D Transition State Machine:** Manage transitions between `IDLE_AT_EXHIBIT` (flat 2D wall view, showing her back), `TURNING_TO_HALL` (2D → 3D), `AUTO_WALKING` (3D round rotunda gallery), and `TURNING_TO_PICTURE` (3D → 2D).

5. **Darkness Transition, Falling Sparkles & Smoothly Revealed 15 FPS Parametric Binary Roses:** Fade from the bright gallery hall into the dark finale room without mid-hall flower pop-in, revealing the overhead spotlight cone, falling twinkling star sparkles coming down through the light beam, and the 15 FPS 3D parametric binary rose bouquet smoothly as she enters the dark chamber.

6. **Background Music & Universal Photo Loader:** Auto-start custom audio (or built-in Web Audio romantic music box) on first interaction with a top-HUD `♪` toggle, and load any user image format with automatic aspect-ratio-safe framing.