# TEMPLE OF IRON - Brutalist Gym Website Design

> *"Not a gym. A temple. Not a website. A manifesto."*

---

## DESIGN PHILOSOPHY

Reject the polished, glassmorphism AI look entirely. Go **raw, brutal, unapologetic**. Think: **Brutalist architecture meets fashion editorial meets underground fight club**.

This is a gym website for people who don't want to be marketed to. They want to be challenged.

---

## VISUAL IDENTITY

| Element | Choice | Hex |
|---------|--------|-----|
| **Background** | Pure black | `#000000` |
| **Text** | Pure white | `#FFFFFF` |
| **Accent** | Blood red | `#FF0000` |
| **Texture** | Raw concrete, grain, noise | - |
| **Typography** | Massive, overlapping, asymmetric | - |
| **Layout** | Broken grid, split screens, diagonal cuts | - |
| **Photography** | High contrast B&W, dramatic shadows | - |

### Color Rules
- NEVER use gray as a middle ground
- NEVER use gradients (except subtle red-to-black)
- Red is used ONLY for: CTAs, accents, emphasis
- Everything else is pure black or pure white

---

## TYPOGRAPHY SYSTEM

### Font Stack
```css
/* Display - Giant headlines */
@import url('https://fonts.googleapis.com/css2?family=Anton&display=swap');
font-family: 'Anton', sans-serif;

/* Headings - Bold, compressed */
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@700&display=swap');
font-family: 'Space Grotesk', sans-serif;

/* Body - Monospace, raw feel */
@import url('https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&display=swap');
font-family: 'Space Mono', monospace;
```

### Type Scale
| Element | Size | Weight | Transform |
|---------|------|--------|-----------|
| **Hero Display** | 12rem-20rem | 400 (Anton) | Uppercase |
| **Section Headings** | 6rem-10rem | 700 | Uppercase |
| **Subheadings** | 2rem-4rem | 700 | Uppercase |
| **Body** | 1rem | 400 (Mono) | Normal |
| **Captions** | 0.75rem | 700 | Uppercase, tracked |
| **Annotations** | 1rem | 400 | Handwritten style |

### Typography Rules
- Headlines OVERLAP each other (negative margin)
- Text is ROTATED -1 to -3 degrees
- Letters are SPACED tight (letter-spacing: -0.05em)
- Uppercase EVERYTHING except body copy

---

## PAGE STRUCTURE

### PAGE 1: HOME - "THE MANIFESTO"

#### Section 1: Hero
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│         T                                               │
│         E           [DIAGONAL SPLIT]                    │
│         M           Left: Giant "TEMPLE"                │
│         P           Right: Raw gym photo B&W            │
│         L           (overlapping, rotated -3deg)        │
│         E           Red accent line: ─────────          │
│                     "OF IRON" in red below              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

- Background: Pure black
- "TEMPLE" in white, 20rem, rotated -3deg
- Photo: B&W, high contrast, cropped tight
- Red line separates text from photo

#### Section 2: Manifesto Text
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│         [SCROLL-REVEAL - each line appears]             │
│                                                         │
│         "THIS IS NOT A GYM"                             │
│                                                         │
│         "THIS IS A TEMPLE"                              │
│                                                         │
│         "WHERE WEAKNESS"                                │
│                                                         │
│         "GOES TO DIE"                                   │
│                                                         │
│         [Each line: 8rem, Anton, white]                 │
│         [Scroll reveals one line at a time]             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Section 3: Brutalist Grid
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    ┌──────────┐  ┌──────────────────┐  ┌──────────┐   │
│    │          │  │                  │  │          │   │
│    │   IRON   │  │   [PHOTO B&W]    │  │   NO     │   │
│    │          │  │                  │  │   MERCY  │   │
│    │   500+   │  │   "Real people.  │  │          │   │
│    │  MEMBERS │  │    Real work."   │  │   24/7   │   │
│    │          │  │                  │  │  ACCESS  │   │
│    └──────────┘  └──────────────────┘  └──────────┘   │
│                                                         │
│    [Broken grid - uneven columns, overlapping]          │
│    [Cards have NO rounded corners]                      │
│    [Borders: 2px solid white]                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Section 4: CTA Block
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    ████████████████████████████████████████████████████  │
│    ██                                                  ██  │
│    ██    JOIN                                          ██  │
│    ██    OR                                            ██  │
│    ██    DIE                                           ██  │
│    ██                                                  ██  │
│    ██    [ giant white text on red background ]        ██  │
│    ██    [ button: white bg, black text "SWORN" ]     ██  │
│    ██                                                  ██  │
│    ████████████████████████████████████████████████████  │
│                                                         │
│    [Full-width red block, slides in from right]         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

### PAGE 2: CATALOGUE - "THE ARMORY"

#### Header
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    THE                                                  │
│    ARMORY                                               │
│    ───────── (red line, 200px)                          │
│                                                         │
│    "Every weapon has a purpose."                        │
│    [Space Mono, italic, white]                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Equipment Grid (Masonry)
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    ┌───────────────────────────┐                        │
│    │                           │  ┌────────────────┐   │
│    │                           │  │ ROGUE MONSTER  │   │
│    │    [PHOTO - full bleed]   │  │ RACK 2.0       │   │
│    │    [B&W, high contrast]   │  │ ──────────────  │   │
│    │                           │  │ $2,895         │   │
│    │                           │  │                │   │
│    └───────────────────────────┘  │ 11-gauge steel │   │
│                                   │ 1000lb capacity│   │
│    ┌──────────────┐              │ [KILLER] tag    │   │
│    │ CONCEPT2     │              └────────────────┘   │
│    │ ROWER        │                                    │
│    │ ──────────── │  ┌───────────────────────────┐    │
│    │ $990         │  │                           │    │
│    │              │  │    [PHOTO - full bleed]   │    │
│    │ [STAFF PICK] │  │                           │    │
│    └──────────────┘  └───────────────────────────┘    │
│                                                         │
│    [Masonry layout - uneven, overlapping]               │
│    [Each card: B&W photo, red price, brutalist tags]    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Equipment Data Structure
```typescript
const armory = [
  {
    id: 1,
    name: "ROGUE MONSTER RACK 2.0",
    category: "CAGE",
    price: 2895,
    tag: "KILLER",
    tagColor: "#FF0000",
    description: "11-gauge steel. 1000lb capacity. No excuses.",
    specs: ["11-gauge steel", "Westside holes", "Lifetime warranty"],
    image: "/armory/rack.jpg",
    badge: "BEST SELLER"
  },
  {
    id: 2,
    name: "ELEIKO IWF PLATES",
    category: "IRON",
    price: 1895,
    tag: "COMPETITION",
    tagColor: "#FF0000",
    description: "IWF-certified. Used in Olympic competitions.",
    specs: ["IWF certified", "10 year warranty", "±10g accuracy"],
    image: "/armory/plates.jpg",
    badge: "COMPETITION"
  },
  {
    id: 3,
    name: "CONCEPT2 ROWER",
    category: "CARDIO",
    price: 990,
    tag: "STAFF PICK",
    tagColor: "#FF0000",
    description: "The gold standard for rowing. Air resistance.",
    specs: ["Air resistance", "PM5 monitor", "Folds flat"],
    image: "/armory/rower.jpg",
    badge: "STAFF PICK"
  },
  {
    id: 4,
    name: "REP PR-5000",
    category: "CAGE",
    price: 1299,
    tag: "VALUE",
    tagColor: "#FF0000",
    description: "Commercial-grade at home gym price.",
    specs: ["3x3 steel", "500lb j-cups", "1000lb+ capacity"],
    image: "/armory/rep.jpg"
  },
  {
    id: 5,
    name: "WAHOO KICKR BIKE",
    category: "CARDIO",
    price: 2499,
    tag: "SMART",
    tagColor: "#FF0000",
    description: "Zwift integration. Quiet belt drive.",
    specs: ["Zwift compatible", "ANT+ & Bluetooth", "Quiet"],
    image: "/armory/bike.jpg"
  },
  {
    id: 6,
    name: "ROGUE OHIO BAR",
    category: "IRON",
    price: 395,
    tag: "LEGEND",
    tagColor: "#FF0000",
    description: "Most versatile barbell. 190k PSI steel.",
    specs: ["190k PSI steel", "Lifetime warranty", "Competition spec"],
    image: "/armory/bar.jpg",
    badge: "BEST SELLER"
  },
  {
    id: 7,
    name: "ASSAULT AIRRUNNER",
    category: "CARDIO",
    price: 3299,
    tag: "BRUTAL",
    tagColor: "#FF0000",
    description: "Non-motorized curved treadmill.",
    specs: ["Non-motorized", "Curved belt", "Zero electricity"],
    image: "/armory/treadmill.jpg"
  },
  {
    id: 8,
    name: "TITAN LAT PULLDOWN",
    category: "CAGE",
    price: 899,
    tag: "HEAVY",
    tagColor: "#FF0000",
    description: "Commercial lat pulldown. 200lb stack.",
    specs: ["200lb stack", "Dual pulley", "Commercial grade"],
    image: "/armory/lat.jpg"
  },
  {
    id: 9,
    name: "ROGUE KETTLEBELLS",
    category: "IRON",
    price: 599,
    tag: "SET",
    tagColor: "#FF0000",
    description: "5 bells: 16kg to 32kg. E-coat finish.",
    specs: ["5 kettlebells", "E-coat finish", "16-32kg range"],
    image: "/armory/bells.jpg"
  },
  {
    id: 10,
    name: "WOODWAY 4FRONT",
    category: "CARDIO",
    price: 9500,
    tag: "PREMIUM",
    tagColor: "#FF0000",
    description: "Slatted belt. Used by pro sports teams.",
    specs: ["Slatted belt", "Medical grade", "Whisper quiet"],
    image: "/armory/woodway.jpg",
    badge: "PREMIUM"
  },
  {
    id: 11,
    name: "SORINEX AXIS RACK",
    category: "CAGE",
    price: 3499,
    tag: "MODULAR",
    tagColor: "#FF0000",
    description: "Modular power rack. Attach anything.",
    specs: ["Modular design", "Laser-cut holes", "Lifetime warranty"],
    image: "/armory/sorinex.jpg"
  },
  {
    id: 12,
    name: "ROGUE CALIBRATED PLATES",
    category: "IRON",
    price: 799,
    tag: "PRECISION",
    tagColor: "#FF0000",
    description: "Steel calibrated. ±10g accuracy.",
    specs: ["±10g accuracy", "Steel construction", "IWF spec"],
    image: "/armory/calibrated.jpg",
    badge: "COMPETITION"
  }
];

const categories = ["ALL", "CAGE", "CARDIO", "IRON"];
```

#### Filter Design
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    [ALL]  [CAGE]  [CARDIO]  [IRON]                     │
│                                                         │
│    [Pill buttons - no rounded corners]                  │
│    [Active: red bg, white text]                         │
│    [Inactive: white border, white text]                 │
│    [Hover: red border]                                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Card Design
```
┌────────────────────────┐
│                        │
│  [B&W PHOTO]           │
│  [Full bleed]          │
│  [Hover: becomes red]  │
│                        │
├────────────────────────┤
│                        │
│  CATEGORY TAG (red)    │
│  ────────────────────  │
│  EQUIPMENT NAME        │
│  [Anton, white]        │
│                        │
│  Description text      │
│  [Space Mono, gray]    │
│                        │
│  $2,895                │
│  [Anton, red, 2rem]    │
│                        │
│  [KILLER] badge        │
│  [Red bg, white text]  │
│                        │
│  [VIEW DETAILS]        │
│  [White border btn]    │
│                        │
└────────────────────────┘
```

---

### PAGE 3: MEMBERSHIP - "THE OATH"

#### Header
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    [SCROLL-REVEAL - words appear one at a time]         │
│                                                         │
│              TAKE                                        │
│              THE                                         │
│              OATH                                        │
│                                                         │
│    [Each word: 15rem, Anton, white]                     │
│    [Scroll reveals each word]                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Membership Tiers (Vertical Stack)
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    ┌─────────────────────────────────────────────────┐  │
│    │                                                 │  │
│    │  IRON OATH                                      │  │
│    │  $39/mo                                         │  │
│    │  ─────────────────────────────────────────────  │  │
│    │                                                 │  │
│    │  • Floor access       • Lockers & showers       │  │
│    │  • Free WiFi          • Fitness assessment      │  │
│    │  • 2 guest passes/month                         │  │
│    │                                                 │  │
│    │                              [SWORN] →          │  │
│    │                              [Red button]       │  │
│    │                                                 │  │
│    └─────────────────────────────────────────────────┘  │
│                                                         │
│    ┌─────────────────────────────────────────────────┐  │
│    │ ████ MOST SWORN ████                            │  │
│    │                                                 │  │
│    │  STEEL OATH                                     │  │
│    │  $79/mo                                         │  │
│    │  ─────────────────────────────────────────────  │  │
│    │                                                 │  │
│    │  • Everything in Iron    • Unlimited classes    │  │
│    │  • Sauna & cold plunge   • Body comp scan       │  │
│    │  • Priority booking      • Nutrition app        │  │
│    │  • 5 guest passes/month                         │  │
│    │                                                 │  │
│    │                              [SWORN] →          │  │
│    │                              [Red button]       │  │
│    │                                                 │  │
│    └─────────────────────────────────────────────────┘  │
│                                                         │
│    ┌─────────────────────────────────────────────────┐  │
│    │                                                 │  │
│    │  BLOOD OATH                                     │  │
│    │  $149/mo                                        │  │
│    │  ─────────────────────────────────────────────  │  │
│    │                                                 │  │
│    │  • Everything in Steel   • 4 PT sessions/mo     │  │
│    │  • Recovery zone         • VIP parking          │  │
│    │  • Member events         • Unlimited guests     │  │
│    │  • 24/7 trainer chat     • Custom meal plans    │  │
│    │                                                 │  │
│    │                              [SWORN] →          │  │
│    │                              [Red button]       │  │
│    │                                                 │  │
│    └─────────────────────────────────────────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Comparison Table
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    THE CODE                                             │
│    ───────── (red line)                                 │
│                                                         │
│    ┌──────────────────┬────────┬────────┬────────────┐  │
│    │ FEATURE          │ IRON   │ STEEL  │ BLOOD      │  │
│    ├──────────────────┼────────┼────────┼────────────┤  │
│    │ Gym Floor        │ ✓      │ ✓      │ ✓          │  │
│    │ Group Classes    │ ─      │ ✓      │ ✓          │  │
│    │ Sauna            │ ─      │ ✓      │ ✓          │  │
│    │ Personal Trainer │ ─      │ ─      │ ✓          │  │
│    │ Recovery Zone    │ ─      │ ─      │ ✓          │  │
│    │ Guest Passes     │ 2      │ 5      │ Unlimited  │  │
│    │ Nutrition Plan   │ ─      │ ✓      │ ✓          │  │
│    │ VIP Parking      │ ─      │ ─      │ ✓          │  │
│    └──────────────────┴────────┴────────┴────────────┘  │
│                                                         │
│    [Brutalist table - no rounded corners]               │
│    [✓ in red, ─ in white]                               │
│    [Header row: black bg, white text]                   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

---

### PAGE 4: CONTACT - "THE SUMMONS"

#### Header
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    SUMMON                                               │
│    US                                                   │
│    ───────── (red line)                                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Split Screen Layout
```
┌─────────────────────────────────────────────────────────┐
│                                                         │
│    LEFT (50%)              │  RIGHT (50%)               │
│                            │                            │
│    ┌──────────────────┐    │  ┌──────────────────┐     │
│    │                  │    │  │                  │     │
│    │  YOUR NAME       │    │  │ ADDRESS          │     │
│    │  ________________│    │  │ 123 Iron Street  │     │
│    │                  │    │  │ Steel City, SC   │     │
│    │  YOUR EMAIL      │    │  │ 29401            │     │
│    │  ________________│    │  │                  │     │
│    │                  │    │  │ ──────────────── │     │
│    │  YOUR MESSAGE    │    │  │                  │     │
│    │  ________________│    │  │ PHONE            │     │
│    │  ________________│    │  │ +1 (555) IRON    │     │
│    │  ________________│    │  │                  │     │
│    │                  │    │  │ ──────────────── │     │
│    │  [SEND THE       │    │  │                  │     │
│    │   SUMMONS]       │    │  │ HOURS            │     │
│    │  [Red button]    │    │  │ 24/7/365         │     │
│    │                  │    │  │ NO DAYS OFF      │     │
│    └──────────────────┘    │  │                  │     │
│                            │  └──────────────────┘     │
│                            │                            │
│    [Brutalist form]        │  [Brutalist info]          │
│    [Underline inputs]      │  [All caps, bold]          │
│    [No rounded corners]    │  [Red accents]             │
│                            │                            │
└─────────────────────────────────────────────────────────┘
```

#### Form Design
```
INPUT STYLES:
- No background (transparent)
- Border bottom only: 2px solid white
- Focus state: border-bottom turns red
- Label: Uppercase, Space Mono, small
- Placeholder: None (labels only)

BUTTON:
- Full width
- Background: #FF0000
- Text: White, Anton, uppercase
- Hover: Background turns black, border turns red
- No rounded corners
- Transition: instant (no animation)
```

#### Contact Info Cards
```
┌────────────────────────┐
│                        │
│  [RED ICON]            │
│  ADDRESS               │
│  ────────────────────  │
│  123 Iron Street       │
│  Steel City, SC 29401  │
│                        │
└────────────────────────┘

┌────────────────────────┐
│                        │
│  [RED ICON]            │
│  PHONE                 │
│  ────────────────────  │
│  +1 (555) IRON         │
│  +1 (555) 4766         │
│                        │
└────────────────────────┘

┌────────────────────────┐
│                        │
│  [RED ICON]            │
│  HOURS                 │
│  ────────────────────  │
│  24/7/365              │
│  NO DAYS OFF           │
│                        │
└────────────────────────┘

┌────────────────────────┐
│                        │
│  [RED ICON]            │
│  FOLLOW                │
│  ────────────────────  │
│  @TEMPLEOFIRON         │
│                        │
└────────────────────────┘
```

---

## ANIMATION SPECIFICATIONS

### GSAP Plugins Required
```javascript
import gsap from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { SplitText } from "gsap/SplitText";

gsap.registerPlugin(ScrollTrigger, SplitText);
```

### Animation 1: Character Split Reveal
```javascript
// Split headline into characters
const split = SplitText.create(".headline", { type: "chars" });

// Animate each character on scroll
gsap.from(split.chars, {
  scrollTrigger: {
    trigger: ".headline",
    start: "top 80%",
    end: "top 20%",
    scrub: true
  },
  opacity: 0,
  y: 50,
  rotationX: -90,
  stagger: 0.02
});
```

### Animation 2: Line-by-Line Reveal
```javascript
// Reveal manifesto text line by line
gsap.from(".manifesto-line", {
  scrollTrigger: {
    trigger: ".manifesto",
    start: "top 70%",
    end: "bottom 30%",
    scrub: true
  },
  opacity: 0,
  y: 100,
  stagger: 0.3
});
```

### Animation 3: Diagonal Wipe
```javascript
// Content reveals on diagonal
gsap.from(".diagonal-content", {
  scrollTrigger: {
    trigger: ".diagonal-section",
    start: "top 60%"
  },
  clipPath: "polygon(100% 0, 100% 0, 100% 100%, 100% 100%)",
  duration: 1.5,
  ease: "power4.inOut"
});
```

### Animation 4: Brutal Snap
```javascript
// Elements snap into place (no easing)
gsap.from(".snap-element", {
  scrollTrigger: {
    trigger: ".snap-section",
    start: "top 60%"
  },
  opacity: 0,
  y: 50,
  duration: 0.01, // Instant
  stagger: 0.1
});
```

### Animation 5: Red Block Slide
```javascript
// Red CTA block slides in from right
gsap.from(".red-block", {
  scrollTrigger: {
    trigger: ".red-block",
    start: "top 80%"
  },
  x: "100%",
  duration: 1,
  ease: "power4.out"
});
```

### Animation 6: Photo Reveal
```javascript
// Photo clips from center outward
gsap.from(".photo-reveal", {
  scrollTrigger: {
    trigger: ".photo-reveal",
    start: "top 70%"
  },
  clipPath: "polygon(50% 50%, 50% 50%, 50% 50%, 50% 50%)",
  duration: 1.2,
  ease: "power4.out"
});
```

### Animation 7: Text Rotation
```javascript
// Text rotates from -3deg to 0deg
gsap.from(".rotate-text", {
  scrollTrigger: {
    trigger: ".rotate-text",
    start: "top 80%"
  },
  rotation: -3,
  opacity: 0,
  duration: 0.8,
  ease: "power3.out"
});
```

### Animation 8: Glitch Effect
```javascript
// Brief RGB split on hover
element.addEventListener("mouseenter", () => {
  gsap.to(element, {
    textShadow: "2px 0 #FF0000, -2px 0 #0000FF",
    duration: 0.1,
    repeat: 3,
    yoyo: true,
    onComplete: () => {
      gsap.set(element, { textShadow: "none" });
    }
  });
});
```

---

## 3D ELEMENTS

### Wireframe Cube
```jsx
// Rotating wireframe cube with gym stats
function WireframeCube() {
  const meshRef = useRef();
  
  useFrame((state) => {
    meshRef.current.rotation.x = state.clock.elapsedTime * 0.3;
    meshRef.current.rotation.y = state.clock.elapsedTime * 0.5;
  });

  return (
    <mesh ref={meshRef}>
      <boxGeometry args={[2, 2, 2]} />
      <meshBasicMaterial 
        color="#FF0000" 
        wireframe 
        transparent 
        opacity={0.5} 
      />
    </mesh>
  );
}
```

### Floating Text Particles
```jsx
// 3D text particles floating in space
function TextParticles() {
  // Create particles with text geometry
  // Each particle is a letter: T, E, M, P, L, E
  // Float and rotate slowly
  // Red color (#FF0000)
}
```

### Depth Parallax Layers
```jsx
// Multiple layers at different scroll speeds
function ParallaxLayers() {
  return (
    <>
      <div style={{ transform: `translateY(${scroll * 0.1}px)` }}>
        {/* Background layer - slowest */}
      </div>
      <div style={{ transform: `translateY(${scroll * 0.3}px)` }}>
        {/* Middle layer */}
      </div>
      <div style={{ transform: `translateY(${scroll * 0.5}px)` }}>
        {/* Foreground layer - fastest */}
      </div>
    </>
  );
}
```

---

## TECH STACK

```json
{
  "name": "temple-of-iron",
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.0.0",
    "react-dom": "^18.0.0",
    "tailwindcss": "^3.4.0",
    "gsap": "^3.12.0",
    "@gsap/react": "^2.1.0",
    "@react-three/fiber": "^8.0.0",
    "@react-three/drei": "^9.0.0",
    "three": "^0.160.0"
  }
}
```

---

## PROJECT STRUCTURE

```
temple-of-iron/
├── app/
│   ├── layout.tsx
│   ├── page.tsx (HOME - THE MANIFESTO)
│   ├── catalogue/
│   │   └── page.tsx (THE ARMORY)
│   ├── membership/
│   │   └── page.tsx (THE OATH)
│   └── contact/
│       └── page.tsx (THE SUMMONS)
├── components/
│   ├── three/
│   │   ├── Scene.tsx
│   │   ├── WireframeCube.tsx
│   │   ├── TextParticles.tsx
│   │   └── GlitchEffect.tsx
│   ├── ui/
│   │   ├── Navbar.tsx
│   │   └── Footer.tsx
│   └── sections/
│       ├── Hero.tsx
│       ├── Manifesto.tsx
│       ├── BrutalistGrid.tsx
│       ├── RedCTA.tsx
│       ├── ArmoryGrid.tsx
│       ├── OathTiers.tsx
│       ├── TheCode.tsx
│       └── SummonsForm.tsx
├── lib/
│   └── animations.ts
├── public/
│   ├── armory/
│   └── textures/
├── globals.css
├── tailwind.config.ts
└── package.json
```

---

## IMPLEMENTATION PROMPT

Use this prompt to build the website:

```
Build a brutalist editorial gym website called "TEMPLE OF IRON" using Next.js, 
Tailwind CSS, Three.js (React Three Fiber), and GSAP.

DESIGN RULES:
- Pure black (#000000) and white (#FFFFFF) only
- ONE accent color: blood red (#FF0000)
- All corners sharp (no rounded corners anywhere)
- Typography IS the design (massive text, 10rem-20rem)
- Broken grid layouts (overlapping, rotated -1 to -3 degrees)
- High contrast B&W photography aesthetic
- Film grain texture overlay
- Monospace font for body text (Space Mono)
- Display font: Anton for headlines
- Headings font: Space Grotesk

PAGES:
1. HOME - "THE MANIFESTO" 
   - Scroll-driven text reveals (each line appears on scroll)
   - Diagonal split hero (text overlapping photo)
   - Brutalist grid with uneven columns
   - Full-width red CTA block "JOIN OR DIE"

2. CATALOGUE - "THE ARMORY"
   - Masonry grid with overlapping cards
   - B&W photos that turn red on hover
   - Brutalist tags (KILLER, LEGEND, BRUTAL)
   - Category filters with red active state
   - 12 equipment items with realistic data

3. MEMBERSHIP - "THE OATH"
   - Scroll-reveal header (TAKE THE OATH)
   - Vertical stacked tiers (not cards)
   - "SWORN" buttons instead of "Join Now"
   - Comparison table with red checkmarks

4. CONTACT - "THE SUMMONS"
   - Split screen layout
   - Brutalist form (underline inputs only)
   - "SEND THE SUMMONS" button
   - Contact info with red icons

ANIMATIONS:
- Character-by-character text split on scroll (SplitText)
- Diagonal wipe reveals (clipPath)
- Brutal snap animations (duration: 0.01, no easing)
- Photo clips from center (polygon)
- Red block slides in from right
- Text rotation (-3deg to 0deg)
- Glitch effect on hover (RGB split)

3D:
- Wireframe rotating cube with gym stats
- Floating text particles (T, E, M, P, L, E)
- Depth parallax layers

TONE: Aggressive, uncompromising, raw
- "THIS IS NOT A GYM. THIS IS A TEMPLE."
- "WHERE WEAKNESS GOES TO DIE."
- "JOIN OR DIE."
- "NO MERCY. NO EXCUSES. NO DAYS OFF."
- "EVERY WEAPON HAS A PURPOSE."
- "SWORN" instead of "Join"
- "SUMMON US" instead of "Contact Us"
- "THE ARMORY" instead of "Catalogue"
- "THE OATH" instead of "Membership"

INSTALLATION:
npx create-next-app@latest temple-of-iron --typescript --tailwind --app
cd temple-of-iron
npm install gsap @gsap/react @react-three/fiber @react-three/drei three
npm install -D @types/three
```

---

## DESIGN COMPARISON

| Element | Current (expo Gym) | New (Temple of Iron) |
|---------|--------------------|----------------------|
| **Theme** | Orange/Black/White | Red/Black/White |
| **Style** | Industrial Raw | Brutalist Editorial |
| **Corners** | Some rounded | All sharp |
| **Typography** | Bebas Neue | Anton + Space Mono |
| **Layout** | Symmetric grids | Broken/asymmetric |
| **Animations** | Smooth easing | Brutal snap |
| **CTA Copy** | "Start Training" | "SWORN" / "JOIN OR DIE" |
| **Page Names** | Home/Catalogue/Membership/Contact | Manifesto/Armory/Oath/Summons |
| **Tone** | Motivating | Aggressive |
| **3D Style** | Metallic dumbbell | Wireframe cube |
| **Photo Style** | Color with gradients | B&W high contrast |
| **Cards** | Glassmorphism | Brutalist boxes |
| **Table** | Clean | Raw borders |

---

## FINAL NOTES

This design is NOT for everyone. It's for:
- Gyms with an edge (CrossFit, powerlifting, MMA)
- Brands that want to stand out
- Audiences that reject mainstream fitness marketing
- Projects that need a strong, unforgettable identity

The brutalist approach creates INSTANT recognition. There's nothing else like it in the fitness space.

**Remember: The design IS the brand. Every pixel screams "TEMPLE OF IRON".**

---

*Document generated for C:\Users\AKHILESH\Desktop\design\*
