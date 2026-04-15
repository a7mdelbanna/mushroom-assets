# Mushroom Character Asset Pack — Design Spec

**Date:** 2026-04-15
**Author:** Brainstormed with Claude
**Target consumer:** Android Kotlin step-counter app (lives in a separate repo on another machine)
**Deliverable type:** standalone art assets (SVG + Lottie JSON) — no app code

---

## 1. Scope & Deliverables

### What we are producing

A self-contained pack of vector character art for a 5-level mushroom companion, intended to be dropped into an existing Android Kotlin project as a runtime motivational element.

### Final deliverable

| Asset | Count | Files |
|---|---|---|
| SVG masters (one static pose per level) | 5 | `mushroom_l1.svg` … `mushroom_l5.svg` |
| Lottie animations (5 levels × 4 states) | 20 | `mushroom_l{1..5}_{idle,levelup,sleep,tap}.json` |
| README + integration snippet | 1 | `README.md` |

**Total: 26 files.**

### First milestone

Before producing the remaining 19 Lottie variants, the following must be reviewed and approved as the visual + technical reference:

1. `mushroom_l1.svg`
2. `mushroom_l1_idle.json`

Once locked, all other files follow this exact pattern (palette, anatomy, canvas, naming).

### Out of scope

- Android app code, Compose screens, navigation
- Step-counting logic (sensor wiring, Health Connect, etc.)
- Level-up trigger logic, persistence, settings
- Sound effects
- Any assets beyond the mushroom character (icons, backgrounds, UI chrome)

---

## 2. Character System

### Visual style

Stylized flat vector with radial gradients and a soft glow filter. Inspired by the *Lone Fungus* mushroom reference image. The hard ceiling is "polished kawaii flat-vector" — not painterly studio illustration. This was confirmed acceptable during brainstorm.

### Base anatomy (constant across all levels)

- **Cap:** dome ellipse on top
- **Body:** rounded ellipse beneath cap
- **Eyes:** two black ellipses, white catchlight
- **Legs:** two small dark ellipses at base
- **Arms:** two small ellipses or curved paths flanking body
- **Ground glow:** radial-gradient halo under the feet

### Level progression — accessories and dimensions

| Level | Name | Cap color | Body color | Cap size (rx × ry) | Body size (rx × ry) | Glow alpha | Accessories added |
|---|---|---|---|---|---|---|---|
| L1 | Sprout | `#9ed070` | `#f0e0a0` | 22 × 16 | 11 × 13 | 0.20 | none |
| L2 | Young | `#7bc043` | `#f0d680` | 28 × 20 | 14 × 16 | 0.30 | leaf hat |
| L3 | Adult | `#56ab2f` | `#e8b855` | 34 × 24 | 17 × 20 | 0.40 | leaf hat + red scarf |
| L4 | Mature | `#3a8a1f` | `#d4a64a` | 40 × 28 | 20 × 22 | 0.55 | leaf hat + red scarf + wooden staff with green orb |
| L5 | Elder | `#1f5a0c` | `#c89030` | 46 × 32 | 22 × 24 | 0.70 | leaf hat + red scarf + staff + gold crown with red gem |

> Dimensions above are in the local 100×100 SVG mockup coordinate space used during brainstorm. They get linearly scaled to the production 512×512 canvas (multiply by 5.12).

### Locked color palette

| Token | Hex | Usage |
|---|---|---|
| `cap-l1` … `cap-l5` | see table above | per-level cap fill |
| `body-l1` … `body-l5` | see table above | per-level body fill |
| `cap-shadow` | `#1f4a0c` | cap underside band, opacity 0.4–0.5 |
| `cap-spot-light` | `#e8ffb0` | cap spots, brighter at higher levels |
| `eye` | `#0a0a0a` | eyes |
| `eye-highlight` | `#ffffff` | eye catchlight |
| `leg` | `#6b4818` | legs and staff wood |
| `arm` | `#a87a3a` | arms (lighter than legs) |
| `glow-warm` | `rgba(255,200,80, α)` | ground glow halo |
| `scarf` | `#c0392b` | scarf accessory |
| `crown-gold` | `#f5d27a` | crown body |
| `crown-gem` | `#ff4444` | crown center gem |
| `leaf-hat` | `#3a8a1f` | leaf hat |
| `staff-orb` | `#7bc043` outer, `#d4f5a0` inner | staff orb |
| `cheek` | `#ff8866` | optional cheek blush (opacity 0.3) |

### Canvas

- **Size:** 512 × 512 px (square)
- **Character placement:** vertically centered, feet at 88% from top, cap top at ~15% from top
- **Background:** transparent (alpha 0)

---

## 3. Animation States

All four states use the **same character anatomy** for a given level — only the motion changes. This means the L3 character (with leaf hat + scarf, but no staff/crown) is consistent across all four of its state files.

### State catalog

| State | Purpose | Loop? | Duration | Frame rate | Trigger in app |
|---|---|---|---|---|---|
| `idle` | Default ambient state | yes | 3.0 s | 30 fps | character is on screen |
| `levelup` | Celebrate new level reached | one-shot | 1.5 s | 30 fps | threshold crossed |
| `sleep` | Encourage activity after inactivity | yes | 4.0 s | 30 fps | no steps for N hours |
| `tap` | Reward engagement | one-shot | 0.6 s | 30 fps | user taps character |

### Per-state motion specs

**`idle`** — gentle vertical bob (cap and body together) of ±4 px on a 1.5 s sine cycle. One eye-blink at 1.2 s and 2.7 s (each blink = 80 ms close, 40 ms reopen). Glow halo opacity oscillates ±10% in sync with bob.

**`levelup`** — three phases:
- 0.0–0.3 s: squash (scale Y to 0.85, scale X to 1.10), prepare
- 0.3–0.7 s: stretch upward (scale Y to 1.15, scale X to 0.95), white-flash overlay rectangle full-canvas, opacity 0 → 0.6 → 0
- 0.7–1.5 s: settle to idle pose, 5–7 sparkle particles (small white circles) fly outward from character center and fade

**`sleep`** — eyes drawn as horizontal lines (closed). Body sways ±3° rotation on a 2 s cycle. One animated `Z` floats up-and-right from above the cap every 1.3 s, fading from opacity 1 to 0 over 1.3 s while moving 30 px up and 15 px right. Glow halo dimmed (multiply alpha by 0.5).

**`tap`** — squash+stretch single bounce: scale Y to 0.85 / 1.15 / 1.0 over 0.0 / 0.25 / 0.6 s. One eye-wink at 0.15 s (one eye only, 100 ms). Small "!" symbol pops above cap at 0.1 s and fades by 0.5 s.

### Level-up "to-level" semantics

Each `mushroom_l{N}_levelup.json` shows the *destination* level. App plays `levelup` for the new level when the user crosses a threshold. (i.e. `mushroom_l3_levelup.json` is what plays when the user reaches L3.)

---

## 4. Production Pipeline

Approach **A** locked in brainstorm: SVG-master + hand-authored Lottie per file.

### Order of operations

1. **Build SVG master for L1** (`mushroom_l1.svg`). Confirms anatomy, palette, canvas placement at production scale.
2. **Hand-author L1 idle Lottie** (`mushroom_l1_idle.json`) using the SVG paths as the geometric source of truth.
3. **User reviews and approves** the L1 SVG and L1 idle Lottie. This is the validation gate before mass production.
4. **Build remaining 4 SVG masters** (L2–L5).
5. **Hand-author the remaining 19 Lottie files** in batches per level: for each level, produce `levelup`, `sleep`, `tap`, then move to next level.
6. **Write README** with file map and Android integration snippet.

### File layout (in this repo)

```
mushroom-assets/
├── README.md
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-04-15-mushroom-character-design.md   ← this file
└── assets/
    ├── svg/
    │   ├── mushroom_l1.svg
    │   ├── mushroom_l2.svg
    │   ├── mushroom_l3.svg
    │   ├── mushroom_l4.svg
    │   └── mushroom_l5.svg
    └── lottie/
        ├── mushroom_l1_idle.json
        ├── mushroom_l1_levelup.json
        ├── mushroom_l1_sleep.json
        ├── mushroom_l1_tap.json
        ├── mushroom_l2_idle.json
        ├── ...
        └── mushroom_l5_tap.json
```

### Lottie JSON conventions

- Schema version: `5.7.4` (widely supported by `com.airbnb.android:lottie:6.x`)
- `fr` (frame rate): 30
- `w` / `h`: 512
- `op` (out point): set per state duration
- One layer per logical part: cap, body, eyes (composed), legs (composed), arms (composed), each accessory (each its own layer)
- Use shape layers (not raster), use `tr` (transform) keyframes for motion, never embed bitmaps
- Animation curves: `i: { x: [0.42], y: [1] }, o: { x: [0.58], y: [0] }` for ease-in-out (default), linear for blink frames

### Per-file size budget

Each Lottie JSON ≤ 50 KB. Geometric content with shape layers should sit comfortably under 20 KB; the budget is a guardrail against accidental embedded images or runaway keyframe counts.

---

## 5. Validation

For each Lottie file produced:

1. **JSON validity** — file parses as valid JSON.
2. **Schema sanity** — top-level fields present: `v`, `fr`, `ip`, `op`, `w`, `h`, `nm`, `layers`. No `assets` array containing image references (would mean we accidentally rasterised something).
3. **Visual render check** — open the file at https://lottiefiles.com/preview (drag-and-drop), confirm:
   - Character renders centered on transparent background
   - Animation plays for the expected duration
   - Loop or one-shot behavior matches spec
   - No clipped or off-canvas elements
4. **Android render check** (manual, on the other machine) — load via `LottieAnimationView` or Compose `LottieAnimation`, confirm parity with web preview.

For each SVG master:

1. Opens cleanly in a browser (no XML errors)
2. Visually matches the character described in section 2 at the given level
3. Renders correctly in the Android Studio Vector Asset preview (the user can verify on the other machine), or as a fallback, via the AndroidSVG library

### Definition of done for the first milestone

`mushroom_l1.svg` and `mushroom_l1_idle.json` both pass validation steps above and the user explicitly approves visual quality. Only then do we proceed to the remaining 24 files.

---

## Open questions / risks

- **Lottie hand-authoring fragility.** Writing Lottie JSON without After Effects is unusual and error-prone. Mitigation: small files, one layer at a time, validate frequently. If it becomes a bottleneck after L1, we revisit Approach B (template) or C (generator).
- **Android version compatibility.** Spec assumes `lottie-android` 6.x. If the user's other-machine project pins an older version, schema version may need to be downgraded — covered in README.
- **Visual quality ceiling.** User has explicitly accepted the gap between this stylized vector look and the painterly reference. If approval fails at the L1 milestone, we revisit Approach C/D from the original style discussion (commission illustrator or AI-gen + Rive).
